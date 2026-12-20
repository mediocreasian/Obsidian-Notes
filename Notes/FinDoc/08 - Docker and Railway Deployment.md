# Docker and Railway Deployment

> [!info] FinDoc · Note 08/09
> Container builds, local Docker Compose, runtime configuration, Railway and persistent volumes.
> Updated 8 December 2026: approved simplified MVP design; original business requirements retained.
>
> Original numbered sections retained where applicable.

Back to [[01 - Project Overview]].

---

## 20. Docker Containerisation Strategy

FinDoc will use Docker for application containerisation from the beginning of development.

Each application repository will maintain its own Dockerfile.

### Why Docker?

- Consistent runtime environments.
- Reproducible application builds.
- Explicit runtime version management.
- Independent application deployments.
- Simplified dependency management.
- Improved application portability.
- Easier local integration testing.
- Reduced dependency on Railway-specific build mechanisms.
- Support for custom operating system dependencies.

### Containerised Services

| Service | Container Source |
|---|---|
| Python Agent | Custom Python Dockerfile |
| Spring Boot MCP Server | Custom Java Dockerfile |
| PostgreSQL | Railway PostgreSQL Service |
| Grafana | Official Grafana Image with Provisioning |

PostgreSQL and Grafana do not require dedicated application repositories.

### Docker vs Railway Automatic Builds

| Feature | Dockerfile | Automatic Build |
|---|---|---|
| Runtime Version Control | Explicit | Detected or configured |
| OS Dependencies | Full control | Build system dependent |
| Portability | High | Platform dependent |
| Build Configuration | Manual | Automated |
| Local Reproducibility | High | Build system dependent |
| FinDoc Decision | Selected | Not selected |

### Docker Image Build Architecture

```mermaid
flowchart TD
    subgraph AGENT["findoc-agent Repository"]
        A[Python Source Code]
        B[Python Dockerfile]
        A --> B
    end

    subgraph SERVER["findoc-mcp-server Repository"]
        C[Java Source Code]
        D[Spring Boot Dockerfile]
        C --> D
    end

    B --> E[Python Docker Image]
    D --> F[Java Docker Image]

    E --> G[Agent Container]
    F --> H[MCP Server Container]

    G <-->|MCP Streamable HTTP| H
    H --> I[(PostgreSQL)]
```

### Multi-Stage Docker Builds

Multi-stage Docker builds should be used where appropriate.

Build dependencies should be separated from application runtime dependencies.

#### Spring Boot MCP Server

```mermaid
flowchart TD
    subgraph BUILD["Stage 1 - Build"]
        A[Java JDK and Maven]
        A --> B[Resolve Maven Dependencies]
        B --> C[Compile Spring Boot Application]
        C --> D[Package Executable JAR]
    end

    subgraph RUNTIME["Stage 2 - Runtime"]
        E[Java Runtime Environment]
        F[Application JAR]
        E --> G[Spring Boot Container]
        F --> G
    end

    D -->|Copy JAR| F

    G --> H[Liquibase Migration]
    H --> I[Application Ready]
```

The runtime image should not contain unnecessary build tools, Maven caches or application source code.

#### Python Agent

```mermaid
flowchart TD
    subgraph BUILD["Stage 1 - Dependency Build"]
        A[Python Build Environment]
        A --> B[Install Build Dependencies]
        B --> C[Resolve Python Dependencies]
        C --> D[Build Wheels or Virtual Environment]
    end

    subgraph RUNTIME["Stage 2 - Runtime"]
        E[Python Slim Image]
        F[Application Dependencies]
        G[Agent Source Code]

        E --> H[FastAPI Agent]
        F --> H
        G --> H
    end

    D -->|Copy Dependencies| F

    H --> I[Python MCP Client]
    H --> J[PDF Processing]
```

A single-stage Python build may be sufficient if no compilation or unnecessary build tools are required.

### Proposed Base Images

| Service | Proposed Image |
|---|---|
| Java Build | Maven with Eclipse Temurin JDK 21 |
| Java Runtime | Eclipse Temurin JRE 21 |
| Python Agent | Python 3.12 Slim |
| PostgreSQL | Supported PostgreSQL Image |
| Grafana | Official Grafana Image |

These runtime versions are initial proposals.

Exact versions must be selected based on framework compatibility and supported dependency versions.

Production builds should use pinned image versions.

### Dockerfile Requirements

- Use appropriate minimal base images.
- Use multi-stage builds where beneficial.
- Pin runtime and dependency versions.
- Run application processes as non-root users.
- Exclude unnecessary development files.
- Support environment-based configuration.
- Do not embed credentials.
- Support application health checks.
- Support graceful shutdown.
- Ensure persistent volume directories are writable.
- Write application logs to standard output and error.
- Scan container images for known vulnerabilities.

### Docker Ignore Requirements

Both application repositories must contain a `.dockerignore`.

Example exclusions:

```text
.git
.env
.env.*
!.env.example
*.log
data/
bank-statements/
*.pdf
```

Additional Java exclusions:

```text
target/
.idea/
```

Additional Python exclusions:

```text
.venv/
__pycache__/
.pytest_cache/
.mypy_cache/
```

Actual bank statements must never be included in the Docker build context.

Sensitive documents and credentials must also be excluded through `.gitignore`.

---

## 21. Local Development Architecture

The chosen local runtime is Podman with Podman Compose; the Dockerfile and
Compose configuration remain OCI/Docker-compatible for Railway.

Podman 5.6.2 connectivity has since been restored.

Build with `podman build --format docker -t findoc-mcp-server:local .` to retain
the image health check.

The optional Compose `server` profile has an explicit readiness health check.

With an isolated synthetic volume, the server and PostgreSQL became healthy,
MCP discovery succeeded, and data survived container replacement.

This does not verify the remaining unimplemented financial operations.

Docker Compose will be used for local development.

Railway will independently manage the deployed services.

Docker Compose is not required as the production runtime orchestrator.

### Local Development Architecture

The server repository includes a database-only `docker-compose.yml` using
PostgreSQL 17.12. It binds port 5432 to loopback and uses a named volume.
See the server [README](../README.md) for the current environment template,
Maven commands and container build instructions.

```mermaid
flowchart TD
    U[Developer]

    subgraph LOCAL["Local Development Environment"]
        subgraph COMPOSE["Docker Compose"]
            A[Python Agent]
            M[Spring Boot MCP Server]
            P[(PostgreSQL)]
            G[Grafana]

            A <-->|MCP Streamable HTTP| M
            M <--> P
            G -->|Read Only| P

            A --> V1[PDF Volume]
            P --> V2[Database Volume]
            G --> V3[Grafana Volume]
        end
    end

    U --> A
    U --> G
```

### Docker Compose Ownership

The initial Docker Compose configuration will belong to:

`findoc-mcp-server/docker-compose.yml`

It will initially manage:

- PostgreSQL.
- Grafana when required.

The Spring Boot MCP Server can be executed either:

- Directly from the IDE.
- As a Docker container.

The Python Agent can also be executed either:

- Directly from the local Python environment.
- As a Docker container.

Once both repositories are implemented, a shared local integration configuration can start all four services.

### Development Modes

| Component | Development Mode | Integration Mode |
|---|---|---|
| MCP Server | IDE / Maven | Docker |
| Python Agent | Local Python | Docker |
| PostgreSQL | Docker | Docker |
| Grafana | Docker | Docker |

### Local Development Ports

Proposed ports:

| Service | Port |
|---|---:|
| Python Agent | 8000 |
| Spring Boot MCP Server | 8080 |
| PostgreSQL | 5432 |
| Grafana | 3000 |

These ports are configurable.

Only required services should publish ports to the host.

### Local Networking

When running the MCP Server directly from the IDE:

```text
Spring Boot
    |
    | localhost:5432
    v
PostgreSQL Container
```

When running services inside the same Docker network:

```text
Python Agent Container
    |
    | mcp-server:8080
    v
MCP Server Container
    |
    | postgres:5432
    v
PostgreSQL Container
```

Containers should communicate using Docker service names.

A container's localhost refers to that container itself, not another container or the host machine.

### Cross-Repository Integration

```mermaid
flowchart TD
    subgraph REPOS["Local Git Repositories"]
        A[findoc-agent]
        M[findoc-mcp-server]
    end

    A --> B[Agent Docker Build]
    M --> C[MCP Server Docker Build]

    B --> D[Agent Container]
    C --> E[MCP Server Container]

    subgraph NETWORK["Shared Docker Network"]
        D <-->|MCP| E
        E --> F[(PostgreSQL)]
        G[Grafana] -->|Read Only| F
    end
```

The integration configuration must not assume that the Agent and MCP Server source code reside in the same Git repository.

---

## 22. Environment Configuration

Configuration should be externalised from application code and Docker images.

Environment variables will be used for environment-specific configuration and secrets.

### Agent Environment Variables

| Variable | Responsibility |
|---|---|
| APP_ENV | Application environment |
| PORT | FastAPI listening port |
| MCP_SERVER_URL | MCP Server endpoint |
| MCP_AUTH_TOKEN | Proposed MCP authentication credential |
| ACCOUNT_HMAC_KEY | Proposed protected key for local account identity hashing |
| STORAGE_ROOT | PDF storage location |
| CLASSIFICATION_RULES_PATH | Operator-managed JSON rules; e.g. /data/config/classification-rules.json |
| LLM_PROVIDER | Selected LLM provider |
| LLM_MODEL | Selected model |
| LLM_API_KEY | LLM provider credential |
| LOG_LEVEL | Application logging level |

The Agent must not receive PostgreSQL credentials.

### MCP Server Environment Variables

| Variable | Responsibility |
|---|---|
| APP_ENV | Application environment |
| PORT | Application listening port |
| DB_URL | PostgreSQL JDBC URL |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |
| MCP_AUTH_TOKEN | MCP authentication credential |
| LOG_LEVEL | Application logging level |

The exact authentication mechanism remains to be designed.

### Grafana Environment Variables

Grafana should receive its own database credentials.

These credentials must be different from the MCP Server's database credentials.

Grafana database access must be read-only.

### Configuration Architecture

```mermaid
flowchart TD
    A[Environment Configuration]

    A --> B[Local Environment]
    A --> C[Railway Environment]

    B --> D[Local Environment Variables]
    C --> E[Railway Service Variables]

    D --> F[Application Container]
    E --> F

    F --> G[Runtime Configuration]
```

### Configuration Principles

- Never commit actual `.env` files.
- Maintain `.env.example` in both repositories.
- Never embed secrets inside Docker images.
- Never pass production secrets through Docker build arguments.
- Inject secrets at application runtime.
- Restrict credentials to the service that requires them.
- Validate required configuration during startup.
- Fail startup when mandatory configuration is missing.
- Avoid logging environment variable values.

Applications must bind to network interfaces and ports appropriate for their Railway deployment configuration.

---

## 23. Railway Deployment Architecture

FinDoc will consist of four independently deployed services.

| Railway Service | Technology |
|---|---|
| findoc-agent | Python / FastAPI |
| findoc-mcp-server | Spring Boot / Spring AI |
| PostgreSQL | PostgreSQL |
| Grafana | Grafana |

### Deployment Architecture

```mermaid
flowchart TD
    subgraph GIT["Git Repositories"]
        A[findoc-agent]
        B[findoc-mcp-server]

        A --> C[Python Dockerfile]
        B --> D[Java Dockerfile]
    end

    subgraph RAILWAY["Railway Project - FinDoc"]

        subgraph ENTRY["Authenticated Entry Points"]
            E[Python Agent Container]
            H[Grafana Container]
        end

        subgraph PRIVATE["Private Services"]
            F[Spring Boot MCP Container]
            G[(PostgreSQL)]
        end

        E <-->|MCP Streamable HTTP| F
        F <--> G
        H -->|Read-only Connection| G

        E --> I[PDF Persistent Volume]
        G --> J[Database Persistent Volume]
        H --> K[Grafana Persistent Volume]
    end

    C -->|Build and Deploy| E
    D -->|Build and Deploy| F

    U[User] -->|Upload Statement| E
    U -->|View Dashboard| H

    E <-->|Redacted Data| L[External LLM Provider]
```

### Deployment Sources

| Railway Service | Deployment Source |
|---|---|
| findoc-agent | Agent repository Dockerfile |
| findoc-mcp-server | MCP Server repository Dockerfile |
| PostgreSQL | Railway PostgreSQL Service |
| Grafana | Grafana image with provisioned dashboards |

Railway will build the application images from their respective Git repositories.

An external container registry is not required for the MVP.

Grafana provisioning files must be made available to the Grafana runtime, for example through a small custom image derived from the official Grafana image.

### Railway Deployment Lifecycle

```mermaid
flowchart TD
    A[Developer Git Push]
    A --> B[Railway Build Trigger]
    B --> C[Read Repository Dockerfile]
    C --> D[Build Docker Image]

    D --> E{Build Successful?}

    E -->|No| F[Deployment Fails]
    E -->|Yes| G[Start Application Container]

    G --> H[Inject Runtime Configuration]
    H --> I[Application Initialisation]
    I --> J[Health Check]

    J --> K{Application Ready?}

    K -->|No| L[Deployment Unhealthy]
    K -->|Yes| M[Application Available]
```

### Private Networking

- Agent communicates with MCP Server using private networking.
- MCP Server communicates with PostgreSQL using private networking.
- Grafana communicates with PostgreSQL using private networking.
- MCP Server should not be publicly exposed.
- PostgreSQL should not be publicly exposed.
- Public Agent endpoints must require authentication.
- Public Grafana endpoints must require authentication.

### Network Architecture

```mermaid
flowchart TD
    U[Authenticated User]

    U -->|HTTPS| A[Agent Public Endpoint]
    U -->|HTTPS| G[Grafana Public Endpoint]

    subgraph RAILWAY["Railway Private Network"]
        A -->|MCP HTTP| M[MCP Server]
        M -->|JDBC| P[(PostgreSQL)]
        G -->|Read-only SQL| P
    end

    A -->|HTTPS| L[External LLM Provider]
```

Private networking reduces exposure but does not replace application-level authentication and authorisation.

### Docker Compose vs Railway

| Responsibility | Local | Railway |
|---|---|---|
| Application Builds | Docker | Docker |
| Service Orchestration | Docker Compose | Railway |
| Service Networking | Docker Network | Railway Private Network |
| Environment Variables | Local Configuration | Railway Variables |
| Persistent Storage | Docker Volumes | Railway Volumes |
| Application Logs | Docker Logs | Railway Logs |
| Deployment Trigger | Manual | Configured Git Deployment |

The four Railway services will be configured independently.

Docker Compose remains the local development and integration testing mechanism.

### Health Checks

Each application should provide a health endpoint.

Proposed health endpoints:

| Service | Endpoint |
|---|---|
| Python Agent | /health |
| Spring Boot MCP Server | /actuator/health/readiness |
| Grafana | /api/health |

These endpoints must be configured and tested.

The MCP Server should not report readiness until:

- PostgreSQL connectivity is established.
- Liquibase migrations are complete.
- Hibernate schema validation succeeds.
- The MCP protocol handler is ready.

The Agent should verify that its storage configuration and required internal components are ready.

Temporary external LLM failures should not necessarily cause the Agent container to restart.

---

## 24. Persistent Storage and Container Lifecycle

Containers should be treated as replaceable application runtime environments.

Durable data must exist outside ephemeral container filesystems.

### Persistent Volume Allocation

| Service | Persistent Volume | Responsibility |
|---|---|---|
| Python Agent | Required | Original PDF documents |
| MCP Server | Not Required | Stateless application |
| PostgreSQL | Required | Financial database |
| Grafana | Recommended | Application state |

### Storage Architecture

```mermaid
flowchart TD
    subgraph APPLICATIONS["Application Containers"]
        A[Python Agent]
        M[MCP Server]
        P[PostgreSQL]
        G[Grafana]
    end

    A --> V1[PDF Persistent Volume]
    P --> V2[Database Persistent Volume]
    G --> V3[Grafana Persistent Volume]

    M --> P
```

### Container Redeployment

```mermaid
flowchart TD
    A[Existing Agent Container]
    A --> V[Persistent PDF Volume]

    B[New Application Deployment]
    B --> C[Replace Agent Container]

    C --> D[New Agent Container]
    D --> V

    V --> E[Existing Archived PDFs]
```

Application redeployments must not remove:

- Original bank statements.
- PostgreSQL records.
- Required Grafana application state.

### Backup Strategy

Original PDFs, Agent classification configuration and PostgreSQL records must be backed up.

The configuration file may share the Agent volume, with restricted operator-only modification permissions.

A safe example can be versioned in Git, but personal rules must not be baked into images.

Database records contain references to stored PDF files.

Restoring only PostgreSQL without restoring the associated files may result in broken document references.

### Backup Responsibilities

| Component | Backup Requirement |
|---|---|
| PostgreSQL | Database backup |
| Agent Storage | PDF volume backup |
| Grafana | Dashboard configuration and state |
| Application Source | Git repositories |

### Recovery Requirements

- Test database restoration.
- Test PDF restoration.
- Verify file references after restoration.
- Recover incomplete processing attempts.
- Reconcile orphaned documents.
- Ensure restored services remain compatible.

### Scaling Considerations

The initial MVP will use a single Agent instance.

A local mounted volume introduces limitations when multiple Agent instances require shared document access.

Before horizontally scaling the Agent, evaluate:

- Shared object storage.
- Distributed processing coordination.
- Duplicate processing prevention.
- Background processing infrastructure.

The MCP Server should remain stateless so that it can be scaled independently when required.

---

## Implementation status (13 December 2026)

Where the implementation differs from the proposals above, this section wins.

- **Agent image:** `python:3.13.17-slim` (supersedes the Python 3.12 proposal), single stage, runtime
  dependencies at exact versions from `constraints.txt`, non-root `findoc`, `/data` volume.
- **Agent health:** `/health/live` (process up; container health check via
  `python -m findoc_agent.healthcheck`) and `/health/ready` (storage writable, MCP Server reachable with the
  pinned catalogue). Supersedes the single `/health` proposal.
- **Local Compose:** each repository keeps its own Compose file (user decision). The Agent's
  `docker-compose.yml` joins the server stack's network (`findoc-mcp-server_default`) and reaches the
  server as `http://server:8080/mcp`. Start the server stack, then the Agent.
- **Verified locally with Podman:** both containers healthy, end-to-end processing through the Agent
  container, archive kept across container replacement, graceful shutdown.
- **Railway (planned, consistent with section 23):** Railway builds each service from its GitHub
  repository's Dockerfile; no external registry. **Wait for CI** is enabled so a push deploys only after
  the repository's GitHub Actions pass (the server has `verify.yml`; the Agent will get a unit-test
  workflow). GHCR was considered and not chosen: deploying private registry images needs Railway's Pro
  plan, and pinned builds already make Railway's build match the local one. Proposed order: process the
  real DBS statement locally first, then deploy.
- **Railway Infrastructure as Code (18 December 2026, user decision; not yet applied):** the services,
  databases, volume and variables are declared in TypeScript (`.railway/railway.ts`, Railway's
  recommended IaC language) instead of the dashboard, one named partial per repository: `server` owns
  `findoc-postgres`, `keycloak-postgres`, `keycloak` and `findoc-mcp-server`; `agent` owns `findoc-agent` and the
  `agent-data` volume. `staging` and `production` are Railway environments of one project. Applied from
  the CLI (`railway config plan` / `apply`); Railway does not read `.railway/` during deploys. Each
  repository's `.railway/README.md` has the steps.
- **Keycloak (18 December 2026):** a fifth service with its own PostgreSQL instance (section 23 listed
  four). Public domain (token endpoint); the MCP Server stays private and fetches signing keys over private
  networking. `KC_HOSTNAME` is the public URL, which tokens carry as their issuer. `KEYCLOAK_ISSUER_URI`
  therefore names the public domain, but it is only compared with the token's `iss` claim; Railway's egress
  warning on it is a false positive. Connections use `KEYCLOAK_JWK_SET_URI` (private).
- **Keycloak memory (19 December 2026):** Keycloak sizes its heap as a share of the memory the container
  can see (initial 50%, max 70%). On Railway that is the plan's whole memory limit, so the JVM tried to
  reserve about 12 GB and crashed at startup. `JAVA_OPTS_KC_HEAP=-Xms256m -Xmx768m` fixes the heap in
  `railway.ts` and Compose.
- **Secrets:** generated per environment by Railway (`${{secret(n)}}`), unsealed so the Agent can reference
  `MCP_AUTH_TOKEN` and the operator can read the client secrets; the LLM key is set once and kept with
  `preserve()`. Nothing secret is in Git.
- **Agent volume permissions:** Railway mounts volumes as root, so the Agent runs with
  `RAILWAY_RUN_UID=0` on Railway (non-root locally). The Agent Dockerfile has no `VOLUME` instruction,
  which Railway's builder rejects. **Wait for CI** is still set in the dashboard.

---

## Related notes

- [[01 - Project Overview]]
- [[02 - System Architecture]]
- [[03 - Business Requirements]]
- [[04 - Transaction Classification]]
- [[05 - PostgreSQL Database Design]]
- [[06 - MCP Tool Contracts]]
- [[07 - Agent Architecture]]
- [[09 - Development Roadmap]]
