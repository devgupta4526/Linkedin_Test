# LinkedIn Microservices Project - Technology Stack & Design Patterns

## 🏗️ Architecture Pattern
- **Microservices Architecture** - Distributed system with independent, loosely coupled services
- **Service-Oriented Architecture (SOA)**
- **Event-Driven Architecture** - Asynchronous communication using message queues
- **API Gateway Pattern** - Single entry point for all client requests
- **Service Discovery Pattern** - Dynamic service registration and discovery

## 🛠️ Core Technologies

### Programming Language & Framework
- **Java 21** - Latest LTS version with modern features
- **Spring Boot 3.3.4** - Application framework
- **Spring Cloud 2023.0.3** - Microservices framework
- **Maven** - Build automation and dependency management

### Microservices Components

#### 1. **API Gateway**
- Spring Cloud Gateway
- JWT-based authentication
- Request routing and filtering
- Load balancing integration

#### 2. **Service Discovery**
- Netflix Eureka Server
- Service registration and discovery
- Health monitoring

#### 3. **User Service**
- User authentication and authorization
- JWT token generation
- Password encryption (BCrypt)
- User management

#### 4. **Posts Service**
- Post creation and management
- Post likes functionality
- User feed generation

#### 5. **Connections Service**
- Social network graph management
- Connection requests and acceptance
- First-degree connections

#### 6. **Notification Service**
- Real-time notifications
- Event-driven notifications
- Notification persistence

#### 7. **Uploader Service**
- File upload management
- Multi-cloud storage support
- Image/file handling

## 🗄️ Databases & Data Storage

### Relational Databases
- **PostgreSQL** - Primary database for:
  - User Service (userDB)
  - Posts Service (postsDB)
  - Notification Service (notificationDB)

### Graph Database
- **Neo4j** - Graph database for:
  - Connections Service (social network relationships)
  - Graph queries for connection recommendations
  - Relationship traversal

## 📡 Communication & Messaging

### Inter-Service Communication
- **Spring Cloud OpenFeign** - Declarative REST client
- **RESTful APIs** - HTTP-based service communication
- **Service Discovery** - Dynamic service location via Eureka

### Message Queue
- **Apache Kafka** - Event streaming platform
- **Spring Kafka** - Kafka integration
- Event-driven communication between services
- Topics:
  - `user-created-topic`
  - `post-created-topic`
  - `post-liked-topic`
  - `send-connection-request-topic`
  - `accept-connection-request-topic`

## 🔐 Security & Authentication

- **JWT (JSON Web Tokens)** - Stateless authentication
- **BCrypt** - Password hashing
- **Spring Security** - Security framework
- **Custom Authentication Filters** - Gateway-level authentication
- **Request Interceptors** - User context propagation

## ☁️ Cloud Services & Storage

- **Google Cloud Storage (GCS)** - Object storage for files
- **Cloudinary** - Cloud-based image and video management
- **Multi-cloud Strategy** - Support for multiple storage providers

## 🐳 Containerization & Orchestration

### Containerization
- **Docker** - Containerization
- **Jib Maven Plugin** - Container image building
- **Docker Compose** - Local development orchestration

### Container Orchestration
- **Kubernetes (GKE)** - Google Kubernetes Engine
- **Kubernetes Manifests** - Deployment configurations
- **Container orchestration** - Auto-scaling and load balancing

## 🔄 CI/CD & DevOps

- **GitHub Actions** - CI/CD pipeline automation
- **Automated Build & Deploy** - Multi-service build matrix
- **Docker Hub** - Container registry
- **Kubernetes Deployment** - Automated deployment to GKE
- **Maven Build Automation** - Multi-module builds

## 📚 Design Patterns Implemented

### 1. **Layered Architecture Pattern**
- Controller Layer (`@RestController`)
- Service Layer (`@Service`)
- Repository Layer (`@Repository`)
- DTO Layer (Data Transfer Objects)

### 2. **Repository Pattern**
- Spring Data JPA repositories
- Neo4j repositories
- Abstraction of data access logic

### 3. **Service Pattern**
- Business logic encapsulation
- Service interfaces and implementations
- Separation of concerns

### 4. **DTO Pattern (Data Transfer Object)**
- Request/Response DTOs
- Entity-to-DTO mapping using ModelMapper
- Data validation and transformation

### 5. **Strategy Pattern**
- File upload strategies (GCS, Cloudinary)
- Pluggable storage implementations
- Interface-based design (`FileUploaderService`)

### 6. **Factory Pattern**
- Bean creation via Spring `@Configuration`
- Dependency injection

### 7. **Singleton Pattern**
- Spring bean scopes
- Thread-safe singleton beans

### 8. **Observer Pattern**
- Event-driven architecture
- Kafka consumers as observers
- Event publishers and subscribers

### 9. **Gateway Pattern**
- API Gateway for routing
- Request/Response transformation
- Cross-cutting concerns (authentication, logging)

### 10. **Circuit Breaker Pattern** (Implicit)
- Service discovery resilience
- Load balancing fallback

### 11. **Filter Pattern**
- Gateway filters for authentication
- Request interceptors
- Cross-cutting concerns

### 12. **Builder Pattern**
- Lombok `@Builder` annotations
- Event object construction

### 13. **Template Method Pattern**
- Abstract gateway filter factory
- Feign client interceptors

### 14. **Context Holder Pattern**
- ThreadLocal for user context
- Request-scoped data management
- `UserContextHolder` implementation

## 🎯 Additional Patterns & Practices

### Exception Handling
- **Global Exception Handler** (`@RestControllerAdvice`)
- Custom exception classes
- Standardized error responses (`ApiError`)
- HTTP status code mapping

### Configuration Management
- **Externalized Configuration** - `application.yml`/`application.properties`
- Environment-specific configurations
- Kubernetes ConfigMaps integration

### Dependency Injection
- **Constructor Injection** - `@RequiredArgsConstructor` (Lombok)
- **Field Injection** - `@Autowired`
- **Interface-based DI** - Loose coupling

### Code Quality & Productivity
- **Lombok** - Boilerplate code reduction
- **ModelMapper** - Object mapping
- **SLF4J Logging** - Structured logging

### API Design
- **RESTful API Design** - Resource-based URLs
- **Versioning** - API versioning (`/api/v1/`)
- **HTTP Methods** - GET, POST, PUT, DELETE

## 📊 Monitoring & Observability

- **Spring Boot Actuator** - Application metrics and health checks
- **Health Endpoints** - Service health monitoring
- **Logging** - Structured logging with SLF4J

## 🔧 Development Tools

- **Maven Wrapper** - Consistent build environment
- **Git** - Version control
- **GitHub** - Source code repository
- **Docker Compose** - Local development environment

## 🌐 Infrastructure Components

- **Kafka UI** - Kafka cluster management interface
- **Eureka Dashboard** - Service discovery monitoring
- **PostgreSQL** - Relational database instances
- **Neo4j Browser** - Graph database interface

## 📈 Scalability & Performance

- **Horizontal Scaling** - Multiple service instances
- **Load Balancing** - Service discovery-based load balancing
- **Database Sharding** - Separate databases per service
- **Caching** - (Potential for Redis integration)
- **Async Processing** - Kafka-based asynchronous operations

## 🔍 Key Features Implemented

1. **User Management** - Registration, authentication, profile management
2. **Social Networking** - Connection requests, friend management
3. **Content Management** - Post creation, likes, comments
4. **Notifications** - Real-time event-driven notifications
5. **File Upload** - Multi-cloud file storage
6. **Graph Queries** - Social network graph traversal
7. **Event Streaming** - Asynchronous event processing

## 🎓 Learning Outcomes

This project demonstrates expertise in:
- Building scalable microservices architecture
- Implementing distributed systems
- Event-driven architecture patterns
- Cloud-native application development
- Container orchestration with Kubernetes
- CI/CD pipeline automation
- Multi-database architecture (SQL + Graph)
- Security best practices (JWT, encryption)
- Service communication patterns
- DevOps practices

---

**Note**: This is a production-ready microservices application demonstrating enterprise-level architecture patterns and best practices.
