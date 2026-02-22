# LinkedIn Microservices - API Testing Guide

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)
2. [Running the Application](#running-the-application)
3. [Service Ports & Endpoints](#service-ports--endpoints)
4. [API Endpoints Documentation](#api-endpoints-documentation)
5. [Testing with cURL](#testing-with-curl)
6. [Testing with Postman](#testing-with-postman)
7. [Testing with HTTPie](#testing-with-httpie)
8. [Verification Checklist](#verification-checklist)

---

## Prerequisites

### Required Software
- **Docker** and **Docker Compose** installed
- **Java 21** (if running services locally)
- **Maven 3.8+** (if building from source)
- **Postman** or **cURL** or **HTTPie** for API testing

### Environment Setup
1. Ensure Docker is running
2. Navigate to the project directory:
   ```bash
   cd linkedIn-app
   ```

---

## Running the Application

### Option 1: Using Docker Compose (Recommended)

1. **Start all services:**
   ```bash
   docker-compose up -d
   ```

2. **Check service status:**
   ```bash
   docker-compose ps
   ```

3. **View logs:**
   ```bash
   # All services
   docker-compose logs -f
   
   # Specific service
   docker-compose logs -f api-gateway
   docker-compose logs -f user-service
   ```

4. **Stop all services:**
   ```bash
   docker-compose down
   ```

### Option 2: Running Services Locally

If you want to run services individually (for debugging):

1. **Start Infrastructure First:**
   ```bash
   # Start only databases and Kafka
   docker-compose up -d kafka kafbat-ui user-db posts-db notification-db connections-db discovery-server
   ```

2. **Build and Run Each Service:**
   ```bash
   # Discovery Server (must start first)
   cd discovery-server
   ./mvnw spring-boot:run

   # User Service
   cd user-service
   ./mvnw spring-boot:run

   # Posts Service
   cd posts-service
   ./mvnw spring-boot:run

   # Connections Service
   cd connections-service
   ./mvnw spring-boot:run

   # Notification Service
   cd notification-service
   ./mvnw spring-boot:run

   # Uploader Service
   cd uploader-service
   ./mvnw spring-boot:run

   # API Gateway (start last)
   cd api-gateway
   ./mvnw spring-boot:run
   ```

### Service Health Checks

Wait for services to start (usually 30-60 seconds), then verify:

- **Eureka Dashboard:** http://localhost:8761
- **Kafka UI:** http://localhost:8090
- **API Gateway:** http://localhost:8080/actuator/health

---

## Service Ports & Endpoints

| Service | Port | Base URL | Discovery Name |
|---------|------|----------|----------------|
| API Gateway | 8080 | http://localhost:8080 | - |
| Discovery Server | 8761 | http://localhost:8761 | - |
| User Service | 9020 | http://localhost:9020 | USER-SERVICE |
| Posts Service | 9010 | http://localhost:9010 | POSTS-SERVICE |
| Connections Service | 9030 | http://localhost:9030 | CONNECTIONS-SERVICE |
| Notification Service | 9040 | http://localhost:9040 | NOTIFICATION-SERVICE |
| Uploader Service | 9050 | http://localhost:9050 | UPLOADER-SERVICE |
| Kafka UI | 8090 | http://localhost:8090 | - |
| Neo4j Browser | 7474 | http://localhost:7474 | - |

---

## API Endpoints Documentation

### Base URL
All API requests go through the **API Gateway**: `http://localhost:8080`

### Authentication
Most endpoints require JWT authentication. Include the token in the Authorization header:
```
Authorization: Bearer <your-jwt-token>
```

---

## 1. User Service APIs

### 1.1 User Signup
**Endpoint:** `POST /api/v1/users/auth/signup`  
**Authentication:** Not required  
**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "password123"
}
```
**Response:** `201 Created`
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@example.com"
}
```

### 1.2 User Login
**Endpoint:** `POST /api/v1/users/auth/login`  
**Authentication:** Not required  
**Request Body:**
```json
{
  "email": "john.doe@example.com",
  "password": "password123"
}
```
**Response:** `200 OK`
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## 2. Posts Service APIs

### 2.1 Create Post
**Endpoint:** `POST /api/v1/posts/core`  
**Authentication:** Required  
**Request Body:**
```json
{
  "content": "This is my first post on LinkedIn!",
  "imageUrl": "https://example.com/image.jpg"
}
```
**Response:** `201 Created`
```json
{
  "id": 1,
  "content": "This is my first post on LinkedIn!",
  "imageUrl": "https://example.com/image.jpg",
  "userId": 1,
  "createdAt": "2024-01-15T10:30:00"
}
```

### 2.2 Get Post by ID
**Endpoint:** `GET /api/v1/posts/core/{postId}`  
**Authentication:** Required  
**Response:** `200 OK`
```json
{
  "id": 1,
  "content": "This is my first post on LinkedIn!",
  "imageUrl": "https://example.com/image.jpg",
  "userId": 1,
  "createdAt": "2024-01-15T10:30:00"
}
```

### 2.3 Get All Posts by User
**Endpoint:** `GET /api/v1/posts/core/users/{userId}/allPosts`  
**Authentication:** Required  
**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "content": "Post 1",
    "imageUrl": "https://example.com/image1.jpg",
    "userId": 1,
    "createdAt": "2024-01-15T10:30:00"
  },
  {
    "id": 2,
    "content": "Post 2",
    "imageUrl": "https://example.com/image2.jpg",
    "userId": 1,
    "createdAt": "2024-01-15T11:00:00"
  }
]
```

### 2.4 Like Post
**Endpoint:** `POST /api/v1/posts/likes/{postId}`  
**Authentication:** Required  
**Response:** `204 No Content`

### 2.5 Unlike Post
**Endpoint:** `DELETE /api/v1/posts/likes/{postId}`  
**Authentication:** Required  
**Response:** `204 No Content`

---

## 3. Connections Service APIs

### 3.1 Get First-Degree Connections
**Endpoint:** `GET /api/v1/connections/core/first-degree`  
**Authentication:** Required  
**Response:** `200 OK`
```json
[
  {
    "userId": 2,
    "name": "Jane Smith"
  },
  {
    "userId": 3,
    "name": "Bob Johnson"
  }
]
```

### 3.2 Send Connection Request
**Endpoint:** `POST /api/v1/connections/core/request/{userId}`  
**Authentication:** Required  
**Response:** `200 OK`
```json
true
```

### 3.3 Accept Connection Request
**Endpoint:** `POST /api/v1/connections/core/accept/{userId}`  
**Authentication:** Required  
**Response:** `200 OK`
```json
true
```

### 3.4 Reject Connection Request
**Endpoint:** `POST /api/v1/connections/core/reject/{userId}`  
**Authentication:** Required  
**Response:** `200 OK`
```json
true
```

---

## 4. Uploader Service APIs

### 4.1 Upload File
**Endpoint:** `POST /api/v1/uploads/file`  
**Authentication:** Required  
**Content-Type:** `multipart/form-data`  
**Request:** Form data with `file` field  
**Response:** `200 OK`
```json
"https://storage.googleapis.com/bucket-name/uuid-filename.jpg"
```
or
```json
"https://res.cloudinary.com/cloud-name/image/upload/v1234567890/filename.jpg"
```

---

## Testing with cURL

### Step 1: Signup
```bash
curl -X POST http://localhost:8080/api/v1/users/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "password123"
  }'
```

### Step 2: Login (Save Token)
```bash
TOKEN=$(curl -X POST http://localhost:8080/api/v1/users/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "password123"
  }' | jq -r '.accessToken')

echo "Token: $TOKEN"
```

### Step 3: Create Post
```bash
curl -X POST http://localhost:8080/api/v1/posts/core \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "content": "My first post!",
    "imageUrl": "https://example.com/image.jpg"
  }'
```

### Step 4: Get Post
```bash
curl -X GET http://localhost:8080/api/v1/posts/core/1 \
  -H "Authorization: Bearer $TOKEN"
```

### Step 5: Like Post
```bash
curl -X POST http://localhost:8080/api/v1/posts/likes/1 \
  -H "Authorization: Bearer $TOKEN"
```

### Step 6: Get Connections
```bash
curl -X GET http://localhost:8080/api/v1/connections/core/first-degree \
  -H "Authorization: Bearer $TOKEN"
```

### Step 7: Send Connection Request
```bash
curl -X POST http://localhost:8080/api/v1/connections/core/request/2 \
  -H "Authorization: Bearer $TOKEN"
```

### Step 8: Upload File
```bash
curl -X POST http://localhost:8080/api/v1/uploads/file \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@/path/to/your/image.jpg"
```

---

## Testing with Postman

### Postman Collection Setup

1. **Create Environment Variables:**
   - `base_url`: `http://localhost:8080`
   - `token`: (will be set after login)

2. **Create Collection:** "LinkedIn Microservices APIs"

### Request Examples

#### 1. Signup
- **Method:** POST
- **URL:** `{{base_url}}/api/v1/users/auth/signup`
- **Headers:** `Content-Type: application/json`
- **Body (raw JSON):**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "password123"
}
```

#### 2. Login
- **Method:** POST
- **URL:** `{{base_url}}/api/v1/users/auth/login`
- **Headers:** `Content-Type: application/json`
- **Body (raw JSON):**
```json
{
  "email": "john.doe@example.com",
  "password": "password123"
}
```
- **Tests Tab (to save token):**
```javascript
if (pm.response.code === 200) {
    var jsonData = pm.response.json();
    pm.environment.set("token", jsonData.accessToken);
}
```

#### 3. Create Post
- **Method:** POST
- **URL:** `{{base_url}}/api/v1/posts/core`
- **Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer {{token}}`
- **Body (raw JSON):**
```json
{
  "content": "My first post!",
  "imageUrl": "https://example.com/image.jpg"
}
```

#### 4. Get Post
- **Method:** GET
- **URL:** `{{base_url}}/api/v1/posts/core/1`
- **Headers:** `Authorization: Bearer {{token}}`

#### 5. Like Post
- **Method:** POST
- **URL:** `{{base_url}}/api/v1/posts/likes/1`
- **Headers:** `Authorization: Bearer {{token}}`

#### 6. Get Connections
- **Method:** GET
- **URL:** `{{base_url}}/api/v1/connections/core/first-degree`
- **Headers:** `Authorization: Bearer {{token}}`

#### 7. Send Connection Request
- **Method:** POST
- **URL:** `{{base_url}}/api/v1/connections/core/request/2`
- **Headers:** `Authorization: Bearer {{token}}`

#### 8. Upload File
- **Method:** POST
- **URL:** `{{base_url}}/api/v1/uploads/file`
- **Headers:** `Authorization: Bearer {{token}}`
- **Body:** form-data
  - Key: `file` (type: File)
  - Value: Select a file

---

## Testing with HTTPie

### Install HTTPie
```bash
# macOS
brew install httpie

# Windows
pip install httpie

# Linux
sudo apt-get install httpie
```

### Example Requests

#### Signup
```bash
http POST localhost:8080/api/v1/users/auth/signup \
  name="John Doe" \
  email="john.doe@example.com" \
  password="password123"
```

#### Login
```bash
http POST localhost:8080/api/v1/users/auth/login \
  email="john.doe@example.com" \
  password="password123"
```

#### Create Post (with token)
```bash
TOKEN="your-jwt-token-here"

http POST localhost:8080/api/v1/posts/core \
  Authorization:"Bearer $TOKEN" \
  content="My first post!" \
  imageUrl="https://example.com/image.jpg"
```

#### Get Post
```bash
http GET localhost:8080/api/v1/posts/core/1 \
  Authorization:"Bearer $TOKEN"
```

#### Upload File
```bash
http POST localhost:8080/api/v1/uploads/file \
  Authorization:"Bearer $TOKEN" \
  file@/path/to/image.jpg
```

---

## Complete Test Flow

### Scenario: Complete User Journey

1. **User 1 Signup:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/users/auth/signup \
     -H "Content-Type: application/json" \
     -d '{"name":"Alice","email":"alice@example.com","password":"pass123"}'
   ```
   Save User 1 ID (e.g., 1)

2. **User 1 Login:**
   ```bash
   TOKEN1=$(curl -s -X POST http://localhost:8080/api/v1/users/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"alice@example.com","password":"pass123"}' | jq -r '.accessToken')
   ```

3. **User 2 Signup:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/users/auth/signup \
     -H "Content-Type: application/json" \
     -d '{"name":"Bob","email":"bob@example.com","password":"pass123"}'
   ```
   Save User 2 ID (e.g., 2)

4. **User 2 Login:**
   ```bash
   TOKEN2=$(curl -s -X POST http://localhost:8080/api/v1/users/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"bob@example.com","password":"pass123"}' | jq -r '.accessToken')
   ```

5. **User 1 Creates Post:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/posts/core \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer $TOKEN1" \
     -d '{"content":"Hello from Alice!","imageUrl":""}'
   ```
   Save Post ID (e.g., 1)

6. **User 2 Sends Connection Request to User 1:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/connections/core/request/1 \
     -H "Authorization: Bearer $TOKEN2"
   ```

7. **User 1 Accepts Connection Request:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/connections/core/accept/2 \
     -H "Authorization: Bearer $TOKEN1"
   ```

8. **User 2 Likes User 1's Post:**
   ```bash
   curl -X POST http://localhost:8080/api/v1/posts/likes/1 \
     -H "Authorization: Bearer $TOKEN2"
   ```

9. **User 2 Gets Connections:**
   ```bash
   curl -X GET http://localhost:8080/api/v1/connections/core/first-degree \
     -H "Authorization: Bearer $TOKEN2"
   ```

10. **Check Notifications** (via database or Kafka UI):
    - User 1 should receive notification about post being liked
    - Check Kafka topics: `post-liked-topic`, `post-created-topic`

---

## Verification Checklist

### Infrastructure
- [ ] All Docker containers are running (`docker-compose ps`)
- [ ] Eureka Dashboard accessible at http://localhost:8761
- [ ] All services registered in Eureka
- [ ] Kafka UI accessible at http://localhost:8090
- [ ] Neo4j Browser accessible at http://localhost:7474

### API Gateway
- [ ] API Gateway responds at http://localhost:8080
- [ ] Health check: http://localhost:8080/actuator/health

### User Service
- [ ] Signup endpoint works
- [ ] Login endpoint returns JWT token
- [ ] Token can be used for authenticated requests

### Posts Service
- [ ] Create post works with authentication
- [ ] Get post by ID works
- [ ] Get all posts by user works
- [ ] Like/unlike post works

### Connections Service
- [ ] Get connections works
- [ ] Send connection request works
- [ ] Accept/reject connection request works

### Uploader Service
- [ ] File upload works (requires cloud credentials)

### Event-Driven Features
- [ ] User creation triggers Kafka event
- [ ] Post creation triggers Kafka event
- [ ] Post like triggers Kafka event
- [ ] Connection request triggers Kafka event
- [ ] Notifications are created via Kafka consumers

### Database Verification
- [ ] User data persisted in PostgreSQL (user-db)
- [ ] Post data persisted in PostgreSQL (posts-db)
- [ ] Notification data persisted in PostgreSQL (notification-db)
- [ ] Connection data persisted in Neo4j (connections-db)

---

## Troubleshooting

### Services Not Starting
1. Check Docker logs: `docker-compose logs <service-name>`
2. Verify ports are not in use: `netstat -an | grep <port>`
3. Check database connectivity
4. Verify Kafka is running

### Authentication Errors
1. Ensure token is included: `Authorization: Bearer <token>`
2. Check token hasn't expired
3. Verify JWT secret key matches across services

### Service Discovery Issues
1. Check Eureka dashboard: http://localhost:8761
2. Verify service names match in application.properties
3. Ensure discovery-server started first

### Kafka Issues
1. Check Kafka UI: http://localhost:8090
2. Verify topics are created
3. Check consumer groups

### Database Connection Issues
1. Verify database containers are running
2. Check connection strings in application.properties
3. Verify credentials match

---

## Additional Resources

- **Eureka Dashboard:** http://localhost:8761
- **Kafka UI:** http://localhost:8090
- **Neo4j Browser:** http://localhost:7474 (username: neo4j, password: password)
- **API Gateway Health:** http://localhost:8080/actuator/health

---

## Notes

1. **Notification Service** doesn't expose REST endpoints - it's purely event-driven via Kafka
2. **Uploader Service** requires cloud credentials (GCS or Cloudinary) in environment variables
3. All authenticated endpoints require valid JWT token
4. User ID is extracted from JWT token automatically by the gateway
5. Services communicate via Eureka service discovery

---

**Happy Testing! 🚀**
