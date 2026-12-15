# Eval 1: Job Search Agent (2026-12-14)

## Setup
11 jobs labeled by me without looking at the agent's scores. Labels: Apply / Maybe / Skip.

## Result
The agent agreed with me on 9 of 11 (saved scores).
- 1 false negative: a relevant job fell just below the threshold.
- 1 false positive: a cybersecurity role was shown although it is a deal breaker.

## What I changed
Added a deal breaker rule for cybersecurity. Not yet verified: the job description was no longer available.

## What I learned
- The same job scored 39 and 49 in two runs. One run is not a measurement.
- 3 of 11 job descriptions could not be fetched later. Save the text on the day of labeling.
- Root cause of the variance: the model counted 2 or 3 missing requirements; the score cap turned that into a 10-point gap across the threshold.

## Decision (built)
Scores 35-39 now appear in the daily digest, marked "borderline", instead of waiting for the weekly list. Missing a good job is worse than seeing an irrelevant one. Jobs with a deal breaker or in excluded fields stay out.

## Eval 2: model comparison

Same 8 jobs, 3 runs each, same prompt. Sonnet agreed with my labels in 7 of 8 jobs, in every run, and no decision flipped between runs. Haiku agreed in 3, 3 and 6 of 8, and 5 of 8 jobs flipped decision between runs. Both models were stable on clear cases and noisy near the threshold.

Cost and latency were not measured reliably: every call carried about 45,000 tokens of fixed context, and haiku was unexpectedly slower.

Decision: stay on Sonnet. Small sample, so this is a product judgment and not a statistical result.