# Results and evaluation

[Project overview](../README.md) · [Data engineering](data-engineering.md)

## Catalogue scale

| Measure | Recorded scope |
| --- | ---: |
| Historical HCP EMO quarterly observations | 1,728 |
| Historical HCP series | 48 |
| Extended catalogue observations | 6,036,587 |
| Observations of Morocco in the extended catalogue | 34,144 |
| Datasets | 82 |
| Countries in the extended catalogue | 52 |
| Indicator catalogue entries checked in browser acceptance | 1,239 |

The wider catalogue aggregates datasets with distinct coverage and definitions. The indicator entry count describes the catalogue navigation. The six core EMO indicators are counted separately from their historical series and breakdowns.

## Recorded internal validation

| Check | Result recorded in the project’s acceptance reports |
| --- | --- |
| Copilot unit tests | 19 passing tests and 28 passing subtests |
| Shared workflow unit tests | 13 passing |
| HTTP acceptance | 10 suites passing |
| Historical regression | 40 of 40 questions |
| Dedicated local model checks | 14 passing cases |
| Browser acceptance | Six suites with catalogue, conversation, chart and responsive journeys |
| Build and static checks | TypeScript, Vite and Ruff passed |

The local-model report records first interpretations of approximately **3–6 seconds** on the acceptance machine for the dedicated cases. Hardware, model loading and system load affect this figure. It is a local observation for interpretation latency. The counts above describe the original team’s validation records.

## Practical limits

The catalogue follows published availability. Some monthly series are discontinuous and model interpretation can require clarification. Comparisons depend on compatible coverage and definitions. The assistant preserves the previous resolved search for follow-ups. Evaluation of broader multilingual use, cloud service performance and predictive capabilities belongs to future work.
