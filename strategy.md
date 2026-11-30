# Weather and Power Price Spreads

## A weather-based strategy for virtual electricity trading

**Samuel Beaudoin**  
**August 25, 2026**

---

## Table of contents

- [Executive summary](#executive-summary)
- [1. Market context and main idea](#1-market-context-and-main-idea)
- [2. Data exploration and preparation](#2-data-exploration-and-preparation)
  - [2.1 Cleaning the data](#21-cleaning-the-data)
  - [2.2 The common direction is not the full story](#22-the-common-direction-is-not-the-full-story)
  - [2.3 Weather matters in a non-linear way](#23-weather-matters-in-a-non-linear-way)
  - [2.4 Delivery hour matters, but I leave out calendar month](#24-delivery-hour-matters-but-i-leave-out-calendar-month)
- [3. How the strategy works](#3-how-the-strategy-works)
  - [3.1 Choosing whether to buy or sell](#31-choosing-whether-to-buy-or-sell)
  - [3.2 Using similar past weather to choose position size](#32-using-similar-past-weather-to-choose-position-size)
  - [3.3 Adding risk when measured weather-tail skew agrees](#33-adding-risk-when-measured-weather-tail-skew-agrees)
  - [3.4 Making sure future information is not used](#34-making-sure-future-information-is-not-used)
- [4. Results and checks](#4-results-and-checks)
  - [4.1 Walk-forward results](#41-walk-forward-results)
  - [4.2 Results before and after March 2024](#42-results-before-and-after-march-2024)
  - [4.3 Robustness of the measured tail-risk result](#43-robustness-of-the-measured-tail-risk-result)
- [Reproducing the analysis](#reproducing-the-analysis)

---

## Executive summary

In this project, I use wind and temperature forecasts to choose an hourly day-ahead (DA) virtual position, settled against the real-time (RT) price. I define the spread as

$$
s_{d,h}=RT_{d,h}-DA_{d,h}.
$$

If I **buy DA**, profit is the spread; if I **sell DA**, it is the opposite. The target-hour RT price is used only afterward to calculate profit and loss (P&L), never to choose the position.

The main strategy hypothesis is that the $RT-DA$ spread is usually negative, creating frequent opportunities to sell DA, but certain weather regimes, especially unusually low wind, produce less frequent but much larger positive RT price spikes. The strategy therefore generally sells in ordinary or high-wind conditions and switches to buying when weather indicates elevated real-time scarcity risk. Delivery hour adjusts this decision because the same weather can have a different effect during high-demand or congested hours. All thresholds are learned from recent data rather than fixed permanently.

My final strategy has three parts:

1. A small regression tree chooses whether to buy or sell from the wind forecast, temperature forecast, and delivery hour. I refit it monthly.
2. A nearest-neighbour search finds past hours with similar wind and temperature. It supplies a base position size from 0 to 1.5 MW.
3. A rolling weather-skew layer checks both tails of wind and temperature at the 20th, 15th, 10th, and 5th percentiles. It learns whether the recent spread distribution is skewed positive or negative and how strong that skew is, then adds risk only when that direction is stable and agrees with the tree.

From April 1, 2023 to September 30, 2024, the final walk-forward strategy made **$426,943 gross P&L**, compared with **$114,056** for the simple tree with a fixed 1 MW position. Average exposure increased from 1.00 to 1.85 MW, but gross P&L per MW also increased from **$8.66 to $17.55**. This shows that the improvement was not only caused by taking larger positions. The more detailed comparisons in Section 4 test the separate effects of similar-weather sizing, extra leverage, and the weather-skew rules.

The extra return also comes with much more risk. The final strategy's worst day is **−$35,473** and its maximum drawdown is **−$53,933**, compared with **−$7,154** and **−$16,908** for the fixed 1 MW tree. The statistical and risk comparisons are shown in more detail in Section 4.

These results look promising, but they do not prove that the strategy is ready for real trading. The data does not include the pricing node, exact bidding and clearing rules, and using day-ahead LMP would leak future information into the model since I don't think you're supposed to know the market clearing DA LMP when submitting bids. I also built the strategy using this dataset, so it still needs to be tested on a new period that was not used during the research.

---

## 1. Market context and main idea

I use three hourly CSV files covering electricity prices, temperature, and wind output. I assume the target-day weather values were available as forecasts before bidding and use them with the delivery hour to choose a position.

The [Yes Energy article](https://blog.yesenergy.com/yeblog/crypto-mining-power-consumption-atlas-power) that inspired this project offers one possible explanation for the highly volatile part of the data. It says that the load-driven Charlie Creek–Watford constraint was heavily congested while Atlas Power was operating. It also says that the DA market underestimated this congestion compared with the RT market and that the constraint almost disappeared on March 1, 2024. The data shows a similar timing pattern. The mean absolute \(RT-DA\) spread is **$85.75/MWh from March 2023 to February 2024**, but only **$20.94/MWh after March 1, 2024**.

The timing matches, but the data cannot prove that Atlas caused the change. The CSV files do not identify the node or include Atlas load, constraint shadow prices, power flows, or local generation. Because of this, I do not create a fixed “Atlas period” rule. Instead, I use recent rolling data so the model can learn a pattern and reduce its position if that pattern disappears.


![DA and RT spread through time](Analysis/output/eda/plots/10_da_rt_spread_over_time.png)

---

## 2. Data exploration and preparation

### 2.1 Cleaning the data

I first read the price, temperature, and wind files separately. I converted the needed columns to numbers and matched the files by date and delivery hour. When a date-hour key was duplicated, I removed all rows with that key because there was no safe way to know which value was correct. After joining the files, I also removed rows with missing or invalid required values.

| Data issue | Observation | Treatment |
| --- | ---: | --- |
| Price rows | 17,559 | Check before joining |
| Duplicate price keys | 2 keys / 4 rows | Remove every row with an unclear duplicate key |
| Price rows with a missing required value | 2 | Remove with the finite-value filter |
| Weather coverage | Ends Sep. 30, 2024 | The extra Oct. 1 price day cannot be matched |
| Incomplete matched dates | 8 | Keep the available hours and flag the day as incomplete |
| Final matched sample | **17,529 hours** | Oct. 1, 2022–Sep. 30, 2024 |


### 2.2 The common direction is not the full story

The spread for the full sample has a strong positive skew of **2.31**:

| Statistic | RT − DA spread |
| --- | ---: |
| Mean / median | $1.02 / **−$10.81** per MWh |
| Positive / negative hours | 25.9% / **74.1%** |
| 5th / 95th percentile | −$119.55 / **$233.85** per MWh |
| Minimum / maximum | −$696.93 / **$1,120.57** per MWh |
| Mean absolute spread | **$55.49/MWh** |

The RT price is below DA in most hours, so always selling would win often. However, the less common positive RT spikes are much larger. The average loss in the worst 5% of always-sell hours is **−$404.33/MWh**, compared with **−$217.86/MWh** for always-buy. A possible reason is that the DA market sometimes underestimates RT scarcity or congestion.

This means that win rate alone does not tell the full story.

![Price and spread distributions](Analysis/output/eda/plots/01_price_and_spread_distributions.png)

### 2.3 Weather matters in a non-linear way

The basic Pearson correlations between weather and spread are small: **−0.066** for wind and **0.052** for temperature. However, I found more useful patterns when I looked at separate weather ranges:

| Condition | Mean spread | Mean absolute spread | Simple interpretation |
| --- | ---: | ---: | --- |
| Lowest wind decile | $11.56 | $88.78 | Low wind comes with larger RT upside risk |
| Highest wind decile | −$9.08 | $25.19 | Higher wind creates more small sell opportunities |
| Coldest temperature decile | −$23.80 | $60.54 | Very cold weather has a different spread direction |
| Hottest temperature decile | $8.60 | $81.67 | Very hot weather raises the spread and its size |

Wind shows the clearest pattern. Low wind is linked to much larger positive outcomes, while high wind is calmer and is not used as a special signal. Temperature behaves differently at each extreme: the coldest observations move the spread lower, while the hottest observations have larger positive outcomes. These are the three weather cases used by the final sizing layer.

One straight-line relationship cannot explain all of these cases. This is why a small decision tree makes sense: it can learn simple cutoffs and combinations, such as low wind during certain hours.

![Nonlinear weather relationship](Analysis/output/eda/plots/02_weather_deciles.png)

![Conditional spread percentiles across the weather distribution](Analysis/output/eda/plots/11_weather_spread_percentile_trends.png)

### 2.4 Delivery hour matters, but I leave out calendar month

The size of the opportunity changes by hour. Hours 10, 18, and 19 have the largest average absolute spreads. By including delivery hour, the model can learn that the same weather forecast may have a different effect at different times of day.

I do not use calendar month as a feature. There are only about two years of data, so each month appears only twice. The model could easily treat this one historical congestion event as a seasonal pattern that will repeat. Instead, the strategy retrains every month using the latest 180 days and gives more weight to recent observations. This lets seasonal and market changes enter the model indirectly. A separate seasonal model would make more sense if I had several years of data.

![Hourly opportunity](Analysis/output/eda/plots/05_hourly_opportunity.png)

---

## 3. How the strategy works

```mermaid
flowchart LR
    A[Wind forecast, temperature forecast,<br/>and delivery hour] --> B[Depth-3 regression tree]
    B --> C{Predicted RT − DA spread}
    C -->|≥ 0| D[Buy DA]
    C -->|< 0| E[Sell DA]
    D --> F[Find similar past weather<br/>at the same hour]
    E --> F
    F --> G[Choose base size<br/>between 0 and 1.5 MW]
    G --> H[Measure rolling spread skew in<br/>both wind and temperature tails]
    H --> I{Tail direction stable<br/>and agrees with tree?}
    I -->|Yes| J[Add up to 5 MW]
    I -->|No| K[Keep similar-weather base size]
    J --> L[Settle at RT and calculate P&L]
    K --> L
```

### 3.1 Choosing whether to buy or sell

For each prediction month, I follow these steps:

- Train on the previous **180 calendar days**, with the training period ending **two days before** the new month to avoid day-ahead leakage.
- Give more importance to recent observations. The weight falls by half every **45 days**.
- Limit the training spread at that window's **1st and 99th percentiles**. I keep every row, but stop the most extreme target values from having too much effect on the model.
- Fit a regression tree with a **maximum depth of 3** and **at least 250 rows in each final leaf**. Its inputs are wind, temperature, and delivery hour.
- Buy when the predicted spread is zero or positive and sell when it is negative.

I chose a tree instead of a linear ridge model because the data exploration showed cutoffs and combinations between weather and hour. A depth of 3 and large final groups help prevent the model from fitting noise and keep the monthly rules readable. A deeper model might capture more detail, but it would be hard to justify with such a short and unstable dataset.

I chose to refit the model monthly as another way to control overfitting. Even a small tree can change a split when one new day is added, so refitting every day could make it follow short-term noise. Keeping the tree fixed for one month gives each rule time to last. This does not fully solve overfitting because I chose the model and settings using this dataset. It still needs to be tested on a truly untouched period.

The monthly positions show how the policy adapted over time. Buying dominated in most months from April through September 2023, then selling dominated from October 2023 onward as the recent relationship between weather and the spread changed.

![Monthly buy and sell hours selected by the tree](Analysis/output/strategy/plots/02b_monthly_buy_sell_hours.png)

For example, the September 2024 tree is:

```text
===== Prediction month 2024-09-01 =====
Training: 2024-03-04 through 2024-08-30
|--- hour <= 6.50
|   |--- wind_farm_output <= 58.35
|   |   |--- value: [-6.30]
|   |--- wind_farm_output >  58.35
|   |   |--- wind_farm_output <= 266.05
|   |   |   |--- value: [0.44]
|   |   |--- wind_farm_output >  266.05
|   |   |   |--- value: [-5.08]
|--- hour >  6.50
|   |--- wind_farm_output <= 348.55
|   |   |--- temperature <= 25.15
|   |   |   |--- value: [-6.62]
|   |   |--- temperature >  25.15
|   |   |   |--- value: [-3.16]
```

The exact cutoffs are not the main point. What matters is that every prediction comes from a short path that can be checked and understood.

### 3.2 Using similar past weather to choose position size

The second part copies a basic trader thought process: *When the weather looked like this before at the same hour, did this type of trade work?*

For every target hour, the model looks back up to **365 days** and finds the **25 most similar observations from the same delivery hour**. I put wind and temperature on similar scales before measuring the distance between observations. Weather observations that are more similar receive more weight. More recent observations also receive more weight, with the time weight falling by half every **90 days**.

The position size is

$$
q=\operatorname{clip}\left(1+\text{similarity}\times(2P(\text{edge}>0)-1),\ 0,\ 1.5\right)\text{ MW}.
$$

In simple terms, the model starts with a 1 MW position:

- If close historical matches strongly support the tree's direction, the size moves toward 1.5 MW.
- If close matches mostly disagree with the direction, the size moves toward 0 MW.
- If the historical comparison is weak or unclear, the size stays close to 1 MW.

The tree chooses the trade direction. The similar-weather search only changes the confidence and position size. Separating these two jobs makes the direction easier to understand. It also avoids asking the nearest-neighbour method to predict an exact spread in a market with large price spikes. On later walk-forward predictions, this layer has only a small positive correlation with actual spread (**0.044**), but it still adds **$27,094** of gross P&L, or **23.8%**, versus keeping every tree position at 1 MW.

![Walk-forward validation of the similar-weather sizing layer](Analysis/output/strategy/plots/08_analog_validation.png)

### 3.3 Adding risk when measured weather-tail skew agrees

The similar-weather size is only the starting point. The third layer checks whether wind or temperature is in either its high or low extreme:

The plot in [2.3](#23-weather-matters-in-a-non-linear-way) shows the weather pattern that motivates this layer.

- **Low or high wind:** the direction is learned from recent spreads in that tail.
- **Very cold or hot temperature:** the direction is also learned from recent spreads in that tail.

At the start of each prediction month, I use the last 365 days for the same delivery hour to set extreme temperature and wind percentiles. For each tail, I check whether both the average spread and the largest spread outcomes point positive or negative, and whether that direction remains consistent in recent periods. I combine the signed tail-skewness signals and turn their strength into an extra position size with

$$
q_{tail}=\min\left(5,\ 5\left|\frac{\text{measured combined skew edge}}{\text{recent mean absolute spread}}\right|\right)\text{ MW}.
$$

In simple terms, the historical tail data decides the direction and strength of the skew without using a direction chosen from the EDA. The formula scales that strength by the size of recent spreads, but extra risk is added only when the learned direction agrees with the tree. The total position is capped at **6.5 MW**.

### 3.4 Making sure future information is not used

For each target day, all actual DA and RT observations used for training come from D−2 or earlier. I use the target day's RT price only after all positions have been saved, when I calculate

$$
P\&L=position\times(RT-DA).
$$

I do not use target-day DA or ISO LMP as inputs because they are not known when the bid is chosen. Leaving them out also prevents future information from leaking into the model, and the strategy is still profitable without them.

I treat all hourly positions for an operating day, normally 24, as one group. A profit or loss from an early hour cannot change a position later that day. The fitted tree, similar-weather comparison set, weather percentiles, and extreme-spread estimates stay fixed for the full prediction month. This reacts more slowly than refitting every day with data through D−2, but it lowers the chance of following short-term noise.

March 1, 2024 is only used to compare results before and after the market changed. The date is never given to the model and is never used as a trading rule.

---

## 4. Results and checks

### 4.1 Walk-forward results

The results below come from a **walk-forward backtest**, not a fully out-of-sample test. This is because I chose the strategy design and extreme-weather rules while researching this same dataset. Each prediction still uses only earlier training data, and all P&L values are gross.

| Strategy | Average MW | Gross P&L | Gross/MW | Daily Sharpe | Worst day | Max drawdown |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Measured weather-skew strategy** | **1.85** | **$426,943** | **$17.55** | 2.58 | −$35,473 | −$53,933 |
| Unmeasured directional tail zones, matched MW | 1.85 | $450,609 | $18.52 | **3.02** | −$33,851 | −$42,683 |
| All weather extremes, matched MW | 1.85 | $280,033 | $11.51 | 2.89 | −$17,221 | −$27,956 |
| Tree with similar-weather sizing, scaled to matched MW | 1.85 | $250,510 | $10.30 | 2.77 | −$14,641 | −$34,114 |
| Tree with similar-weather sizing | 1.04 | $141,150 | $10.30 | 2.77 | −$8,249 | −$19,222 |
| **Simple tree with fixed 1 MW position** | **1.00** | **$114,056** | **$8.66** | **2.52** | **−$7,154** | **−$16,908** |

Scaling the similar-weather strategy evenly to the exact same total MW keeps its efficiency at $10.30/MW and produces only $250,510. Increasing the size for every high or low wind and temperature extreme raises this to $280,033, but it is still far below the measured-skew strategy. Therefore, simply taking larger positions does not explain the result.

The directional-zone comparison assumes that low wind and heat mean buy while cold means sell. It earns $450,609, which is $23,666 more than the measured-skew strategy, but those directions were chosen after looking at this evaluation period and therefore benefit from look-ahead bias.

**Important limitation:** the unmeasured directional-zone comparison is not a clean out-of-sample benchmark. Its individual trades do not use future data, but I chose the rules—buy on low wind, sell on cold, and buy on heat—after looking at the same evaluation period. Its result therefore includes look-ahead bias from the research process. It should be treated as a useful but optimistic check, not as independently proven performance. Any comparison with it has the same limitation.

![Cumulative P&L for the final strategy and directional benchmarks](Analysis/output/strategy/plots/05_all_strategy_cumulative_pnl.png)

### 4.2 Results before and after March 2024

| Period | Strategy | Average MW | Gross P&L | Gross/MW | Max drawdown |
| --- | --- | ---: | ---: | ---: | ---: |
| Apr. 2023–Feb. 2024 | Measured weather-skew | 2.08 | **$386,498** | **$23.17** | **−$53,933** |
| Mar.–Sep. 2024 | Measured weather-skew | 1.49 | **$40,445** | **$5.29** | **−$4,572** |

The final model takes less risk after March 2024 because the measured tail patterns become weaker or change direction. Average position size falls from 2.08 MW before the change to 1.49 MW after it. Gross P&L also falls from $386,498 in the earlier high-volatility period to $40,445 after the market change.

### 4.3 Robustness of the measured tail-risk result

The measured-skew strategy has statistically supported extra P&L compared with the simple fixed 1 MW tree, the similar-weather sizing method, and scaling that method to the same total MW. The comparison with adding size to every weather extreme is weaker, and the look-ahead directional-zone check performs better. This means the results support learning tail direction from past data, but they do not prove it is better than directional rules chosen with hindsight.

The result is concentrated in some months, but it does not depend completely on one month. Removing the best month still leaves **$188,442** of extra P&L. Removing the two best leaves **$116,231**, and removing the three best leaves **$85,697**.

![Monthly incremental P&L and added risk](Analysis/output/strategy/plots/07_monthly_increment_and_risk.png)

---

---

## Reproducing the analysis

Run these commands from the repository root:

```bash
python Analysis/exploratory_analysis.py
python Analysis/run_analysis.py
python Analysis/validate_strategy.py
```

`run_analysis.py` runs the tree, similar-weather benchmark, and measured-skew layer together. The hourly decisions, rolling percentile values, distribution statistics, training dates, tree rules, daily validation results, statistical comparisons, and charts are saved in [`Analysis/output/strategy`](Analysis/output/strategy/). The main process is in [`run_analysis.py`](Analysis/run_analysis.py), the skew sizing part is in [`weather_skew_strategy.py`](Analysis/weather_skew_strategy.py), the shared cleaning steps are in [`data_utils.py`](Analysis/data_utils.py), and the original benchmark validation tests are in [`validate_strategy.py`](Analysis/validate_strategy.py).
