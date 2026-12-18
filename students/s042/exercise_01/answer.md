# Practice submission

For [59, 60, 61], two scores pass. Both 60 and 61 meet the minimum of 60.

I used `sum(score >= 60 for score in scores)` because “at least” includes equality.
Using only `>` would miss the score of 60.

| Scores | Expected | Actual |
| --- | --- | --- |
| [59, 60, 61] | 2 | 2 |
| [60] | 1 | 1 |
| [] | 0 | 0 |
