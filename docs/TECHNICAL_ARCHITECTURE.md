
# AION
## Technical Architecture Document

**Version:** 1.0  
**Architecture Style:** Modular Monolith  
**Deployment Strategy:** Hybrid  
**Primary Backend:** Python / FastAPI

---

# 1. Architecture Overview

AION will use a modular architecture with clearly separated business domains.

The initial backend will be implemented as a modular monolith rather than multiple independent microservices.

This approach reduces operational complexity while preserving the ability to extract modules into independent services in the future.

Primary architectural layers:

1. Client Applications
2. API Layer
3. Application Services
4. AI Core
5. Security Control Layer
6. Data Layer
7. Infrastructure Layer

# 2. Technology Stack

## Frontend

Web:
- Next.js
- TypeScript
- React

Desktop:
- Tauri
- React
- TypeScript

Mobile:
- Flutter
- Dart

## Backend

- Python
- FastAPI
- Pydantic
- SQLAlchemy
- Alembic

## Database

- PostgreSQL
- pgvector
- Redis

## AI Infrastructure

- Ollama for local inference
- External provider APIs for cloud inference
- vLLM for future self-hosted GPU inference

## Infrastructure

- Docker
- Docker Compose for local development
- S3-compatible object storage
- Structured application logging
- OpenTelemetry-compatible observability

# 3. Backend Architecture

Proposed structure:

    backend/
    ├── app/
    │   ├── main.py
    │   ├── api/
    │   │   ├── routes/
    │   │   └── dependencies/
    │   ├── core/
    │   │   ├── config.py
    │   │   ├── database.py
    │   │   ├── logging.py
    │   │   └── exceptions.py
    │   ├── auth/
    │   ├── users/
    │   ├── organizations/
    │   ├── workspaces/
    │   ├── ai_builder/
    │   ├── ai_engine/
    │   ├── model_router/
    │   ├── model_providers/
    │   ├── memory/
    │   ├── knowledge/
    │   ├── conversations/
    │   ├── tools/
    │   ├── security/
    │   ├── audit/
    │   └── enterprise/
    ├── tests/
    ├── migrations/
    └── requirements.txt

Each module must have clear responsibilities and must not directly modify another module's internal data.

Communication between modules should use defined service interfaces.

# 4. Module Responsibilities

## 4.1 API Layer

Responsibilities:
- HTTP endpoints
- Request validation
- Authentication dependencies
- Response serialization
- API versioning
- Rate limiting integration

Business logic must not be implemented directly inside route handlers.

## 4.2 Authentication Module

Responsibilities:
- User identity
- Login sessions
- Token validation
- MFA integration
- Account lifecycle

Authentication must be based on established security standards.

Passwords must never be stored in plaintext.

## 4.3 AI Builder

Responsibilities:
- AI profile creation
- AI profile configuration
- Profile validation
- Profile versioning
- Profile activation

AI configuration and security policy must remain separate.

## 4.4 AI Engine

Responsibilities:
- Prompt construction
- Context management
- Model invocation
- Response streaming
- Response processing

The AI Engine must never bypass the Security Control Layer.

## 4.5 Model Provider Interface

All models must be accessed through a common abstraction.

Conceptual interface:

    class ModelProvider:
        async def generate(self, request):
            raise NotImplementedError

        async def stream(self, request):
            raise NotImplementedError

        async def health_check(self):
            raise NotImplementedError

Provider implementations:

- OllamaProvider
- CloudProvider
- FutureVLLMProvider

The interface must normalize:
- Model requests
- Streaming responses
- Errors
- Token usage
- Capability metadata

Provider-specific features must be exposed through optional capabilities rather than assumed to be universally supported.

## 4.6 Model Router

Responsibilities:

- Model selection
- Local/cloud routing
- Capability matching
- Privacy policy enforcement
- Cost-aware routing
- Availability checks
- Controlled fallback

Routing priority:

1. Security policy
2. Data classification
3. Model capability
4. User configuration
5. Latency and cost

A privacy restriction must never be overridden by cost or performance optimization.

## 4.7 Memory Engine

Responsibilities:

- Short-term context
- Long-term memory
- Memory retrieval
- Memory modification
- Memory expiration
- Memory deletion

Memory records must be scoped to the correct user and workspace.

## 4.8 Knowledge Engine

Processing pipeline:

    Upload
      |
    Validation
      |
    Malware Scan
      |
    Text Extraction
      |
    Chunking
      |
    Embedding
      |
    Vector Storage
      |
    Retrieval
      |
    Context Assembly

Initial formats:
- PDF
- TXT
- MD
- DOCX

Document content must be treated as untrusted data.

## 4.9 Tool Engine

Responsibilities:
- Tool registry
- Tool authorization
- Input validation
- Execution limits
- Result validation
- Audit events

Tools must be explicitly registered and approved.

No arbitrary tool execution is allowed.

# 5. Database Architecture

Primary database: PostgreSQL.

Vector search: pgvector.

Cache: Redis.

Core entities:

- users
- organizations
- memberships
- workspaces
- ai_profiles
- ai_profile_versions
- model_providers
- model_configs
- conversations
- messages
- memories
- knowledge_sources
- knowledge_chunks
- tools
- tool_permissions
- security_policies
- audit_logs

All organization-owned records must include a tenant association.

Personal records must have an explicit owner and workspace association.

Database access must enforce authorization and tenant boundaries.

# 6. API Design

Initial API version: /api/v1

Authentication:

    POST /api/v1/auth/register
    POST /api/v1/auth/login
    POST /api/v1/auth/logout

Users:

    GET /api/v1/users/me
    PATCH /api/v1/users/me
    DELETE /api/v1/users/me

Workspaces:

    GET /api/v1/workspaces
    POST /api/v1/workspaces
    GET /api/v1/workspaces/{workspace_id}

AI Profiles:

    GET /api/v1/ai-profiles
    POST /api/v1/ai-profiles
    GET /api/v1/ai-profiles/{profile_id}
    PATCH /api/v1/ai-profiles/{profile_id}
    DELETE /api/v1/ai-profiles/{profile_id}

Models:

    GET /api/v1/models
    GET /api/v1/models/health

Conversations:

    POST /api/v1/conversations
    GET /api/v1/conversations
    POST /api/v1/conversations/{id}/messages

Knowledge:

    POST /api/v1/knowledge/sources
    GET /api/v1/knowledge/sources
    DELETE /api/v1/knowledge/sources/{id}

These endpoints are an initial contract proposal. Detailed request and response schemas must be defined before implementation.

# 7. AI Request Lifecycle

A typical AI request must follow this sequence:

1. Client sends an authenticated request.
2. API validates the request.
3. User and workspace permissions are checked.
4. AI profile configuration is loaded.
5. Security policy is evaluated.
6. Relevant memory and knowledge are retrieved.
7. Model Router selects an eligible provider.
8. AI Engine constructs the model request.
9. Model generates a response.
10. Response validation is performed.
11. Response is streamed to the client.
12. Conversation data is stored according to retention policy.
13. Audit events are recorded.

Tool calls must follow a separate authorization and execution process.

# 8. Hybrid Architecture

Local inference:

- Runs through a local model runtime.
- Uses locally available models.
- Supports offline operation.
- Keeps eligible data on the device.

Cloud inference:

- Uses configured provider APIs.
- Requires valid provider credentials.
- Applies privacy and organization policies.
- Tracks usage and cost.

The application must clearly indicate whether a request is processed locally or remotely.

Cloud fallback must be disabled for local-only privacy policies.

Local device credentials must be stored using platform-secure storage.

# 9. Client Architecture

## Web

Next.js application.

Main areas:
- Authentication
- Dashboard
- AI Builder
- Chat
- Knowledge Management
- Settings

## Desktop

Tauri application.

Responsibilities:
- Desktop UI
- Local model connection
- Secure local storage
- Local file access with permission
- Offline capabilities

## Mobile

Flutter application.

Responsibilities:
- Mobile chat
- AI profile management
- Secure account access
- File upload
- Cloud synchronization
- Supported local inference where device capabilities permit

The desktop and mobile clients must not independently implement security-critical business logic.

# 10. Synchronization

Synchronization must distinguish:

- Cloud-synchronized data
- Local-only data
- Pending changes
- Deleted records

Conflict resolution must be deterministic.

Sensitive local-only data must never be silently uploaded.

# 11. Infrastructure

Development:
- Docker Compose
- PostgreSQL
- Redis
- Backend
- Web frontend
- Local AI runtime

Production:
- Managed PostgreSQL or hardened self-hosted PostgreSQL
- Secure object storage
- Application hosting
- Background workers
- Monitoring
- Backup infrastructure

Production deployment must use environment-specific configuration.

Secrets must not be committed to source control.

# 12. Testing Strategy

Unit tests:
- Business logic
- Model routing
- Configuration validation
- Permission evaluation

Integration tests:
- Database
- Authentication
- Model providers
- Knowledge processing
- API endpoints

Security tests:
- Authorization bypass
- Tenant isolation
- Input validation
- Prompt injection
- Tool execution restrictions
- Secret leakage

End-to-end tests:
- User registration
- AI creation
- Chat
- Model switching
- Document upload
- Memory operations

# 13. Architectural Rules

1. No business logic inside frontend components.
2. No direct database access from clients.
3. No direct model provider calls from route handlers.
4. All model access must pass through the Model Provider abstraction.
5. All AI actions must respect security policies.
6. All tenant-owned data must be isolated.
7. Secrets must never be hardcoded.
8. All database changes must use migrations.
9. Critical modules must have automated tests.
10. Breaking architectural changes require documentation updates.

# 14. Future Architecture Evolution

The following modules may become independent services when justified:

- Model Gateway
- Inference Service
- Knowledge Processing Service
- Background Job Service
- Security Monitoring Service
- Enterprise Management Service

Microservices must not be introduced solely for architectural complexity.

The priority is a reliable, testable, maintainable product.
