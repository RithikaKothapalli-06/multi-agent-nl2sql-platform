
# Natural Language-to-SQL Workflow

This diagram illustrates the request-processing stages involved in translating business questions into database queries.

```mermaid
flowchart TD
    A["User Enters Natural-Language Question"]

    A --> B["Request Processing"]

    B --> C["Supervisor-Based Routing"]

    C --> D["Specialized Agent Workflow"]

    D --> E["SQL Generation"]

    E --> F["SQLGlot Validation"]

    F --> G{"SQL Valid?"}

    G -->|No| H["Automated SQL Correction"]

    H --> F

    G -->|Yes| I["Apply Query Constraints"]

    I --> J["PII Protection"]

    I --> K["Table-Join Enforcement"]

    J --> L["Databricks SQL Interaction"]
    K --> L

    L --> M["Retrieve Query Results"]

    M --> N["Result Summarization"]

    N --> O["Business-Readable Response"]
```

## Workflow Description

1. The user submits a question in natural language.
2. The request is processed by the platform.
3. The LangGraph supervisor coordinates the relevant workflow.
4. A specialized workflow generates the SQL query.
5. SQLGlot validates the generated query.
6. Automated correction supports queries that require modification.
7. PII protection and table-join enforcement are incorporated.
8. The validated query interacts with Databricks SQL.
9. The results are retrieved and summarized.
10. A business-readable response is returned.

The diagram represents the documented functional stages, not a verified execution trace of the original application.
