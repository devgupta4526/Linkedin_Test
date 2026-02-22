# Quick Start Guide - LinkedIn Microservices

## 🚀 Quick Start (3 Steps)

### 1. Start All Services
```bash
cd linkedIn-app
docker-compose up -d
```

### 2. Wait for Services to Start (~30-60 seconds)
Check service status:
```bash
docker-compose ps
```

Verify services are registered:
- **Eureka Dashboard:** http://localhost:8761
- **Kafka UI:** http://localhost:8090

### 3. Test APIs

#### Option A: Automated Testing (Recommended)
**Windows PowerShell:**
```powershell
cd linkedIn-app
.\test-apis.ps1
```

**Linux/Mac:**
```bash
cd linkedIn-app
chmod +x test-apis.sh
./test-apis.sh
```

#### Option B: Manual Testing with cURL
```bash
# 1. Signup
curl -X POST http://localhost:8080/api/v1/users/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"pass123"}'

# 2. Login (save token)
TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/users/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"pass123"}' | jq -r '.accessToken')

# 3. Create Post
curl -X POST http://localhost:8080/api/v1/posts/core \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"content":"My first post!","imageUrl":""}'
```

#### Option C: Postman Collection
1. Import `LinkedIn_Microservices.postman_collection.json` into Postman
2. Set environment variable: `base_url = http://localhost:8080`
3. Run requests in order (Signup → Login → Create Post → etc.)

---

## 📚 Documentation Files

- **`API_TESTING_GUIDE.md`** - Complete API documentation with all endpoints
- **`TECHNOLOGY_STACK.md`** - Detailed technology and design patterns
- **`RESUME_SUMMARY.md`** - Resume-ready summary
- **`LinkedIn_Microservices.postman_collection.json`** - Postman collection

---

## 🔍 Service URLs

| Service | URL |
|---------|-----|
| API Gateway | http://localhost:8080 |
| Eureka Dashboard | http://localhost:8761 |
| Kafka UI | http://localhost:8090 |
| Neo4j Browser | http://localhost:7474 |

---

## 📝 API Endpoints Summary

### User Service
- `POST /api/v1/users/auth/signup` - User registration
- `POST /api/v1/users/auth/login` - User login (returns JWT token)

### Posts Service
- `POST /api/v1/posts/core` - Create post (Auth required)
- `GET /api/v1/posts/core/{postId}` - Get post by ID (Auth required)
- `GET /api/v1/posts/core/users/{userId}/allPosts` - Get user's posts (Auth required)
- `POST /api/v1/posts/likes/{postId}` - Like post (Auth required)
- `DELETE /api/v1/posts/likes/{postId}` - Unlike post (Auth required)

### Connections Service
- `GET /api/v1/connections/core/first-degree` - Get connections (Auth required)
- `POST /api/v1/connections/core/request/{userId}` - Send connection request (Auth required)
- `POST /api/v1/connections/core/accept/{userId}` - Accept request (Auth required)
- `POST /api/v1/connections/core/reject/{userId}` - Reject request (Auth required)

### Uploader Service
- `POST /api/v1/uploads/file` - Upload file (Auth required, multipart/form-data)

---

## 🛠️ Troubleshooting

### Services Not Starting
```bash
# Check logs
docker-compose logs -f <service-name>

# Restart specific service
docker-compose restart <service-name>

# Restart all services
docker-compose restart
```

### Port Already in Use
```bash
# Windows
netstat -ano | findstr :8080

# Linux/Mac
lsof -i :8080
```

### Check Service Health
```bash
# API Gateway health
curl http://localhost:8080/actuator/health

# Check Eureka for registered services
open http://localhost:8761
```

---

## 📖 Next Steps

1. Read **`API_TESTING_GUIDE.md`** for detailed API documentation
2. Import Postman collection for easy testing
3. Run automated test script to verify all endpoints
4. Explore Kafka UI to see event-driven communication
5. Check Neo4j Browser to see graph relationships

---

**Happy Testing! 🎉**
