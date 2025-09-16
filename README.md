# Spring Boot Microservices Learning Project

A comprehensive microservices project built with Spring Boot and Spring Cloud to demonstrate key microservices patterns and concepts.

## 🏗️ Architecture Overview

This project implements a microservices architecture with the following components:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client/UI     │───▶│   API Gateway    │───▶│ Discovery Service│
│   (Port 8080)   │    │   (Port 8080)    │    │   (Port 8761)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ├──────────────────────┬─────────────────────
                                ▼                      ▼
                        ┌─────────────────┐    ┌─────────────────┐
                        │  User Service   │    │ Product Service │
                        │   (Port 8081)   │    │   (Port 8082)   │
                        └─────────────────┘    └─────────────────┘
```

## 📁 Project Structure

```
microservices-parent/
├── discovery-service/          # Eureka Service Registry
├── api-gateway/               # Spring Cloud Gateway
├── user-service/              # User management microservice
├── product-service/           # Product catalog microservice
├── pom.xml                   # Parent POM configuration
└── README.md                 # This file
```

## 🚀 Services Overview

### 1. Discovery Service (Port 8761)
- **Technology**: Spring Cloud Netflix Eureka Server
- **Purpose**: Service registry and discovery
- **URL**: http://localhost:8761
- **Features**:
  - Automatic service registration
  - Health monitoring
  - Load balancing support

### 2. API Gateway (Port 8080)
- **Technology**: Spring Cloud Gateway
- **Purpose**: Single entry point for all client requests
- **URL**: http://localhost:8080
- **Features**:
  - Request routing
  - Load balancing
  - Cross-cutting concerns (logging, security, monitoring)

### 3. User Service (Port 8081)
- **Technology**: Spring Boot + JPA + H2 Database
- **Purpose**: Manage user data and operations
- **Database**: H2 in-memory database
- **Features**:
  - CRUD operations for users
  - Email validation and uniqueness
  - Search functionality
  - RESTful API endpoints

### 4. Product Service (Port 8082)
- **Technology**: Spring Boot + JPA + H2 Database
- **Purpose**: Manage product catalog and inventory
- **Database**: H2 in-memory database
- **Features**:
  - CRUD operations for products
  - Category-based filtering
  - Stock management
  - Search functionality

## 🔧 Prerequisites

- **Java 17** or higher
- **Maven 3.6+**
- **IDE** (IntelliJ IDEA, Eclipse, or VS Code)

## 🏃‍♂️ Running the Application

### Option 1: Using Maven (Recommended)

1. **Start the Discovery Service** (Must be started first):
   ```bash
   cd discovery-service
   mvn spring-boot:run
   ```
   Wait for the service to start (check http://localhost:8761)

2. **Start the API Gateway**:
   ```bash
   cd api-gateway
   mvn spring-boot:run
   ```

3. **Start the User Service**:
   ```bash
   cd user-service
   mvn spring-boot:run
   ```

4. **Start the Product Service**:
   ```bash
   cd product-service
   mvn spring-boot:run
   ```

### Option 2: Using Maven from Root

```bash
# Build all modules
mvn clean install

# Run each service in separate terminals
cd discovery-service && mvn spring-boot:run
cd api-gateway && mvn spring-boot:run
cd user-service && mvn spring-boot:run
cd product-service && mvn spring-boot:run
```

## 🌐 API Endpoints

### Through API Gateway (http://localhost:8080)

#### User Service Endpoints
- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `GET /api/users/email/{email}` - Get user by email
- `GET /api/users/search?term={searchTerm}` - Search users
- `POST /api/users` - Create new user
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user
- `GET /api/users/health` - Health check

#### Product Service Endpoints
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `GET /api/products/category/{category}` - Get products by category
- `GET /api/products/search?term={searchTerm}` - Search products
- `GET /api/products/available` - Get available products (stock > 0)
- `POST /api/products` - Create new product
- `PUT /api/products/{id}` - Update product
- `PATCH /api/products/{id}/stock?stock={quantity}` - Update stock
- `DELETE /api/products/{id}` - Delete product
- `GET /api/products/health` - Health check

### Direct Service Access

#### User Service (http://localhost:8081)
- All endpoints available at `/api/users/*`

#### Product Service (http://localhost:8082)
- All endpoints available at `/api/products/*`

## 📊 Sample API Calls

### Create a User
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com"
  }'
```

### Create a Product
```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Gaming Laptop",
    "description": "High-performance gaming laptop",
    "price": 1599.99,
    "category": "Electronics",
    "quantityInStock": 25
  }'
```

### Search Products
```bash
curl "http://localhost:8080/api/products/search?term=laptop"
```

## 🎯 Learning Objectives

This project demonstrates the following microservices concepts:

### 1. **Service Discovery**
- Automatic service registration with Eureka
- Dynamic service discovery
- Health monitoring and failover

### 2. **API Gateway Pattern**
- Single entry point for clients
- Request routing and load balancing
- Centralized cross-cutting concerns

### 3. **Microservices Design Patterns**
- Single Responsibility Principle
- Database per Service
- Decentralized governance

### 4. **Spring Boot Features**
- Auto-configuration
- Embedded servers
- Actuator for monitoring
- Spring Data JPA for data access

### 5. **Spring Cloud Integration**
- Service registration and discovery
- Client-side load balancing
- Gateway routing

### 6. **RESTful API Design**
- Resource-based URLs
- HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Proper status codes
- Input validation

## 🔍 Monitoring and Management

### Eureka Dashboard
- **URL**: http://localhost:8761
- **Purpose**: View registered services and their health status

### H2 Database Consoles
- **User Service**: http://localhost:8081/h2-console
- **Product Service**: http://localhost:8082/h2-console
- **Connection Details**:
  - JDBC URL: `jdbc:h2:mem:userdb` (for user service) or `jdbc:h2:mem:productdb` (for product service)
  - Username: `sa`
  - Password: `password`

### Health Endpoints
- **User Service**: http://localhost:8081/actuator/health
- **Product Service**: http://localhost:8082/actuator/health

## 🏗️ Extending the Project

### Adding New Microservices
1. Create a new module in the parent POM
2. Add Spring Boot and Eureka Client dependencies
3. Implement your business logic
4. Register with Eureka using `@EnableDiscoveryClient`
5. Add routes to the API Gateway configuration

### Adding Inter-Service Communication
- Use `RestTemplate` or `WebClient` for HTTP calls
- Implement `@LoadBalanced` for client-side load balancing
- Consider using Spring Cloud OpenFeign for declarative clients

### Adding Configuration Management
- Implement Spring Cloud Config Server
- Externalize configuration properties
- Enable dynamic configuration updates

### Adding Resilience Patterns
- Implement Circuit Breaker with Resilience4j
- Add retry mechanisms
- Implement bulkhead patterns

## 🐛 Troubleshooting

### Common Issues

1. **Services not registering with Eureka**
   - Ensure Discovery Service is running first
   - Check Eureka client configuration
   - Verify network connectivity

2. **API Gateway routing issues**
   - Check service registration in Eureka
   - Verify route configuration in `application.yml`
   - Check service naming consistency

3. **Database connection issues**
   - H2 databases are in-memory and reset on restart
   - Check H2 console for data verification
   - Verify datasource configuration

4. **Port conflicts**
   - Ensure ports 8080, 8081, 8082, and 8761 are available
   - Modify ports in `application.yml` if needed

## 📚 Additional Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [Microservices Patterns](https://microservices.io/patterns/)
- [Martin Fowler's Microservices Article](https://martinfowler.com/articles/microservices.html)

## 🤝 Contributing

This is a learning project. Feel free to:
- Add new features
- Improve existing code
- Add more microservices
- Implement additional patterns
- Enhance documentation

---

Happy Learning! 🚀
