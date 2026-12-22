![MoroccoData Copilot banner](assets/banners/moroccodata.svg)

# MoroccoData Copilot

[Lire en français](README.fr.md)

**Explore Moroccan socioeconomic statistics through conversational analytics, source-linked evidence and local generative AI.**

![Academic project](https://img.shields.io/badge/Academic_Project-EMSI-751c30)
![Private source code](https://img.shields.io/badge/Source_Code-Private-444)
![Project status](https://img.shields.io/badge/Status-Integrated_Prototype-22734d)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-087ea4?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-146b55?logo=langgraph&logoColor=white)

[Overview](#overview) · [Features](#key-features) · [Data](#datasets-and-sources) · [Architecture](#system-architecture) · [Preview](#application-preview) · [Results](#results-and-performance) · [Authors](#authors)

## Overview

MoroccoData Copilot is a final-year academic project in AI and Data Engineering at EMSI Casablanca. It combines a searchable labour-market catalogue, an interactive explorer and a natural-language assistant. Its initial focus is employment, unemployment and labour-force participation in Morocco, with international comparisons where definitions and coverage permit.

### Problem statement

Public statistics are spread across workbooks, releases and methodological documents. Understanding a series requires matching its indicators, dimensions, units and frequency to the correct source. That preparation slows manual analysis and creates a barrier for nontechnical readers.

### Proposed solution

The ETL pipeline standardizes published series and registers their provenance in PostgreSQL. The React explorer lets readers filter and chart published observations. For conversational analysis, a local LLM can interpret a question and LangGraph dispatches validated requests to statistical and documentary tools. The interface displays results with their sources, periods and units.

## Key features

| Capability | What the prototype does | Status |
| --- | --- | --- |
| Catalogue and data explorer | Searches datasets, filters published observations and displays tables, charts and CSV exports | Implemented |
| Labour-market analysis | Covers employment, strict unemployment and labour force, with supported breakdowns by sex, age and residence | Implemented |
| Comparison and temporal analysis | Compares compatible observations and charts published time series with frequency and coverage checks | Implemented |
| Conversational analysis | Accepts free-text questions, asks for clarification and carries forward the last resolved search | Implemented |
| Local LLM and documentary RAG | Structures queries and retrieves source-linked definitions. Semantic search and reformulation require optional local services | Implemented, configuration-dependent |
| Source traceability | Carries dataset versions and source references into answers, and page references into documentary results | Implemented |
| Predictive analysis and broader sector coverage | Proposed extensions for future iterations | Planned |

## Datasets and sources

The core HCP *Enquête sur la main-d’œuvre* (EMO) historical input spans **2017–2025**. Reshaping 36 quarterly periods across 48 series gives **1,728 observations**. The extended catalogue also includes early 2026 HCP releases, regional history and selected international series. Dimensions and periods vary by dataset. See the [data pipeline and quality controls](docs/data-engineering.md).

## System architecture

```mermaid
flowchart LR
    U[Reader] --> UI[React explorer and chat]
    UI --> N[Nginx]
    N --> API[FastAPI REST API]
    API --> G[LangGraph workflow]
    API --> PG[(PostgreSQL)]
    G --> S[Controlled statistics tools]
    G --> R[Document retrieval]
    S --> PG
    R --> PG
    G -. optional .-> O[Local Ollama]
    H[Published HCP and international sources] --> E[Validated ETL]
    E --> PG
```

Docker Compose runs the application services. The request flow, conceptual model and workflow are documented in [architecture and UML](docs/architecture.md). [Technology stack and versions](docs/technologies.md).

### Data engineering pipeline

Source acquisition → schema audit → reshaping and normalization → validation → versioned import → read-only analytics → sourced answers and charts.

### Generative AI and tool orchestration

The local model proposes a structured intent and filters. Pydantic and application checks validate the plan before the workflow selects catalogue, statistical or documentary tools. Statistical queries use controlled database reads, with calculations performed against retrieved values. The RAG path uses lexical retrieval and can use local embeddings with pgvector. The same workflow retains a deterministic path when the model is unavailable. [Workflow diagram and evidence checks](docs/architecture.md#tool-orchestration).

## Application preview

The integrated interface has four views covering overview, exploration, observations and Copilot. The explorer exposes published filters, tables and charts. Copilot shows sourced answers and can prompt for missing parameters. FastAPI exposes interactive API documentation. The [request sequence](docs/architecture.md#request-sequence) illustrates the flow.

## Example questions

| Question | Supported scope |
| --- | --- |
| Quel était le taux de chômage strict au T1 2025 au Maroc ? | One national quarterly observation |
| Comment le taux de chômage strict a-t-il évolué au Maroc du T1 2017 au T4 2025 ? | Quarterly history |
| Compare le taux de chômage strict en milieu urbain et rural au T1 2025. | Same indicator and quarter across residence categories |
| Quelle est l’évolution du taux d’activité au Maroc du T1 2020 au T4 2025 ? | Published quarterly participation rate |
| Que signifie le chômage strict et quel était le taux national au T1 2017 ? | Documentary definition and statistical lookup |

## Technical challenges

- **Heterogeneous sources.** Wide spreadsheets, reports and bulk extracts need source-specific preparation and a common observation model.
- **Comparable statistics.** Frequency, unit and breakdown checks prevent misleading comparisons. Missing periods are shown explicitly.
- **Reliable model output.** Typed interpretation, bounded tools and provenance checks keep answer values tied to observations and passages.
- **Conversation continuity.** Follow-ups reuse the previous resolved search while retaining explicit filters supplied in the new question.

## Results and performance

The internal acceptance reports record **6,036,587 observations across 82 datasets and 52 countries**, including **34,144 Moroccan observations**. They document **1,239 indicator catalogue entries**, 40 historical regression questions and local-model acceptance checks. These figures describe the project’s recorded validation. See [results, test scope and performance limits](docs/results.md).

## Skills developed

ETL design, data modelling, exploratory analytics, data quality, REST APIs, PostgreSQL, containerization, typed LLM integration, retrieval-augmented generation, workflow orchestration, UI integration and collaborative Git development.

## Roadmap

Future work includes extending coverage to additional socioeconomic domains, improving multilingual evaluation, adding observability and automated answer checks, and assessing cloud deployment and predictive analysis as separate capabilities.

## Authors

| Contributor | Programme | Profile |
| --- | --- | --- |
| Adam ELMERABET | AI & Data Engineering Student · EMSI Casablanca | [adamovic](https://github.com/adamovic) |
| Anwar EZZIRANI | AI & Data Engineering Student · EMSI Casablanca | [AnwarEzzy](https://github.com/AnwarEzzy) |

## Source code availability

This repository serves as a public showcase of MoroccoData Copilot, an academic project developed collaboratively by Adam ELMERABET and Anwar EZZIRANI.

The original source code is maintained in a private repository. This public repository provides an overview of the project's architecture, technologies, features and technical achievements.

Source code access may be considered upon request, subject to approval from both contributors.
