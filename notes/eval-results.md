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