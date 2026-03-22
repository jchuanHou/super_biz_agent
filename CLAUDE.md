# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SuperBizAgent is a Spring Boot 3.2 + Java 17 enterprise AI agent system with two core modules:
1. **RAG Q&A** - Retrieval-augmented generation using Milvus vector DB + Alibaba DashScope LLM
2. **AIOps** - Automated ops diagnosis using a multi-agent Planner-Executor-Replanner architecture (via Spring AI Alibaba agent framework)

## Build & Run Commands

```bash
# Full init (starts Milvus via Docker, builds & runs app, uploads ops docs to vector DB)
make init

# Individual steps
make up          # Start Milvus (Docker Compose via vector-database.yml)
make start       # Build and run Spring Boot app in background (nohup mvn spring-boot:run)
make stop        # Stop the Spring Boot app
make restart     # Stop + start + wait for ready
make upload      # Upload aiops-docs/*.md to Milvus via /api/upload
make down        # Stop Docker containers

# Manual build
mvn clean install
mvn spring-boot:run
```

There are no tests in this project (`src/test/` is empty).

## Architecture

### Entry Point & API Layer
- `org.example.Main` — Spring Boot main class
- `ChatController` (`/api`) — Main REST controller:
  - `POST /api/chat` — Sync chat (ReactAgent with tool calling)
  - `POST /api/chat_stream` — SSE streaming chat (ReactAgent streaming)
  - `POST /api/ai_ops` — SSE streaming AIOps analysis (multi-agent)
  - `POST /api/chat/clear` — Clear session history
  - `GET /api/chat/session/{sessionId}` — Get session info (message pair count, create time)
- `FileUploadController` — Separate controller for document upload:
  - `POST /api/upload` — Upload & vectorize documents (txt, md only)
- `MilvusCheckController` — `GET /milvus/health` — Milvus health check
- Session history is stored in-memory (`ConcurrentHashMap`) with a sliding window of 6 message pairs
- Static web UI served from `src/main/resources/static/` (index.html + app.js + styles.css) at `http://localhost:9900`

### Service Layer
- `ChatService` — Creates DashScope API/model instances, builds ReactAgent for single-turn and multi-turn chat. Manages tool registration (method tools + MCP tools)
- `AiOpsService` — Builds the multi-agent pipeline: SupervisorAgent orchestrates a PlannerAgent and ExecutorAgent. Uses `spring-ai-alibaba-agent-framework` (Graph/ReactAgent/SupervisorAgent)
- `RagService` — Vector search + DashScope Generation API for RAG Q&A with streaming support
- `VectorEmbeddingService` / `VectorSearchService` / `VectorIndexService` — Milvus vector DB operations (embedding via DashScope `text-embedding-v4`, search, index management)
- `DocumentChunkService` — Splits uploaded documents into chunks (configurable max-size/overlap)

### Agent Tools (`org.example.agent.tool`)
- `DateTimeTools` — Get current datetime
- `InternalDocsTools` — Query internal docs from Milvus vector DB
- `QueryMetricsTools` — Query Prometheus alerts (supports mock mode via `prometheus.mock-enabled`)
- `QueryLogsTools` — Query logs (only registered when `cls.mock-enabled=true`; in real mode, log queries go through Tencent Cloud MCP)

### Mock Mode
The system has mock toggles in `application.yml`:
- `prometheus.mock-enabled` — When true, returns simulated Prometheus alerts
- `cls.mock-enabled` — When true, registers `QueryLogsTools` bean with mock log data; when false, log queries are handled by the Tencent Cloud CLS MCP server
- When switching mock modes, also comment/uncomment the `spring.ai.mcp` section in `application.yml` (MCP client fails if the remote server is unreachable)

### External Dependencies
- **Milvus** (port 19530) — Vector database, started via `docker-compose -f vector-database.yml`
- **Attu** (port 8000) — Milvus Web UI
- **MinIO** (port 9001) — Object storage for Milvus (credentials: admin/minioadmin)
- **DashScope API** — Alibaba Cloud LLM service (requires `DASHSCOPE_API_KEY` env var)
- **Tencent Cloud MCP** — CLS log service (SSE connection configured in `spring.ai.mcp` section of application.yml)

### Key Config (`application.yml`)
- Server runs on port **9900**
- `spring.ai.dashscope.api-key` — DashScope API key (env var `DASHSCOPE_API_KEY`)
- `rag.top-k` / `rag.model` — RAG retrieval count and LLM model (default: `qwen3-max`)
- `document.chunk.max-size` / `overlap` — Document chunking params for vectorization (800/100)
- `spring.ai.mcp.client.sse.connections` — MCP server connections (Tencent CLS)
- `file.upload.path` / `file.upload.allowed-extensions` — Upload directory and allowed file types (txt, md)

### Key Dependency Versions
- Spring AI: 1.1.0
- Spring AI Alibaba: 1.1.0.0-RC2
- Milvus SDK: 2.6.10
- DashScope SDK: 2.17.0

### Key Conventions
- Uses Lombok (`@Getter`, `@Setter`) for DTOs
- JSON fields use PascalCase (`Id`, `Question`) with `@JsonAlias` for case-insensitive deserialization
- SSE messages follow a typed format: `{type: "content"|"error"|"done", data: "..."}`
- All API responses wrapped in `ApiResponse<T>` with `{code, message, data}` — note: `ApiResponse` is duplicated in both `ChatController` and `FileUploadController`
- `QueryLogsTools` is injected with `@Autowired(required = false)` since it's only a Spring bean when `cls.mock-enabled=true`
