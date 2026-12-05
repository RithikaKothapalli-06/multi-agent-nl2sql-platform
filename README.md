
# Multi-Agent Natural Language-to-SQL and Enterprise Data Intelligence Platform

A supervisor-based multi-agent platform designed to enable natural-language interaction with enterprise databases using LLM-powered SQL generation, agent orchestration, MCP integration, and query validation.

## Overview

Enterprise databases contain valuable information, but accessing that information often requires users to understand database schemas, table relationships, and SQL syntax.

This project involved developing Agent Studio, a multi-agent platform that allows business users to interact with enterprise data through natural-language queries.

Built using LangChain, LangGraph, Azure OpenAI, and Databricks SQL, the platform uses a supervisor-based architecture to coordinate specialized agent workflows for query generation, validation, and result interpretation.

The system incorporates MCP integration, SQL validation using SQLGlot, PII protection, table-join enforcement, automated SQL correction, result summarization, and caching.

## Problem Statement

Business users often depend on technical teams to retrieve information from enterprise databases.

Traditional database access requires knowledge of:
- SQL syntax and query construction.
- Database schemas and table relationships.
- Appropriate joins between related tables.
- Data access restrictions and sensitive information handling.
- Query debugging and correction.

The objective was to make enterprise data interaction more accessible through natural language while incorporating validation and security mechanisms into the agent workflow.

## Project Objectives

- Enable natural-language interaction with enterprise databases.
- Develop a supervisor-based multi-agent architecture.
- Coordinate specialized agent workflows using LangGraph.
- Generate SQL queries from natural-language questions.
- Integrate enterprise data access through Databricks SQL.
- Incorporate MCP-based tool integration.
- Validate generated SQL using SQLGlot.
- Enforce table-join constraints and PII protection.
- Support automated SQL correction and result summarization.
- Incorporate caching into the query workflow.

## System Architecture

- [System Architecture](diagrams/system-architecture.md)
- [Natural Language-to-SQL Workflow](diagrams/nl2sql-workflow.md)
- [SQL Validation and Security Architecture](diagrams/validation-security.md)

## Agent Orchestration

The platform uses a supervisor-based architecture to coordinate specialized agent workflows.

The supervisor is responsible for routing requests through the appropriate processing stages based on the user's query.

LangGraph was used to implement the orchestration workflow, while LangChain supported the LLM application components.

The architecture separates orchestration responsibilities from query generation, validation, and data interaction.

## Natural Language-to-SQL Workflow

The platform enables users to express database questions in natural language.

The workflow incorporates:

1. Natural-language query handling.
2. Supervisor-based request routing.
3. SQL generation using Azure OpenAI.
4. SQL validation using SQLGlot.
5. Table-join enforcement and PII protection.
6. Automated SQL correction where required.
7. Enterprise data interaction through Databricks SQL.
8. Result summarization for business users.

See [NL-to-SQL Workflow](diagrams/nl2sql-workflow.md).

## MCP Integration

Model Context Protocol (MCP) was integrated as part of the platform's tool interaction layer.

The integration supported the connection between agent workflows and available tools, enabling structured interaction with external capabilities.

## SQL Validation and Security

Generated SQL requires validation before it can be used to interact with enterprise data.

The platform incorporated several safeguards:

### SQL Validation

SQLGlot was used to validate generated SQL queries and support query correction workflows.

### Table-Join Enforcement

Implemented table-join enforcement to help ensure that generated queries followed the required table relationship constraints.

### PII Protection

Incorporated PII protection into the query workflow to address sensitive information handling.

### Automated SQL Correction

Integrated automated correction to address SQL generation and validation issues.

See [Validation and Security Architecture](diagrams/validation-security.md).

## Result Interpretation and Caching

The platform included result summarization to make database query outputs more accessible to business users.

Caching was also incorporated into the platform to support repeated query workflows.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Agent Frameworks | LangChain, LangGraph |
| LLM Integration | Azure OpenAI |
| Database Interaction | Databricks SQL |
| Tool Integration | MCP |
| SQL Validation | SQLGlot |
| Architecture | Supervisor-Based Multi-Agent System |

## Key Engineering Contributions

- Designed and developed a multi-agent NL-to-SQL platform.
- Implemented supervisor-based agent routing using LangGraph.
- Integrated Azure OpenAI for natural-language SQL generation.
- Connected agent workflows with enterprise Databricks SQL.
- Incorporated MCP for tool integration.
- Implemented SQL validation using SQLGlot.
- Added table-join enforcement and PII protection.
- Integrated automated SQL correction and result summarization.
- Incorporated caching into the query workflow.
- Worked on backend services and infrastructure automation supporting agent execution.

## Technical Challenges

### Natural-Language Interpretation

Converting business questions into database queries requires understanding the intended information, relevant schema elements, and relationships between tables.

### Query Reliability

LLM-generated SQL can contain syntax errors or incorrect table relationships. SQL validation and automated correction were incorporated to address these issues.

### Enterprise Data Security

Database interaction requires consideration of sensitive information and appropriate restrictions on query construction.

### Multi-Agent Coordination

A supervisor-based architecture was used to coordinate specialized workflows and organize the processing of user requests.

### Result Accessibility

Database query results need to be presented in a form that business users can understand without requiring them to interpret raw SQL output.

## Research Relevance

This project connects to several areas of applied AI research:

- Text-to-SQL and Semantic Parsing
- Multi-Agent Systems
- LLM-Based Reasoning and Tool Calling
- Agent Orchestration
- SQL Generation and Validation
- Reliable LLM Applications
- AI Security and Privacy
- Natural-Language Interfaces for Structured Data

## Potential Research Directions

The following are potential areas for further investigation, not claims of completed experiments:

- Evaluating the correctness of LLM-generated SQL.
- Comparing single-agent and supervisor-based NL-to-SQL architectures.
- Investigating schema-aware SQL generation.
- Studying automated SQL correction and its impact on query reliability.
- Evaluating the effectiveness of table-join constraints.
- Exploring secure tool execution in MCP-enabled agent systems.
- Investigating caching strategies for repeated natural-language queries.
- Studying PII protection in LLM-driven database applications.

## Project Outcomes

The project resulted in a multi-agent platform designed to make enterprise database interaction accessible through natural language.

Key outcomes included:

- Supervisor-based multi-agent orchestration.
- Integration of LLM-powered SQL generation with Databricks SQL.
- SQL validation and automated correction mechanisms.
- MCP-based tool integration.
- Incorporation of PII protection and table-join enforcement.
- Automated result summarization and caching.

## Confidentiality Notice

This repository contains sanitized technical documentation describing a professional project.

The original implementation was developed in a professional environment. Proprietary source code, internal database schemas, credentials, customer information, and confidential configurations are not included.

Architecture diagrams and examples are conceptual reconstructions of the documented system components and are not reproductions of internal company infrastructure.

---

**Focus Areas:** Agentic AI | Multi-Agent Systems | Text-to-SQL | LLM Engineering | MCP | SQL Validation | Enterprise AI
