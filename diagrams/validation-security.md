
# SQL Validation and Security Architecture

This diagram focuses on the validation and security mechanisms incorporated into the NL-to-SQL workflow.

```mermaid
flowchart TD
    A["LLM-Generated SQL"]

    A --> B["SQLGlot Validation"]

    B --> C{"Validation Result"}

    C -->|Invalid| D["Automated SQL Correction"]

    D --> B

    C -->|Valid| E["Query Constraint Checks"]

    E --> F["Table-Join Enforcement"]

    E --> G["PII Protection"]

    F --> H["Validated Query"]
    G --> H

    H --> I["Databricks SQL"]

    I --> J["Query Results"]

    J --> K["Result Summarization"]
```

## Validation Components

### SQLGlot Validation

SQLGlot was integrated to validate generated SQL and support automated correction workflows.

### Table-Join Enforcement

Table-join enforcement was incorporated to help constrain query generation according to required table relationships.

### PII Protection

PII protection was included as part of the platform's enterprise data security considerations.

### Automated SQL Correction

The correction workflow supports handling SQL issues identified during validation.

## Engineering Considerations

- SQL syntax validity.
- Correct table relationships.
- Sensitive information handling.
- Query reliability.
- Safe interaction with enterprise databases.
