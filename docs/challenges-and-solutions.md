
# Engineering Challenges and Approaches

## 1. Translating Business Questions into SQL

**Challenge:** Natural-language questions can be ambiguous and may require understanding database structures and relationships.

**Approach:** Integrated LLM-based SQL generation within a supervisor-coordinated workflow.

## 2. Coordinating Agent Workflows

**Challenge:** Different stages of query processing need to be coordinated.

**Approach:** Used LangGraph to implement supervisor-based agent routing.

## 3. SQL Reliability

**Challenge:** Generated SQL can contain syntax errors or require correction.

**Approach:** Integrated SQLGlot validation and automated SQL correction.

## 4. Enterprise Data Protection

**Challenge:** Query generation needs to account for sensitive information.

**Approach:** Incorporated PII protection and table-join enforcement.

## 5. Making Results Accessible

**Challenge:** Raw query results may not be immediately useful to non-technical users.

**Approach:** Integrated result summarization into the platform.
