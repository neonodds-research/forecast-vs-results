# NeonOdds Forecast vs results — football, 1 Nov – 8 Dec 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24986504.svg)](https://doi.org/10.5281/zenodo.24986504)

396 football matches across 13 competitions. Each row is a match that had a NeonOdds Forecast published before kickoff, next to the result.

Paper (PDF) and the archived copy of this data:
https://doi.org/10.5281/zenodo.24986504

Running record, updated after every match:
https://neonodds.com/track-record

## Reviews

- [Champions League, 3 Nov – 8 Dec 2026](reviews/champions-league-nov-dec-2026.md): 38 matches, 68 % hit rate.

## Protocol

- **Sample.** Every played match from 1 November to 8 December 2026 with a NeonOdds Forecast published before kickoff: 396 matches, 13 competitions. This is a pilot; no claim of statistical significance.
- **What is scored.** The 1X2 forecast (home, draw, away), compared with the outcome of the score shown on the match page. Exact scores are not scored.
- **Calls.** "Hit" means the most likely outcome in the forecast matched the result.
- **Exclusions.** Matches with no forecast before kickoff. In cup competitions, ties decided after extra time or on penalties carry no forecast-vs-result block, so they are not in the data. Cup rows therefore contain no draws, and cup hit rates are not comparable with league hit rates.
- **Not included.** How the forecast is produced.

## Columns (`data/neonodds-forecast-vs-results-2026-11-01_2026-12-08.csv`)

| column | meaning |
|---|---|
| competition | competition slug as on neonodds.com |
| kickoff_utc | kickoff, ISO 8601, UTC |
| home, away | clubs as named on neonodds.com |
| home_goals, away_goals | score shown on the match page |
| p_home, p_draw, p_away | last pre-match forecast, whole per cent |
| p_over_2_5 | probability of more than 2.5 goals, per cent |
| p_btts | probability that both teams score, per cent |
| xg_home, xg_away | forecast expected goals |
| url | match page, where forecast and result can be checked |

## Cite

NeonOdds Research (2026). *NeonOdds Forecast vs results, 1 November – 8 December 2026* (version 1). Zenodo. https://doi.org/10.5281/zenodo.24986504

## Licence

Data and text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: "NeonOdds Research, neonodds.com".
