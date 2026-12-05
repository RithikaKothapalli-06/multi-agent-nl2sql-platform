
# Technology Decisions

| Technology | Role in the Project |
|---|---|
| Python | Application development |
| LangChain | LLM application integration |
| LangGraph | Multi-agent orchestration |
| Azure OpenAI | LLM integration and SQL generation |
| Databricks SQL | Enterprise database interaction |
| MCP | Tool integration |
| SQLGlot | SQL validation and correction support |

## Architectural Approach

### Why Multi-Agent Orchestration?

The platform used a supervisor-based architecture to coordinate specialized workflows instead of placing all processing responsibilities in a single agent.

### Why LangGraph?

LangGraph provided the orchestration framework for implementing supervisor-based routing and coordinating the workflow.

### Why SQL Validation?

LLM-generated queries require validation before database interaction. SQLGlot was integrated to support this requirement.

### Why MCP?

MCP provided a structured integration mechanism between agent workflows and available tools.

### Why Security Constraints?

Enterprise database interaction requires consideration of sensitive information and appropriate table relationships. PII protection and table-join enforcement were incorporated into the platform.
