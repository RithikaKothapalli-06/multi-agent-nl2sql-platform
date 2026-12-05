
# System Architecture

This diagram illustrates the major components of the multi-agent NL-to-SQL platform.

```mermaid
flowchart TD
    A["Business User"] --> B["Natural-Language Query"]

    B --> C["Agent Studio"]

    C --> D["LangGraph Supervisor"]

    D --> E["Specialized Agent Workflows"]

    E --> F["SQL Generation"]
    E --> G["MCP Tool Integration"]

    F --> H["SQL Validation - SQLGlot"]
    G --> H

    H --> I["Security and Query Constraints"]

    I --> J["PII Protection"]
    I --> K["Table-Join Enforcement"]

    J --> L["Automated SQL Correction"]
    K --> L

    L --> M["Databricks SQL"]

    M --> N["Query Results"]

    N --> O["Result Summarization"]

    O --> P["Business-Readable Response"]

    Q["Azure OpenAI"] --> D
    Q --> F
    Q --> O

    R["Caching"] -.-> C
    R -.-> M
```

## Architecture Components

| Component | Responsibility |
|---|---|
| Agent Studio | Entry point for natural-language interaction |
| LangGraph Supervisor | Coordinates agent workflows |
| Specialized Workflows | Handle different stages of request processing |
| SQL Generation | Produces SQL from natural-language questions |
| MCP Integration | Connects agent workflows with available tools |
| SQLGlot | SQL validation |
| Security Constraints | PII protection and table-join enforcement |
| Automated Correction | Supports SQL correction |
| Databricks SQL | Enterprise database interaction |
| Result Summarization | Converts query outputs into understandable responses |
| Caching | Supports repeated query workflows |
| Azure OpenAI | LLM integration |

Note: The connections in this diagram represent a conceptual system view. The precise MCP execution path, cache placement, and component ordering should be verified against your recollection of the implementation.
