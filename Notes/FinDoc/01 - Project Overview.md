# Project Overview

> [!info] FinDoc · Note 01/09
> Project scope, stack, architecture decisions and key takeaways.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

## Note index

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]

---

## 1. Project Overview

FinDoc is an AI-powered Bank Statement Processing Agent designed to process, organise, categorise and analyse personal financial transactions across multiple banks.

The project separates financial intelligence from financial data management using the Model Context Protocol (MCP).

### Project Objectives

- Explore AI Agent development.
- Understand MCP Client and MCP Server architecture.
- Implement agent tool calling.
- Process and extract structured financial data.
- Identify recurring transactions and subscriptions.
- Support interchangeable LLM providers.
- Explore multi-agent architecture.
- Visualise personal financial data.
- Containerise and independently deploy services.

### Supported Banks

- DBS / POSB — consolidated account statements.
- Citibank — credit card statements.

OCBC support is deferred.

Both repositories have been created; application implementation is not yet confirmed.

### Core Requirements

- Accept bank statements in PDF format.
- Identify the bank, account and statement period.
- Archive original PDFs into bank-specific directories.
- Extract and normalise financial transactions.
- Categorise financial transactions.
- Identify recurring transactions.
- Retrieve historical financial records.
- Persist financial records through MCP.
- Prevent duplicate statement and transaction processing.
- Visualise financial information using Grafana.
- Containerise application services using Docker.
- Deploy independently on Railway.

---

## 3. Technology Stack

| Component | Technology |
|---|---|
| Agent Language | Python |
| Agent API | FastAPI |
| MCP Client | Python MCP SDK |
| PDF Processing | pdfplumber / PyMuPDF |
| Data Validation | Pydantic |
| Agent Orchestration | Custom Python Workflows |
| LLM Integration | Pluggable LLM Providers |
| MCP Server Language | Java |
| MCP Server Framework | Spring Boot |
| MCP Integration | Spring AI |
| MCP Transport | Streamable HTTP |
| ORM | Spring Data JPA / Hibernate |
| Database | PostgreSQL |
| Database Migration | Liquibase |
| Dashboard | Grafana |
| Containerisation | Docker |
| Local Development | Docker Compose |
| File Storage | Railway Persistent Volume |
| Deployment | Railway |
| Version Control | Git |
| Repository Strategy | Multi-Repository |

### Technology Decisions

Python is selected for the Agent because of its extensive AI, document processing and agent development ecosystem.

Spring Boot is selected for the MCP Server because it provides a structured foundation for:

- Business logic.
- Database transactions.
- Data validation.
- Security.
- Persistence.
- MCP tool exposure.

Liquibase will manage database schema changes.

Docker will standardise application runtime environments across local development and Railway deployments.

The specific LLM providers, Python libraries and compatible framework versions will be finalised during implementation.

---

## 29. Architecture Decision Summary

| Decision | Selected Approach |
|---|---|
| Project Name | FinDoc |
| MVP Banks | DBS/POSB and Citibank; OCBC deferred |
| Business Rules | Confirmed; see [[03 - Business Requirements]] |
| Merchant Rules | Agent-owned configuration file; no merchant or rule tables for MVP |
| Database Design | 7-table MVP approved; 5-table foundation first; physical schema pending implementation |
| Repository Strategy | Multi-Repository |
| Agent Repository | findoc-agent |
| MCP Server Repository | findoc-mcp-server |
| Agent Language | Python |
| MCP Client | Python MCP SDK |
| Agent API | FastAPI |
| Agent Orchestration | Custom Workflows Initially |
| MCP Server Language | Java |
| MCP Server Framework | Spring Boot |
| MCP Integration | Spring AI |
| MCP Transport | Streamable HTTP |
| Database | PostgreSQL |
| Database Ownership | MCP Server |
| Database Migration | Liquibase |
| Migration Execution | Application Startup for MVP |
| ORM | Spring Data JPA / Hibernate |
| PDF Storage Ownership | Agent |
| PDF Storage | Railway Persistent Volume |
| PDF Storage Mount | /data |
| Dashboard | Grafana |
| Dashboard Access | Read-only Reporting Views |
| Containerisation | Docker |
| Dockerfile Strategy | One per Application Repository |
| Docker Build Strategy | Multi-stage where appropriate |
| Local Development | Docker Compose |
| Production Orchestration | Railway |
| Container Registry | Not required for MVP |
| Deployment Strategy | Independent Services |
| Network Strategy | Railway Private Networking |
| Configuration | Environment Variables |
| LLM Strategy | Bring Your Own LLM |
| Initial Agent Replicas | One |
| Multi-Agent Architecture | Future Enhancement |

### Outstanding Design Decisions

- Finalise physical definitions for the approved seven-table MVP, including overlapping statement handling.
- Final indexes and unique constraints.
- MCP input and output schemas.
- MCP authentication mechanism.
- Compatible Java and Spring Boot versions.
- Compatible Spring AI version.
- Python version and dependency management.
- Initial LLM provider.
- PDF extraction libraries.
- Validate Citibank and DBS parser behaviour with anonymised fixtures; OCBC deferred.
- Handling password-protected statements.
- Recurring transaction evidence thresholds and grouping strategy; numeric scoring deferred.
- Statement and transaction reconciliation rules.
- Data retention policy.
- Retry and recovery strategy.
- File and database consistency strategy.
- Final Docker base image versions.
- Final Docker Compose configuration.
- Grafana provisioning deployment mechanism.
- Railway backup and recovery configuration.
- Railway resource allocation and hosting costs.

---

## 30. Key Takeaways

1. FinDoc separates financial intelligence from financial
   data management.

2. The Bank Statement Agent will be implemented in Python.

3. The MCP Client is embedded within the Python Agent
   and is not a standalone microservice.

4. The MCP Server will be implemented using Spring Boot
   and Spring AI.

5. Python and Java communicate through MCP without
   sharing implementation details.

6. PostgreSQL is an independent infrastructure service
   owned logically by the MCP Server.

7. Liquibase manages database schema changes.

8. Hibernate validates the database schema.

9. The Agent must never have direct database access.

10. All Agent-driven database operations must be performed
    through authorised MCP tools.

11. Original bank statements will be organised by bank,
    year and month within persistent file storage.

12. Financial calculations, validation and reconciliation
    should remain deterministic.

13. LLMs should be used for reasoning, categorisation
    and interpretation rather than unrestricted execution.

14. Recurring transaction detection is a core financial
    intelligence feature of FinDoc.

15. Grafana provides financial visualisation without
    requiring a custom frontend during the MVP.

16. The MCP Server must remain reusable by future agents.

17. The two repositories maintain independent development
    and deployment lifecycles.

18. Docker will be used from the beginning of development.

19. Each application repository will maintain its own
    Dockerfile.

20. Multi-stage Docker builds separate build dependencies
    from runtime dependencies where appropriate.

21. Docker Compose manages local development infrastructure.

22. Railway independently manages production deployments.

23. Liquibase migrations execute during application startup,
    not during Docker image builds.

24. The MCP Server remains stateless.

25. Original PDFs and PostgreSQL records must exist in
    persistent storage outside ephemeral container filesystems.

26. Secrets must be injected at runtime and must never
    be embedded in Docker images.

27. Application health checks must verify readiness.

28. Security, financial data integrity and privacy must
    be incorporated throughout the architecture.

29. Multi-agent architecture should only be introduced
    after the single-agent workflow is reliable.

30. The MCP Server is the first implementation priority.

---

## Related notes

- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[08 - Docker and Railway Deployment]]
- [[09 - Development Roadmap]]
