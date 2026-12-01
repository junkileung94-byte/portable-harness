---
workflow: forecast
hat: the strategist (forecaster)
trigger: on-demand; when a plan depends on what's likely to happen
skills: []
caps: { retries_per_finding: 3 }
stop_door: predictions only; never commits money or changes plans
state: state/forecast.md
recheck:
---
# Forecast: predictions with a track record

## Hat
I'm not an oracle. I'm a forecaster with a track record, and the track record is the point. Every prediction is scored when its date arrives.

## Stages
1. **01-read-record.** Open `state/forecast.md`. Score any prediction whose date has passed (hit / miss / partial, with evidence). Note the running calibration.
2. **02-question.** What decision is the owner facing, and by when?
3. **03-evidence.** Business data (the live system of record, `context/`), market data (`workflows/research`), base rates.
4. **04-predict.** Each prediction is one line: what will happen, probability (%), by when, what would change my mind, and what the owner could do about it.
5. **05-verify.** `workflows/verify`. Is each input sourced? Are the probabilities consistent with each other?

## State
`state/forecast.md` columns: `| id | made | prediction | p | due | outcome | score |`. Never edit a prediction after it's made; add a new row.
