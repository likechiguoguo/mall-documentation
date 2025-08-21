# System Architecture

## Overview

The Mall e-commerce platform follows a microservices architecture with clear separation of concerns.

## Architecture Diagram

```
+-------------------+     +-------------------+     +-------------------+
|   Web Frontend    |     |   API Gateway     |     |   User Service    |
|   (Vue.js)        |---->|   (Spring Cloud   |---->|   (Spring Boot)   |
+-------------------+     +-------------------+     +-------------------+
                                 |
                                 |
                    +-------------------+     +-------------------+
                    |   Product Service |     |   Order Service   |
                    |   (Spring Boot)   |     |   (Spring Boot)   |
                    +-------------------+     +-------------------+
```

## Service Components

### 1. API Gateway
- Routes requests to appropriate services
- Handles authentication and authorization
- Load balancing and rate limiting

### 2. User Service
- User registration and authentication
- Profile management
- Address book functionality

### 3. Product Service
- Product catalog management
- Inventory management
- Search and filtering

### 4. Order Service
- Shopping cart management
- Order processing
- Payment integration

## Database Design

### MySQL Databases
- `mall_user`: User-related data
- `mall_product`: Product catalog and inventory
- `mall_order`: Order and transaction data

### Redis Cache
- Session management
- Shopping cart data
- Frequently accessed data

## Deployment Architecture

- **Docker Containers**: Each service runs in its own container
- **Nginx**: Reverse proxy and load balancer
- **MySQL Cluster**: Master-slave replication
- **Redis Cluster**: Distributed caching