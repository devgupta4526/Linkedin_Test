# LinkedIn Microservices Project - Resume Summary

## Project Description
Built a scalable LinkedIn-like social networking platform using microservices architecture, implementing user management, social connections, content sharing, and real-time notifications.

## Technologies & Frameworks

### Backend
- **Java 21**, **Spring Boot 3.3.4**, **Spring Cloud 2023.0.3**
- **Maven** for build automation
- **RESTful APIs** with Spring MVC

### Microservices Architecture
- **7 Microservices**: API Gateway, User Service, Posts Service, Connections Service, Notification Service, Uploader Service, Discovery Server
- **Spring Cloud Gateway** for API routing and load balancing
- **Netflix Eureka** for service discovery and registration
- **Spring Cloud OpenFeign** for inter-service communication

### Databases
- **PostgreSQL** (Relational DB for User, Posts, Notifications)
- **Neo4j** (Graph DB for social network relationships and connections)

### Messaging & Event Streaming
- **Apache Kafka** for asynchronous event-driven communication
- **Spring Kafka** for event producers and consumers
- Event topics: user-created, post-created, post-liked, connection-requests

### Security
- **JWT (JSON Web Tokens)** for stateless authentication
- **BCrypt** for password encryption
- **Custom Authentication Filters** at API Gateway level
- **Request Interceptors** for user context propagation

### Cloud & Storage
- **Google Cloud Storage (GCS)** for file storage
- **Cloudinary** for image/video management
- **Multi-cloud storage strategy** implementation

### DevOps & Infrastructure
- **Docker** for containerization
- **Docker Compose** for local orchestration
- **Kubernetes (GKE)** for container orchestration
- **GitHub Actions** for CI/CD pipeline
- **Jib Maven Plugin** for container image building

### Monitoring & Observability
- **Spring Boot Actuator** for health checks and metrics
- **Structured logging** with SLF4J

## Design Patterns Implemented

1. **Microservices Architecture** - Distributed, loosely coupled services
2. **API Gateway Pattern** - Single entry point for all requests
3. **Service Discovery Pattern** - Dynamic service registration
4. **Event-Driven Architecture** - Asynchronous messaging with Kafka
5. **Repository Pattern** - Data access abstraction (JPA, Neo4j)
6. **Service Layer Pattern** - Business logic encapsulation
7. **DTO Pattern** - Data transfer objects with ModelMapper
8. **Strategy Pattern** - Pluggable file upload strategies (GCS, Cloudinary)
9. **Factory Pattern** - Bean creation via Spring Configuration
10. **Observer Pattern** - Event-driven communication
11. **Gateway Filter Pattern** - Request/response transformation
12. **Context Holder Pattern** - ThreadLocal for user context
13. **Global Exception Handler** - Centralized error handling
14. **Builder Pattern** - Event object construction (Lombok)

## Key Features

- **User Authentication & Authorization** - JWT-based secure authentication
- **Social Network Graph** - Connection management using Neo4j graph database
- **Content Management** - Post creation, likes, and user feeds
- **Real-time Notifications** - Event-driven notification system
- **File Upload Service** - Multi-cloud file storage support
- **Graph Queries** - Efficient social network traversal queries
- **Horizontal Scalability** - Load-balanced microservices

## Technical Highlights

- Implemented **7 microservices** communicating via REST APIs and Kafka events
- Designed **hybrid database architecture** (PostgreSQL + Neo4j) for optimal data storage
- Built **event-driven notification system** using Kafka message queues
- Implemented **JWT authentication** with gateway-level security filters
- Created **CI/CD pipeline** with GitHub Actions for automated deployment to GKE
- Designed **scalable architecture** supporting horizontal scaling and load balancing
- Implemented **multi-cloud storage strategy** for file uploads
- Used **graph database** for efficient social network relationship queries

## Resume Bullet Points (Copy-Paste Ready)

• Architected and developed a LinkedIn-like social networking platform using **microservices architecture** with 7 independent services (User, Posts, Connections, Notifications, Uploader, API Gateway, Discovery Server)

• Implemented **event-driven architecture** using **Apache Kafka** for asynchronous communication between services, enabling real-time notifications and decoupled service interactions

• Designed **hybrid database architecture** using **PostgreSQL** for transactional data and **Neo4j** graph database for social network relationships, optimizing query performance for connection recommendations

• Built **secure authentication system** using **JWT tokens** with API Gateway-level filters, BCrypt password encryption, and request interceptors for user context propagation

• Developed **RESTful microservices** using **Spring Boot 3.3.4** and **Spring Cloud**, implementing service discovery with **Netflix Eureka** and inter-service communication with **Spring Cloud OpenFeign**

• Implemented **multi-cloud file storage strategy** supporting both **Google Cloud Storage** and **Cloudinary**, using Strategy pattern for pluggable storage implementations

• Created **CI/CD pipeline** using **GitHub Actions** for automated build, Docker image creation with **Jib**, and deployment to **Google Kubernetes Engine (GKE)**

• Designed and implemented **15+ design patterns** including Repository, Service Layer, DTO, Strategy, Observer, Gateway Filter, and Context Holder patterns

• Built **scalable, containerized application** using **Docker** and **Kubernetes**, supporting horizontal scaling, load balancing, and service health monitoring with Spring Boot Actuator

• Implemented **comprehensive exception handling** with global exception handlers, custom exceptions, and standardized error responses across all microservices
