# Improvement Plan

Written: 30 December 2026

This document lists what to improve in the project, why, and in what order. It is based on reading the code and checking two real reports (NVDA and AAPL). None of the items below have been done yet.

**Main idea:** first make the reports correct, then find out whether the forecasts are any good, and only then add features.

## What we found in a real report (NVDA, 30 December 2026)

The last real closing price was **$140.11**.

| Date | Open | High | Low | Close |
|---|---|---|---|---|
| 30 Dec | 141.94 | 143.49 | 141.80 | 144.61 |
| 31 Dec | 147.28 | 147.55 | 139.07 | 142.82 |
| 1 Jan | 144.43 | 146.70 | 138.66 | 146.01 |
| 4 Jan | 145.11 | 148.09 | 144.05 | 145.56 |
| 5 Jan | 148.96 | 144.12 | 138.37 | 142.48 |

Problems:

- The report said prices show a "slight decline from the current level". In fact, all five forecast closes are **above** $140.11.
- It gave a forecast for 1 January, when the US market is closed.
- It was titled "7-Day", but has 5 days.
- It said there was no recent news, although there was.
- It was signed "Bloomberg Financial Services", which is made up.
- Some prices are impossible: on 30 December the close is above the high, and on 5 January the open is above the high.

## What we found in a second report (AAPL, 30 December 2026)

This one was worse. The forecast closes were copied correctly, but most other numbers were **made up by the AI**.

| Item | Report | Real |
|---|---|---|
| Current price | $298.50 | $343.40 (close on 29 December) |
| 52-week range | $210 to $310 | $243.42 to $360.83 |
| 50-day average | $295.20 | $345.72 |
| RSI | 58.3 | 39.3 |
| Quarterly revenue | $95.2B | $114.5B |
| Quarterly EPS | $6.45 | $2.10 |

- **Why:** the AI only receives the 5 forecast prices and the news, so it filled the other sections with invented numbers.
- **Wrong verdict:** the forecast was 12% to 14% **below** the real price, but the report said "BULLISH, confidence HIGH".
- **Unlikely forecast:** such a large fall in one day probably shows a weakness in the model, not a real signal.

## Summary

| Step | Goal | Priority | Size |
|---|---|---|---|
| 1 | Correct the reports | High | Small |
| 2 | Test the forecasts fairly | High | Medium |
| 3 | Make the app safe and reliable | High before sharing it, otherwise medium | Medium |
| 4 | Improve the model | Medium, after Step 2 | Large |
| 5 | Add features | Low | Medium |

## Step 1: Correct the reports

| # | Problem | What to do | Where |
|---|---|---|---|
| 1.1 | The AI writer never sees the latest real price or other real figures | Add the last close, % change, 52-week range, averages and RSI to the text it receives. Add company results only if they come from a real source | `src/agents/graph.py:141` |
| 1.2 | Market holidays are included | Use a US stock market calendar instead of plain weekdays | `src/inference.py:35` |
| 1.3 | "7-Day" is wrong | Change it to "5-day" | `src/agents/graph.py:141`, `src/agents/tools.py:73`, `src/agents/nodes.py:60` |
| 1.4 | The report claims to be from Bloomberg | Remove "Bloomberg" from the prompts, tell the AI not to sign the report, and add "not financial advice" | `src/agents/nodes.py:112`, `:163`, `:173` |
| 1.5 | Failed news looks like "no news" | Show "news could not be loaded" when fetching fails. Set a Finnhub key in `FMI_API_KEY` | `src/agents/tools.py` |
| 1.6 | The verdict comes from searching for words in the draft | Calculate it from the forecast (see the rule below) | `src/agents/nodes.py:129` |
| 1.7 | "Confidence" is also a word search: "52-week high" gives "High" | Remove it until it can be based on past accuracy | `src/agents/nodes.py:136` |
| 1.8 | Impossible high and low prices | Make the high the largest and the low the smallest of the day's prices. This tidies the output; it does not make the model more accurate | `src/inference.py:31` |
| 1.9 | A Neutral verdict is shown in red, like Bearish | Give Neutral its own colour | `frontend/app.py` |
| 1.10 | The AI invents numbers it was not given | Tell the writer and the Critic: "Use only the numbers provided. If something is missing, leave it out" | `src/agents/nodes.py:112`, `:163` |
| 1.11 | Nothing stops a report with invented numbers | Compare every number in the final report with the data provided. If one does not match, try again once, then show an error instead of the report. Do not save rejected reports | `src/agents/graph.py`, after the Critic |
| 1.12 | A very unlikely forecast still gets a verdict | If any forecast close is more than 10% away from the latest real close, show a warning instead of a verdict | `src/agents/graph.py` |

**Suggested verdict rule** (a starting point, to be adjusted after Step 2). Compare the last forecast close with the latest real close:

- More than 2% higher: **Bullish**
- More than 2% lower: **Bearish**
- Otherwise: **Neutral**

Check the 10% limit (1.12) first. If it is passed, show the warning and no verdict. Both limits are starting points; stocks that move a lot may need a higher one.

NVDA example: $142.48 compared with $140.11 is +1.7%, so **Neutral**.

AAPL example: $296.83 compared with $343.40 is -13.6%, so **warning, no verdict**.

**Done when:** a new report has the correct latest price, no holidays, no Bloomberg wording, no numbers that were not provided, and a verdict (or warning) that follows the rules. Saved reports are reused for 24 hours, so test with a stock you have not used that day.

## Step 2: Test the forecasts fairly

Today's scores look better than they should, because:

- Practice and checking examples are mixed randomly and overlap (`src/pipelines/training_pipeline.py:88`, `:149`).
- The final score includes data the model was trained on (`:103`, `:191`).
- The scaler also sees all the data, including the checking part (`:84`, `:145`).

What to do:

| # | Action |
|---|---|
| 2.1 | Split by date: train on older years, check on a later period, and keep the newest year for the final test |
| 2.2 | Fit the scaler on the training years only |
| 2.3 | Compare with a simple guess: "the price stays the same as today" |
| 2.4 | Report the average error in % and how often the up/down direction was right |
| 2.5 | Save every live forecast, then fill in the real price later |

**Done when:** we can answer, for at least 5 stocks, "Does the model beat the simple guess on data it has never seen?"

If the answer is no, say so in the app and do not present the forecasts as useful.

## Step 3: Make the app safe and reliable

| # | Problem | What to do | Where |
|---|---|---|---|
| 3.1 | Anyone who can reach the backend can delete all models and data | Require a secret key for the reset and training addresses | `backend/api.py:378` |
| 3.2 | Any website is allowed to call the backend | Allow only the app's own addresses | `backend/main.py:28` |
| 3.3 | Grafana uses `admin/admin` | Move the password to `.env` and change it | `docker-compose.yml:75` |
| 3.4 | The page can load forever if the parent model is missing | Pass on the real task ID, then train the child when the parent is ready | `src/agents/graph.py:117`, `frontend/app.py:211` |
| 3.5 | Most library versions are not fixed, so a rebuild can break the app | Fix the versions in the requirements files | `backend/requirements.txt` and others |
| 3.6 | There are no automatic tests | Start with tests for the verdict rule, the 10% warning, invented numbers, holidays and high/low prices | New `tests/` folder |
| 3.7 | Report quality checks only look for words | Check that prices in the report match the forecast | `src/monitoring/agent_eval.py` |
| 3.8 | Grafana changes files that Git tracks | Stop tracking its plugins and database | `grafana/`, `.gitignore` |

**Done when:** reset is refused without the key, a brand-new install can produce a report without getting stuck, and the tests pass.

## Step 4: Improve the model

Do this only after Step 2, so that each change can be measured.

| # | Idea | Why |
|---|---|---|
| 4.1 | Predict the % change instead of the price | Price levels shift a lot over the years; % changes are easier to compare |
| 4.2 | Retrain on a schedule | Once a model exists, the app never updates it (`backend/api.py:121`, `:155`) |
| 4.3 | Show a price range, not one number | It is more honest about uncertainty |
| 4.4 | Add more information, such as earnings dates and overall market movement | Prices alone miss important events |
| 4.5 | Try simpler models too | A simple model may do as well and be easier to run |

Change one thing at a time, and keep it only if the Step 2 test improves.

**Please note:** short-term stock prices are very hard to predict. Even good work here may bring only a small improvement, or none.

## Step 5: Add features

- Automatic weekly report by email (the README says "weekly", but nothing schedules it)
- Compare several stocks side by side
- A page showing past forecasts against real prices (needs 2.5)
- Links to the news articles used in each report

## Suggested order

1. All of Step 1
2. Step 2
3. Step 3 (do 3.1 to 3.3 **before** anyone else can access the app)
4. Step 4
5. Step 5

## Progress checklist

- [ ] Step 1: Reports are correct
- [ ] Step 2: Forecasts are tested fairly
- [ ] Step 3: App is safe and reliable
- [ ] Step 4: Model is improved and measured
- [ ] Step 5: New features are added

*This project is for learning. Its forecasts are not financial advice.*
