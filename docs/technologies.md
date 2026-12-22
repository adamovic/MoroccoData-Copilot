# Technology stack

[Project overview](../README.md)

Versions come from the checked-in dependency lock, manifest or container image tag. A range reflects the declaration in the project.

| Technology | Category | Role in the project | Why it was chosen |
| --- | --- | --- | --- |
| Python 3.12 | Runtime | Backend, ETL and analytical tools | Data-processing and API ecosystem |
| FastAPI ≥0.115, Pydantic 2.14.4 | API and validation | Typed API payloads and structured question plans | Validated contracts and generated OpenAPI |
| PostgreSQL 17, pgvector on PG17 | Database and vectors | Versioned observations and optional semantic passage search | Relational integrity and vector search in one store |
| SQLAlchemy 2.0.x, Alembic ≥1.16 and <2, psycopg 3.3.9 for Copilot | Data access and migrations | Controlled relational queries, database access and schema evolution | Explicit schemas and reproducible migrations |
| Pandas 3.1.2, openpyxl 3.1.5, Pandera 0.36.0, pypdf 7.2.0 | Data preparation | Spreadsheet ingestion, reshaping, validation and page extraction | Checks structured inputs while preserving evidence from documents |
| LangGraph 1.2.25 | AI workflow | Runs the common six-stage request path | Explicit state and testable stages |
| Ollama, Qwen3, Qwen2.5 and Nomic Embed Text | Local inference | Optional question interpretation, documentary reformulation and embeddings | Allows local model execution with a deterministic fallback |
| React 19.3.1, TypeScript 5.9.3, Vite 7.3.8 | Frontend | Explorer, observation views and chat | Interactive views with typed API integration |
| Plotly 4.3.1, Tailwind CSS 4.3.5 | Visualization and UI | Interactive charts and responsive styling | Accessible controls and reusable layout utilities |
| Node 22, Nginx, Docker and Docker Compose | Build and runtime | Builds the UI, serves it and coordinates containers | Repeatable local development and demonstrations |
| pytest, Playwright 1.66.0, Ruff, Git and GitHub Actions | Quality and collaboration | Unit checks, browser journeys, linting and CI | Reproducible validation and team development |
| OpenAPI and Swagger UI | API documentation | Documents the REST endpoints and request contracts | Interactive inspection of request and response formats |
| MLflow Tracking | Optional evaluation tooling | Records local historical question-suite results | Compares results and timings across evaluation runs |
