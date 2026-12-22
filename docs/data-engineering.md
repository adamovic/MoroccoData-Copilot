# Data engineering and sources

[Project overview](../README.md) · [Architecture](architecture.md)

The core historical input is the HCP EMO workbook. It has 36 quarterly periods from 2017 through 2025 and 48 statistical series spanning six indicators and eight separate breakdowns. The pipeline expands the source from wide columns to 1,728 rows. An observation carries its indicator, period, population or territory, unit, value and source metadata. The documentary corpus preserves PDF page references for definitions. The HCP release describes the historical series as provisional and identifies a methodological break between ENE and EMO.

- [HCP publication and downloadable historical EMO series](https://www.hcp.ma/Principaux-indicateurs-trimestriels-retropoles-provisoires-du-marche-de-travail-selon-la-methodologie-EMO-Periode-de_a4343.html)
- [HCP EMO methodological document](https://www.hcp.ma/file/247931/)
- [ILOSTAT bulk data](https://ilostat.ilo.org/data/bulk/)

## ETL and consumption

```mermaid
flowchart TD
    A[Official workbooks, reports and bulk files] --> I[Acquire selected releases]
    I --> B[Audit source structure]
    B --> C[Reshape and normalize observations]
    C --> D[Validate schema, keys, values and coverage]
    D --> E[Register dataset versions in PostgreSQL]
    B --> P[Extract source-linked PDF passages]
    P --> F[Index passages for retrieval]
    E --> G[Read-only filtering and statistics]
    F --> K[Copilot response with evidence]
    G --> K
    G --> J[Explorer charts, tables and CSV]
    K --> J
```

The historical transformer rejects missing values or required descriptions. Pandera checks the prepared schema. Validation also covers duplicate keys and admissible values, with quarantine where applicable to international inputs. Missing source periods remain gaps in coverage. Database migrations and version metadata support repeatable publication and traceable reads.

The wider catalogue includes early 2026 EMO releases, the separate ENE regional unemployment history for 2015–2025 and selected international labour series. Available populations, territories and months depend on the input. The API checks comparability at the level of frequency, unit and supported breakdown.
