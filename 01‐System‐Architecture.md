# 01 - System Architecture

> **Document Version**: 1.0  
> **Last Updated**: January 7, 2026  
> **Maintainer**: Stack Underflow Team  

## Executive Summary

Vellora is an expense tracking and mileage reimbursement platform built on modern cloud-native principles. This document outlines the system's architectural decisions, design patterns, and technical implementation strategy that enables scalable, maintainable, and secure operations.

---

## Architectural Overview

### Design Philosophy

Our architecture follows a **hybrid approach** combining multiple architectural patterns based on domain complexity:

- **Hexagonal Architecture (Ports & Adapters)**: For complex domains requiring high testability and external service integration (e.g., Reports module)
- **Layered Architecture**: For simpler domains with straightforward CRUD operations (e.g., Users, Vehicles, Auth)
- **Separation of Concerns**: Clear boundaries between business logic, infrastructure, and presentation layers
- **Dependency Inversion**: High-level modules don't depend on low-level modules through port abstractions where needed
- **Testability**: Each component can be independently tested, with ports enabling easy mocking

### System Context Diagram

```mermaid
graph TB
    subgraph "External Systems"
        OAuth[OAuth Providers<br/>Google, Microsoft]
        AWS[AWS Services<br/>S3, SQS]
    end
    
    subgraph "Vellora Platform"
        Mobile[Mobile Application<br/>React Native + Expo]
        API[Backend API<br/>FastAPI + Python]
        Worker[Background Worker<br/>Async Task Processor]
        DB[(PostgreSQL<br/>Primary Database)]
    end
    
    Mobile --> API
    API --> DB
    API --> AWS
    Worker --> AWS
    Worker --> DB
    API --> OAuth
```

---

## Technology Stack & Rationale

### Frontend Stack
| Technology | Version | Justification |
|------------|---------|---------------|
| **React Native** | Latest | Cross-platform mobile development with native performance |
| **Expo** | SDK 54+ | Streamlined development workflow and OTA updates |
| **TypeScript** | 5.x | Type safety and enhanced developer experience |
| **NativeWind** | Latest | Utility-first CSS framework optimized for React Native |
| **Expo Router** | v3+ | File-based routing system with deep linking support |

### Backend Stack
| Technology | Version | Justification |
|------------|---------|---------------|
| **FastAPI** | 0.104+ | High-performance async API framework with OpenAPI integration |
| **Python** | 3.11+ | Ecosystem maturity, async support, and development velocity |
| **SQLAlchemy** | 2.x | Mature ORM with async support and migration capabilities |
| **Alembic** | Latest | Database schema versioning and migration management |
| **Pydantic** | 2.x | Data validation and serialization with type hints |

### Infrastructure Stack
| Technology | Version | Justification |
|------------|---------|---------------|
| **PostgreSQL** | 17.4 | ACID compliance, JSON support, and proven scalability |
| **Docker** | Latest | Containerization for consistent environments |
| **LocalStack** | Pro | Local AWS service emulation for development |
| **AWS Services** | - | Managed cloud services for production scalability |

---

## System Architecture

### 1. Hybrid Architecture Pattern

#### Hexagonal Architecture (Reports Domain)
```
    ┌──────────────────────────────┐
    │     ReportsService        │
    │ (business logic core)    │
    └────────────┬─────────────────┘
                 │
                 │ (depends on)
                 ▼
    ┌──────────────────────────────┐
    │ StoragePort, QueuePort   │
    │   (abstract interfaces)   │
    └────────────┬─────────────────┘
                 │
                 │ (implemented by)
                 ▼
    ┌──────────────────────────────┐
    │ S3Adapter, SQSAdapter    │
    │  (concrete adapters)     │
    └──────────────────────────────┘
```

#### Layered Architecture (Other Domains)
```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                       │
│                    (API Endpoints)                          │
├─────────────────────────────────────────────────────────────┤
│                   Application Layer                         │
│               (Services + DTOs)                             │
├─────────────────────────────────────────────────────────────┤
│                  Infrastructure Layer                       │
│           (Repositories + Database Access)                  │
└─────────────────────────────────────────────────────────────┘
```

### 2. Backend Module Structure

#### Hexagonal Architecture Modules (Complex Domains)
**Example**: `modules/reports/`
```
modules/reports/
├── __init__.py
├── models.py          # Domain Models
├── ports.py           # Port Interfaces (NotificationPort, StoragePort, QueuePort)
├── service.py         # Domain Service (depends on ports)
├── repository.py      # Data Access
├── data_builder.py    # Data aggregation logic
├── renderer_fpdf.py   # PDF rendering logic
├── router.py          # API Endpoints
├── schemas.py         # DTOs and validation
└── exceptions.py      # Domain exceptions
```

#### Layered Architecture (Simple Domains)
**Example**: `modules/users/`, `modules/vehicles/`, `modules/auth/`
```
modules/{domain}/
├── __init__.py
├── models.py          # SQLAlchemy ORM models
├── schemas.py         # Pydantic DTOs
├── repository.py      # Data access layer
├── service.py         # Business logic
└── router.py          # API endpoints
```

#### Infrastructure Adapters (External Services)
```
infra/adapters/
├── s3_report_storage_adapter.py    # Implements StoragePort
├── sqs_report_queue_adapter.py     # Implements QueuePort
└── email_notification_adapter.py   # Implements NotificationPort
```

### 3. Ports and Adapters Implementation

**Hexagonal Architecture in Reports Module**

**Ports** (Interfaces defining what the application needs):
```python
# app/modules/reports/ports.py
class StoragePort(ABC):
    @abstractmethod
    def save(self, report_id: UUID, file_bytes: bytes) -> str: ...
    
    @abstractmethod
    def get_signed_url(self, key: str, expires_in: int = 300) -> str: ...

class NotificationPort(ABC):
    @abstractmethod
    async def notify_report_completed(self, user: User, report: Report, download_url: str) -> bool: ...

class QueuePort(ABC):
    @abstractmethod
    def send(self, report_id: str) -> None: ...
```

**Adapters** (Infrastructure implementations):
```python
# app/infra/adapters/s3_report_storage_adapter.py
class S3ReportStorageAdapter(StoragePort):
    def __init__(self):
        self.s3 = get_s3_client()
        self.bucket = settings.REPORTS_BUCKET
    
    def save(self, report_id: UUID, file_bytes: bytes) -> str:
        # S3-specific implementation
        file_name = f"report_{report_id}.pdf"
        self.s3.put_object(Bucket=self.bucket, Key=file_name, Body=file_bytes)
        return file_name
```

**Service with Port Dependencies**:
```python
# app/modules/reports/service.py
class ReportsService:
    def __init__(self, storage: StoragePort, queue: QueuePort, notification_service: NotificationPort):
        self.storage = storage  # Depends on interface, not implementation
        self.queue = queue
        self.notification_service = notification_service
```

---

## Frontend Architecture

### Component Architecture

```
app/
├── _layout.tsx           # Root layout and navigation setup
├── (tabs)/              # Tab-based navigation screens
│   ├── index.tsx        # Dashboard/Home screen
│   ├── tracking.tsx     # Trip tracking interface
│   └── reports.tsx      # Report management
├── components/          # Reusable UI components
│   ├── ui/             # Base UI primitives
│   ├── forms/          # Form-specific components
│   └── maps/           # Mapbox integration components
├── services/           # API communication layer
├── contexts/           # React Context for state management
├── hooks/              # Custom React hooks
└── utils/              # Utility functions and helpers
```

### State Management Strategy

- **Local State**: React `useState` and `useReducer` for component-specific state
- **Global State**: React Context API for cross-component shared state
- **Server State**: Custom hooks with caching for API data synchronization
- **Persistent State**: Expo SecureStore for sensitive data (tokens, user preferences)

### Navigation Architecture

**File-based Routing** with Expo Router:
- **Stack Navigation**: For hierarchical screen flows
- **Tab Navigation**: For main application sections  
- **Modal Navigation**: For overlays and forms
- **Deep Linking**: Universal links for external app integration

---

## Backend Architecture

### API Design Principles

1. **RESTful Design**: Following REST conventions with proper HTTP methods
2. **OpenAPI Specification**: Auto-generated documentation with Swagger UI
3. **Versioning Strategy**: URL-based versioning (`/api/v1/`) for backward compatibility
4. **Error Handling**: Consistent error response format across all endpoints
5. **Rate Limiting**: Request throttling to prevent abuse
6. **CORS Configuration**: Secure cross-origin resource sharing

### Business Domain Models

#### Core Entities & Relationships

```mermaid
erDiagram
    User ||--o{ Vehicle : owns
    User ||--o{ Trip : creates
    User ||--o{ Expense : logs
    User ||--o{ Report : generates
    User ||--o{ CommonPlace : defines
    
    Vehicle ||--o{ Trip : used_in
    Trip ||--o{ Expense : contains
    
    Report ||--o{ Trip : includes
    Report ||--o{ Expense : includes
    
    User ||--o{ OAuthAccount : linked_to
    User ||--o{ RefreshToken : has
    
    RateCategory ||--o{ RateCustomization : customized_by
    User ||--o{ RateCustomization : owns
```

#### Domain Services

| Service | Responsibility | Key Operations |
|---------|---------------|----------------|
| **AuthService** | Authentication & authorization | Login, token management, OAuth flow |
| **UserService** | User profile management | Registration, profile updates, preferences |
| **VehicleService** | Vehicle lifecycle management | CRUD operations, validation |
| **TripsService** | Trip tracking & calculation | GPS processing, mileage calculation, categorization |
| **ExpensesService** | Expense management | Entry validation, categorization, receipt handling |
| **ReportsService** | Report generation orchestration | Data aggregation, PDF generation, delivery |

### Data Access Layer

**Repository Pattern Implementation**:

```python
# Example from actual code: UserRepository
class UserRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def get_by_email(self, email: str) -> Optional[User]:
        stmt = select(User).where(User.email == email)
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()

    async def create(self, user_create: UserCreate, password_hash: str) -> User:
        # Actual implementation without generics
        pass
```

**Benefits**:
- **Testability**: Easy mocking for unit tests
- **Flexibility**: Database implementation can be swapped
- **Consistency**: Standardized data access patterns
- **Performance**: Query optimization at the repository level

---

## Background Processing Architecture

### Asynchronous Task Processing

**Location**: `app/worker.py`

#### Worker Responsibilities

1. **Report Generation**: 
   - PDF creation from trip and expense data using FPDF
   - Template-based rendering with user data
   - Single format export (PDF only)

2. **File Management**:
   - S3 upload operations for generated reports
   - Basic file storage and retrieval

#### Queue Architecture

```python
class ReportWorker:
    """Processes report generation requests from SQS"""
    
    def __init__(self):
        self.sqs = get_sqs_client()
        self.visibility_timeout = 60  # Message lock duration
        self.max_receive_count = 3    # Retry limit
    
    async def process_messages(self):
        """Main worker loop with error handling"""
        while True:
            messages = await self.receive_messages()
            for message in messages:
                await self.process_report_request(message)
```

#### Error Handling & Resilience

- **Basic Retry Logic**: Simple retry mechanism with max attempt limits (max_receive_count = 3)
- **Message Visibility Timeout**: 60 second lock duration for message processing

---

## Security Architecture

### Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant Mobile as Mobile App
    participant API as Backend API
    participant OAuth as OAuth Provider
    participant DB as Database
    
    Mobile->>OAuth: Initiate OAuth flow
    OAuth->>Mobile: Authorization code
    Mobile->>API: Exchange code for tokens
    API->>OAuth: Validate authorization code
    OAuth->>API: User info + validation
    API->>DB: Store/update user data
    API->>Mobile: JWT access + refresh tokens
    
    Note over Mobile,API: Subsequent requests use JWT
    Mobile->>API: API request with Bearer token
    API->>API: Validate JWT signature & claims
    API->>Mobile: Authorized response
```

### Security Implementation Details

#### JWT Token Strategy
- **Access Tokens**: Short-lived (15 minutes) for API authentication
- **Refresh Tokens**: Long-lived (30 days) stored securely with rotation
- **Token Claims**: User ID, token type, expiration, issued at timestamp
- **Signing Algorithm**: HMAC SHA-256 (HS256) with shared secret

#### Data Protection
```python
class SecurityConfig:
    # Encryption for sensitive data at rest
    FERNET_KEY: str = Field(..., description="Symmetric encryption key")
    
    # JWT configuration
    JWT_ALGORITHM = "HS256"  # HMAC SHA-256, not RS256
    ACCESS_TOKEN_EXPIRE_MINUTES = 15
    REFRESH_TOKEN_EXPIRE_DAYS = 30
    
    # OAuth security
    OAUTH_STATE_TTL_SECONDS = 600  # CSRF protection
    PKCE_CODE_CHALLENGE_METHOD = "S256"  # Mobile security
```

#### API Security Measures
- **Input Validation**: Pydantic models for request validation
- **SQL Injection Prevention**: SQLAlchemy ORM with parameterized queries
- **Basic Rate Limiting**: Simple rate limiting for report generation (implemented in reports service)

---

## Data Architecture

### Database Design Philosophy

#### Schema Design
- **Normalized Structure**: Standard relational design with foreign key relationships
- **SQLAlchemy Models**: ORM-based entity definitions with mapped columns
- **UUID Primary Keys**: Using UUID4 for distributed system compatibility
- **Encrypted Fields**: Sensitive location data encrypted at rest (using Fernet encryption)

#### Basic Indexing

```python
# Actual model structure from trips/models.py
class Trip(Base):
    __tablename__ = "trips"
    id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, index=True)
    user_id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), sa.ForeignKey("users.id"), index=True)
    vehicle_id: Mapped[uuid.UUID | None] = mapped_column(UUID(as_uuid=True), sa.ForeignKey("vehicles.id"), index=True)
    # Basic indexes on foreign keys and primary keys
```

#### Data Model Structure

```python
# Actual Trip model structure
class Trip(Base):
    __tablename__ = "trips"
    id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, index=True, default=uuid.uuid4)
    user_id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), sa.ForeignKey("users.id", ondelete="CASCADE"))
    status: Mapped[TripStatus] = mapped_column(sa.Enum(TripStatus), default=TripStatus.active)
    start_address_encrypted: Mapped[str] = mapped_column(sa.String(512))
    miles: Mapped[float | None] = mapped_column(DOUBLE_PRECISION, nullable=True)
    # Uses SQLAlchemy mapped_column, not Pydantic Field
```

### Migration Strategy

**Alembic Integration**:
- **Schema Migrations**: Database schema versioning and evolution
- **Auto-generation**: Alembic auto-generates migrations from model changes
- **Version Control**: Migration files tracked in version control

---

## Deployment Architecture

### Containerization Strategy

#### Single-Stage Docker Build

```dockerfile
# Actual Dockerfile implementation
FROM python:3.13-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \\
    libpq-dev \\
    gcc \\
    postgresql-client \\
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . /app/

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

#### Service Orchestration

```yaml
# Actual docker-compose.yml configuration
services:
  localstack:
    image: localstack/localstack-pro
    container_name: localstack
    ports:
      - "4566:4566"
    environment:
      - SERVICES=s3,sqs,ses
      - AWS_DEFAULT_REGION=us-east-1
    
  postgres:
    image: postgres:17.4
    container_name: vellora_postgres_service
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: Vellora
    ports:
      - "5432:5432"
      
  backend:
    build: ./backend
    container_name: vellora_backend_service
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - localstack
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - FERNET_KEY=${FERNET_KEY}
      # OAuth and other environment variables
    
  worker:
    build: ./backend
    container_name: vellora_worker_service
    depends_on:
      - postgres
      - localstack
```

### Environment Configuration

#### Development Environment
- **Docker Compose**: Local development with containerized services
- **LocalStack**: AWS service emulation (S3, SQS)
- **Environment Variables**: Configuration via .env files
- **Database**: PostgreSQL in Docker container

---

## Performance

### Performance Considerations

#### Current Implementation
- **Async/Await**: FastAPI with async SQLAlchemy for non-blocking I/O
- **Connection Management**: SQLAlchemy async session management
- **Background Processing**: Separate worker for report generation

---

## Testing Architecture

### Testing Strategy

```
        ┌─────────────────┐
        │ Integration     │  ←── API + Database testing
        │ Tests (pytest)  │
    ┌───┴─────────────────┴───┐
    │      Unit Tests         │  ←── Business logic validation
    │  (pytest + asyncio)     │
    └─────────────────────────┘
```

#### Test Implementation
- **pytest**: Primary testing framework with async support
- **Test Database**: Separate test database for integration tests
- **Mocking**: Mock external services for unit tests
- **Coverage**: Code coverage tracking with pytest-cov



---

## Development Workflow

### Local Development
- **Docker Compose**: Multi-service local development environment
- **Environment Variables**: Configuration via .env files
- **Database Migrations**: Alembic for schema management
- **Testing**: pytest with async support for backend testing

---

## Code Standards

### Development Tools
- **Python**: Type hints and async/await patterns
- **FastAPI**: OpenAPI specification auto-generation
- **SQLAlchemy**: ORM with type mapping
- **Pydantic**: Request/response validation
- **pytest**: Testing framework with fixtures

### Documentation
- **OpenAPI**: Automatic API documentation via FastAPI
- **Code Comments**: Business logic explanation where needed
- **README Files**: Setup and development instructions

---

## References & Standards

### Design Patterns Implemented
- **Repository Pattern**: Data access abstraction
- **Ports and Adapters**: External service integration (Reports module only)
- **Dependency Injection**: Constructor-based dependency injection in services
- **Strategy Pattern**: Different OAuth providers (Google, Microsoft)

### Architectural Principles Applied
- **SOLID Principles**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
- **DRY (Don't Repeat Yourself)**: Code reusability and maintainability
- **YAGNI (You Ain't Gonna Need It)**: Avoid over-engineering
- **Domain-Driven Design**: Business logic organization and modeling

---

*This document serves as the foundation for understanding Vellora's technical architecture. It should be reviewed quarterly and updated to reflect architectural evolution and lessons learned from production operations.*