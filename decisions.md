# Decisions

This file is the history of the project. Append an entry when a choice changes the work: the quantity, the data, the split, the model, the loss, or the action. Leave old entries in place. A later entry can reverse an earlier one. If a result depends on a random draw, record the seed under Why. The split entry records the cutoff date, or the seed and the fraction. The pull request that merges the code names this entry.

## 2026-10-28: quantity and data

- Decision. Forecast tonight’s low at Dulles (KIAD), in °F, and use that to decide whether GMU grounds pretreats lots overnight. Data: NOAA daily climate records for the Dulles station.
- Why. The files are public and easy, the quantity is one number per night, and missing a freeze costs more than extra salt.
- Alternative. Next-day Capital Bikeshare trip counts for overnight rebalancing. Same “forecast, then staff” shape, but more download and cleaning for a two-person project that has to land a proposal today.
- Revisit. Switch if Dulles air temperature is too far from campus pavement, or if real freeze nights are too rare in the held-out window to score the decision.

## 2026-11-17: preliminary target and data

- Decision. Evaluate next-day Dulles daily minimum air temperature using NOAA USW00093738, complete years 2000–2025, as an explicitly imperfect proxy for the proposed overnight campus-pavement target. Team review pending.
- Why/evidence. NOAA metadata identifies Dulles; 9,497 valid daily minima are available. Source and snapshot SHA-256 are in data/README.md. Daily records cannot isolate the overnight window or identify campus ice.
- Alternative. Time-aligned hourly or pavement observations fit the operational target better but need further data and availability checks. Do not claim the daily analysis measures the original overnight-pavement outcome.
- Revisit. Obtain hourly/pavement data or explicitly revise the final question before operational claims. Audit station history and historical publication timing. Archive the exact snapshot on the data release; no raw data enters Git.

## 2026-11-17: chronological split

- Decision. Train through 2018-12-31, calibrate uncertainty on 2019-01-01–2021-12-31, and test on 2022-01-01–2025-12-31. Forecast day t at afternoon t−1 with temperatures at t−2 and t−3 plus calendar season. Team review pending.
- Why/evidence. Future dates represent forecasting. Exclude the incomplete origin day's daily minimum. Calendar reindexing before lagging preserves gaps. Train/calibration/test sizes are 6,937/1,096/1,461. No random split, scaling, feature selection, or fitting uses test rows.
- Alternative. A random split interleaves future weather regimes with training. Lag-1 daily minima risk using incomplete/unavailable information.
- Revisit. Use rolling-origin evaluation if results vary by year. Audit release delays: final t−2 records do not prove historical real-time availability. No random split seed is needed.

## 2026-11-17: baseline, model, and uncertainty

- Decision. Compare persistence TMIN(t−2) with ordinary least-squares regression on TMIN(t−2), TMIN(t−3), and annual sine/cosine. Estimate each forecast distribution from its own calibration residuals. Team review pending.
- Why/evidence. These encode persistence and seasonality without hyperparameter search. Held-out MAE: regression 6.14°F, persistence 7.40°F. Regression nominal 90% coverage is 89.46% overall, 84.63% in November–March. Residual lag-1 correlation is 0.485, contradicting independent-noise behavior. Simulation seed: 600. Fits and empirical probabilities are deterministic.
- Alternative. Trees, neural networks, or archived operational forecasts may capture weather dynamics better but add complexity or data requirements. This analysis does not establish superiority over an operational weather forecast.
- Revisit. Cold-season undercoverage, serial correlation, extremes, and annual cold bias warrant better predictors and rolling-origin checks. Do not repeatedly tune against the existing test results.

## 2026-11-17: loss sensitivity

- Decision. Report r=2,5,10 assumed penalty units per missed freezing day versus one unit per unnecessary-treatment day. Regret is r×misses+unnecessary_flags. Flag when predicted freezing probability is at least 1/(r+1). Keep the operational ratio undecided.
- Why/evidence. The proposal supplies no actual GMU dollar costs. The student approved reporting all three scenarios. Test persistence/regression penalties: 349/260 (r=2), 450/348 (r=5), 500/409 (r=10). At r=5, misses are 36/21 and unnecessary flags 270/243. Always/never-flag policies are also reported.
- Alternative. Selecting one ratio would hide an unsupported assumption; claiming dollars would invent costs. RMSE alone does not measure the stated decision.
- Revisit. Get real treatment costs, effectiveness, wetness information, and missed-ice consequences. Freezing air is not an ice observation. Correct-treatment costs are omitted: these are regret comparisons, not full operating budgets.

## 2026-11-17: instructor issue #1 — overnight target, margin, and reactive baseline

- Decision. Supersede the daily/32°F evaluation with an hourly-sampled 18:00–08:00 America/New_York overnight minimum, forecast at 16:00 on the evening date. Use the two previously completed overnight minima and season. Primary comparison is waiting to see ice, which provides no preventive treatment and misses that night's proxy freeze. Keep persistence only as an additional forecast benchmark. Follow issue #1's below-32 mapping with explicit assumed margins 2,4,6°F (cutoffs 30,28,26°F), crossed with the existing cost ratios 2,5,10. Compare all scenarios without picking a best-looking test assumption. Team review pending.
- Why/evidence. The student supplied the professor's feedback and requested that plots/analysis reflect it; source: https://github.com/mrahma32/aii600-final-project/issues/1 . Actual hourly records fix the daily/overnight mismatch. NOAA ISD-Lite station 724030-93738 is verified as KIAD; 9,077 of 9,132 candidate 2000–2024 nights have every expected hourly slot. Complete-case lagging leaves 6,795 train, 1,096 calibration, 1,093 test nights. Test ends 2024-12-31 because the legacy archive stops during 2025, not because of the score. At margin 4°F and ratio 5 (one illustrative scenario), waiting misses 104 nights and salts none unnecessarily; forecast misses 10 and salts 153 unnecessarily: penalties 520 versus 203. All nine scenarios are in fig/decision_scores.csv. Forecast MAE is 5.74°F versus persistence 6.46°F. Nominal 90% coverage is 88.11% overall and 80.40% in November–March. Simulation seed remains 600.
- Alternative. Retain calendar-day TMIN, a 32°F cutoff, and persistence as the required baseline. That fails the professor's stated target/margin/baseline feedback. Selecting one unmeasured offset or cost ratio would conceal assumptions; sensitivity is retained. Use strict p > Cw/(Cm+Cw), standing down at exact equality (equal expected regret), to match 'exceeds'.
- Revisit. No paired campus pavement observations justify these margins or even the direction of the physical transfer; the professor's below-32 convention is implemented as an explicit sensitivity assumption, not calibrated lot-freeze truth. ISD-Lite removes quality flags and can miss between-hour minima. Complete-case filtering, historical reporting delays, cold-season undercoverage, wetness and salt effectiveness require checks. The reactive baseline is the professor's stylized rule, not observed GMU behavior. Earlier daily results remain historical entries; this revision changes the target, sample, features and score definition, so changes are not an apples-to-apples model improvement. The old test was inspected; no prospective preregistration claim is made.

## 2026-11-17: easier explanations of this week's work

- Decision. Rewrite the current notebook and review notes in simpler language. Keep the data, model, formulas, assumptions, and scores the same. `PRELIMINARY_REVIEW.md` gives a plain-language explanation of all this week's decisions above.
- Why/evidence. Maheen asked for easier wording across this week's GitHub work so the team can follow and explain it.
- Alternative. Rewrite the earlier decision entries. We kept them as the course's required history and added this explanation instead.
- Revisit. Change any wording that the team finds confusing, while keeping the same meaning and clearly labeling assumptions. ChatGPT/Codex helped simplify the writing.

## 2026-12-01: talk action is the 4 p.m. salt rule

- Decision. For the three-minute talk, state one working rule: at 4 p.m., salt if $P(\text{Dulles overnight low}\le 28^\circ\mathrm{F})>1/6$, else stand down. That is the 4°F freeze margin and cost ratio 5 from the nine-case table. Held-out scores on the reason slide are wait-to-see-ice 520 versus forecast 203 (104 vs 10 missed nights; 0 vs 153 salted for nothing).
- Why/evidence. The notebook already uses this pair as the illustrative scenario, and a three-minute talk can defend one action. The other eight cases stay in `fig/decision_scores.csv`. Seed 600 is unchanged.
- Alternative. Leave the talk at “we tried nine cases” with no action, or pick 2°F or 6°F. Nine cases is not an action. The other margins are still unmeasured assumptions; 4°F is the middle case the notebook already highlights.
- Revisit. Change the slides if GMU names a dollar ratio or campus sensors give a measured freeze margin.

## 2026-12-02: clearer visuals for Mohammed's presentation

- Decision. Keep Mohammed's five-slide presentation and working 4 p.m. rule. Add a 520-versus-203 penalty bar chart beside the missed-warning and unnecessary-salting counts, highlight the 28°F and 1-in-6 thresholds, compare intended and observed winter interval coverage, and shorten the text while keeping the assumptions and detailed notes. Use a consistent green accent and an editable local style file.
- Why/evidence. Maheen requested the graph, moderate trimming, visual improvements, and then explicitly asked to push the finished slides. All numerical results remain unchanged: 104 versus 10 missed Dulles warning nights, 0 versus 153 unnecessary salt nights, 520 versus 203 penalty units, and about 80% observed coverage for nominal 90% winter intervals (80.4% before rounding). The five-slide order is unchanged; rendered slides were visually checked and have no content overflow or browser errors.
- Alternative. Keep the longer paragraphs or claim the forecast prevented 94 nights of campus ice. The shorter slide text is easier to follow while speaking, and the evidence only supports 94 fewer missed airport-temperature warning nights. The source does not measure actual campus ice. No model, margin, cost ratio, or test scores changed.
- Revisit. Adjust wording or font sizes if rehearsal reveals confusion or the classroom display is hard to read. Keep the unmeasured campus margin, assumed 5:1 costs, and weak winter interval coverage visible. ChatGPT/Codex helped edit the text, create editable charts, render the HTML, and check the layout.
