# API Documentation

This page provides information about the API endpoints available in the Spring Boot Training Boilerplate.

## Swagger UI

The application includes Swagger UI for interactive API documentation. When the application is running, you can access it at:

```
http://localhost:8080/swagger-ui.html
```

Swagger UI provides:
- A complete list of all API endpoints
- Request and response schemas
- The ability to try out API calls directly from the browser
- Authentication support for testing secured endpoints

## Environment Indicator

The Swagger UI includes a visual indicator showing which environment you're currently using:
- **Development**: Blue header
- **Production**: Red header with warning message

This helps prevent accidental API calls to production environments.

## API Endpoints

### Authentication Endpoints

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/v1/auth/login` | Authenticate user and get JWT token | None |
| POST | `/api/v1/auth/register` | Register a new user | None |

#### Login Example

Request:
```json
{
  "username": "admin",
  "password": "password"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "admin",
  "userId": 1
}
```

#### Register Example

Request:
```json
{
  "username": "newuser",
  "email": "user@example.com",
  "password": "password123",
  "firstName": "New",
  "lastName": "User",
  "roles": ["USER"]
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "newuser",
  "userId": 2
}
```

### User Endpoints

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| GET | `/api/v1/users` | Get all users | Required |
| GET | `/api/v1/users/{id}` | Get user by ID | Required |
| POST | `/api/v1/users` | Create a new user | Required |
| PUT | `/api/v1/users/{id}` | Update a user | Required |
| DELETE | `/api/v1/users/{id}` | Delete a user | Required |
| GET | `/api/v1/users/me` | Get current user | Required |

### Environment Endpoint

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| GET | `/api/v1/environment` | Get environment information | None |

Response:
```json
{
  "activeProfile": "dev",
  "environment": "Development",
  "buildTime": "2023-04-24T08:17:41.173Z",
  "version": "1.0.0"
}
```

### Actuator Endpoints

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| GET | `/actuator/health` | Application health information | None |
| GET | `/actuator/info` | Application information | None |
| GET | `/actuator/metrics` | Application metrics | None (dev) / Required (prod) |

## Authentication

For authenticated endpoints, include the JWT token in the Authorization header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

In Swagger UI, you can:
1. Click the "Authorize" button
2. Enter your JWT token
3. Click "Authorize"

This will include the token in all API requests made through Swagger UI.

## Error Responses

The API returns standardized error responses:

```json
{
  "timestamp": "2023-04-24T10:15:30.123Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Username already exists",
  "path": "/api/v1/auth/register"
}
```

Common HTTP status codes:
- **200 OK**: Successful request
- **201 Created**: Resource created successfully
- **400 Bad Request**: Invalid input
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource not found
- **500 Internal Server Error**: Server-side error

## API Versioning

All endpoints are prefixed with `/api/v1/` to support API versioning. Future versions would use `/api/v2/`, etc.
