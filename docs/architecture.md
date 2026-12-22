# Architecture and UML

[Project overview](../README.md) · [Version française](../README.fr.md)

## Technical architecture

Docker Compose coordinates Nginx, the React frontend, FastAPI, PostgreSQL and the provisioning steps. Nginx serves the browser bundle and forwards API calls. FastAPI exposes catalogue, observation and chat operations. The application reads published views while the import and migration processes manage writes. The optional AI profile adds local Ollama and pgvector-backed semantic retrieval.

```mermaid
flowchart TB
    B[React in browser] --> N[Nginx web server]
    subgraph D[Docker Compose services]
        N --> A[FastAPI]
        A --> C[Catalogue and observation services]
        A --> G[LangGraph assistant]
        C --> P[(PostgreSQL 17)]
        G --> T[Statistics and retrieval tools]
        T --> P
        I[Import and indexing] --> P
    end
    S[Published statistical sources] --> I
    G -. optional model calls .-> O[Ollama local runtime]
    T -. optional embeddings .-> O
```

## Use cases

```mermaid
flowchart LR
    R[Reader or analyst]
    M[Data maintainer]
    subgraph A[MoroccoData Copilot]
        C([Browse catalogue])
        F([Filter and export observations])
        Q([Ask a question or follow-up])
        S([Inspect references])
        I([Prepare and validate input releases])
        P([Publish versioned data and index documents])
    end
    R --> C & F & Q & S
    M --> I & P
    I --> P
```

## Request sequence

```mermaid
sequenceDiagram
    actor Reader
    participant UI as React Copilot
    participant API as FastAPI
    participant Flow as LangGraph
    participant Tools as Controlled tools
    participant Store as PostgreSQL or document retrieval
    Reader->>UI: Ask a question or follow-up
    UI->>API: Question and previous resolved search
    API->>Flow: Start request workflow
    Flow->>Flow: Interpret and validate parameters
    alt Parameters and coverage are sufficient
        Flow->>Tools: Run bounded request
        Tools->>Store: Read published observations or passages
        Store-->>Tools: Values, metadata or passages
        Tools-->>Flow: Evidence
        Flow->>Flow: Verify evidence and compose response
    else More information or coverage is needed
        Flow->>Flow: Prepare clarification or scope message
    end
    Flow-->>API: Structured result
    API-->>UI: Answer, references and optional chart
    UI-->>Reader: Display response
```

## Conceptual class diagram

```mermaid
classDiagram
    class QueryPlan {
        intent
        indicator
        period
        geography
        population
        operation
    }
    class DatasetVersion {
        source
        version
        coverage
    }
    class Observation {
        period
        indicator
        population
        value
        unit
    }
    class DocumentPassage {
        source
        page
    }
    class Answer {
        status
        summary
        references
    }
    DatasetVersion "1" o-- "*" Observation
    QueryPlan ..> Observation : selects
    QueryPlan ..> DocumentPassage : retrieves
    Answer ..> Observation : cites
    Answer ..> DocumentPassage : cites
```

## Tool orchestration

The HTTP assistant uses a shared LangGraph workflow with six stages. The statistics, catalogue and document components are bounded tools called by the workflow. The model can classify intent and propose parameters. It has no field for executable SQL or answer values in the structured plan.

```mermaid
flowchart LR
    Q[Question and search context] --> I[1. Structured interpretation]
    I --> V[2. Parameter validation]
    V --> D[3. Catalogue discovery]
    D --> E[4. Execute selected tools]
    E --> S[Statistical lookup]
    E --> C[Catalogue lookup]
    E --> R[Document retrieval]
    S --> P[5. Evidence checks]
    C --> P
    R --> P
    P --> A[6. Compose sourced response]
    L[Optional local LLM] -. proposes plan .-> I
```

Explicit filters and frequencies are checked before execution. A missing or ambiguous period can trigger a clarification. Statistical output requires finite observations, source metadata and a dataset version. Documentary output cites relevant pages. Lexical search works locally, and semantic search can use Ollama embeddings and a pgvector index. When the optional model is unavailable, supported formulations can follow the deterministic path.
