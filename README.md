# etsofm: ETS Open Financial Model

An open financial model for KL to JB train fares, with demand forecasts from statistical and machine learning models.

Suppose Hyundai Rotem and CRRC both bid to supply new trains for KTMB's Electric Train Service (ETS) between Kuala Lumpur and Johor Bahru. What fare would each train need?

- **Interactive page, "Two trains, one track":** https://likrentai.github.io/etsofm/
- **Feasibility study:** https://likrentai.github.io/etsofm/feasibility-study.html

**The bids are hypothetical.** Neither Hyundai Rotem nor CRRC has made a bid for this study or taken part in it. Their prices are estimates from public contracts, and the study does not judge the quality of any train. This is a hobby project, made for education and learning. It is not financial advice.

## What it finds

All fares are averages over all ticket types for the full trip of 369 km, in the central scenario. They rise with inflation after 2027, and the profit is counted over 2027 to 2040 together.

| Fare of 2027 | Break-even | 5% profit | 10% profit |
|---|---|---|---|
| Hyundai Rotem | RM54 | **RM57** | RM60 |
| CRRC | RM50 | **RM53** | RM56 |
| CRRC, lease | RM62 | **RM65** | RM68 |

- **No clear winner.** The gap between the two bids is about RM3. Maintenance, the journeys a train makes in a day, and the price of a train can each move the fare by RM10 to RM19.
- **Loans can turn the order around.** With export bank loans on the terms of past projects, Hyundai Rotem would need RM48 and CRRC RM56.
- **Fare policy matters more than the train.** If the fare of 2027 is never raised, the planned 5% profit becomes a loss of 13 to 14%.
- **A bad surprise.** If a high-speed line opens in 2036 and takes 40% of the trips, a bought train loses about RM13 million in that year and the lease RM44 million, unless leased trains can be handed back.

## Open assumptions

Every assumption is listed in the feasibility study with its low, central and high value, and can be changed at the top of the notebooks. It is a fare and cost model for a feasibility study, and not a full company model with three linked statements (income, balance sheet, cash flow).

## How it is built

| Notebook | What it does |
|---|---|
| 00datacheck | Checks the ridership data and whether KL to Butterworth can teach KL to JB. |
| 01drivers | Measures how full the trains are and what moves the number of trips. |
| 02fivemodels | Tests five forecasting models at 12 dates: seasonal naive, SARIMAX, LightGBM, LSTM and Chronos-2. |
| 03scenarios | Estimates the people without a seat and draws four demand paths to 2040. |
| 04costs | Puts a price on each bid and on the whole service. |
| 05fares | Finds the fares and tests the frozen fare and the high-speed line. |
| 06webdata | Turns money into seats for the interactive page. |
| 07route | Prepares the small map. |
| 08forecastplots | Draws the forecasting plots. |
| 09feasibilitystudy | Draws the other charts and tests which assumption matters most. |

SARIMAX, a statistical model, won the test by the rule fixed before the run. LightGBM and the LSTM were practically level with it. The paths to 2040 rest on growth assumptions, not on machine learning.

**Python libraries**

| Library | Used for |
|---|---|
| statsmodels | SARIMAX forecasts, and the regressions on holidays and timetables |
| LightGBM | Gradient boosting forecasts, learned from all lines together |
| PyTorch | The LSTM neural network |
| chronos-forecasting | Chronos-2, a pretrained forecasting model from Amazon |
| SciPy | The estimate of the people without a seat (censored regression) |
| holidays | Public holidays of Malaysia and Singapore |
| pandas, NumPy, PyArrow | Ridership tables, and the cost and fare model itself |
| Matplotlib | Charts |

To run the notebooks: create a Python 3 virtual environment, `pip install -r requirements.txt`, and run them in order. Notebooks 00 to 03 need the yearly ETS ridership files (`ets_2020` to `ets_2026`) from [data.gov.my](https://data.gov.my/data-catalogue/ridership_od_ets) in `data/raw`, which are not in this repository. Notebook 02 downloads the Chronos-2 model, and notebook 07 downloads about 50 MB of map data. The tables in `data` are enough to run notebooks 04 to 06, 08 and 09.

To open the interactive page on your own computer, run `python -m http.server 8000` inside `docs` and go to http://localhost:8000. It uses three.js (docs/lib) and needs WebGL.

## Limits

The line opened in December 2025, so there is only one full year of data. The model expects over 70% more trips in 2027 than were sold in 2026, and it assumes that all new trains are there from the first day. At today's average fare of about RM90 (an observation, not a published figure) it shows profits of 30 to 43%, which suggests that some real costs are missing or too low. The full list is in the feasibility study.

## Data and credits

- **Ridership:** hourly ETS trips between stations, KTMB, through [data.gov.my](https://data.gov.my/data-catalogue/ridership_od_ets) (CC BY 4.0). The tables in `data` are derived from it.
- **Train prices, loans and costs:** public contracts and press reports, linked in the feasibility study and named in notebooks 04 and 05.
- **Map:** Natural Earth (public domain). It carries no opinion on disputed areas.

This is an independent project, not affiliated with or endorsed by KTMB, Hyundai Rotem, CRRC or any of the sources.

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. Data derived from the sources above remain under their terms. three.js (docs/lib): MIT, Copyright three.js authors. Fonts in docs/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026
