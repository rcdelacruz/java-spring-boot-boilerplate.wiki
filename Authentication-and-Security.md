# Authentication and Security

This page explains the authentication and security mechanisms implemented in the Spring Boot Training Boilerplate.

## Overview

The application uses JWT (JSON Web Token) based authentication with Spring Security. This stateless authentication approach is well-suited for RESTful APIs and microservices.

## Security Components

### Security Configuration

The security configuration is defined in `SecurityConfig.java`:

- Configures security filter chain
- Sets up authentication provider
- Configures password encoding
- Defines secured and public endpoints
- Configures stateless session management

### JWT Authentication

JWT authentication is implemented through several components:

1. **JwtTokenProvider**: Generates and validates JWT tokens
2. **JwtAuthenticationFilter**: Intercepts requests to validate JWT tokens
3. **CustomUserDetailsService**: Loads user details for authentication

### Authentication Flow

1. **Registration**:
   - User registers via `/api/v1/auth/register` endpoint
   - Password is encoded using BCrypt
   - User is saved to the database with default role "USER"
   - JWT token is generated and returned

2. **Login**:
   - User authenticates via `/api/v1/auth/login` endpoint
   - Credentials are validated against the database
   - JWT token is generated and returned

3. **Authenticated Requests**:
   - Client includes JWT token in the Authorization header
   - JwtAuthenticationFilter validates the token
   - User is authenticated for the request

## User Roles

The application supports three roles:

- **USER**: Standard user with basic permissions
- **ADMIN**: Administrative user with elevated permissions
- **GUEST**: Limited access user (if implemented)

Roles are stored in the `user_roles` table and loaded during authentication.

## Default Users

The application comes with a default admin user (created by Flyway migration):

- **Username**: admin
- **Password**: password
- **Roles**: ADMIN, USER

## Role-Based Access Control

Method-level security is enabled with `@EnableMethodSecurity`, allowing for annotations like:

- `@PreAuthorize("hasRole('ADMIN')")`: Restricts access to admins
- `@PreAuthorize("hasRole('USER')")`: Restricts access to users
- `@PreAuthorize("isAuthenticated()")`: Requires any authenticated user

## Public Endpoints

The following endpoints are accessible without authentication:

- `/api/v1/auth/**`: Authentication endpoints
- `/api/v1/environment`: Environment information
- `/swagger-ui/**`: Swagger UI
- `/v3/api-docs/**`: OpenAPI documentation
- `/actuator/**`: Actuator endpoints

## Security in Different Environments

Security behavior varies by environment:

- **Development** (local/dev): All endpoints are accessible without authentication for easier development
- **Production**: Strict security rules are applied, requiring authentication for protected endpoints

## JWT Configuration

JWT settings are configured in `application.yml`:

```yaml
app:
  security:
    jwt:
      secret: ${JWT_SECRET:verySecureJwtSecretKeyThatIsAtLeast32CharactersLong}
      expiration: 86400000 # 24 hours
```

In production, the JWT secret should be provided via environment variable.

## CORS Configuration

Cross-Origin Resource Sharing is configured to allow frontend applications to access the API:

```yaml
app:
  security:
    cors:
      allowed-origins: ${CORS_ALLOWED_ORIGINS:http://localhost:3000}
      allowed-methods: GET,POST,PUT,DELETE,OPTIONS
      allowed-headers: "*"
```

## Password Encoding

Passwords are encoded using BCrypt, a strong hashing algorithm:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

## Security Best Practices

The application follows these security best practices:

1. **No Sensitive Data in JWT**: Tokens contain only essential claims
2. **Password Hashing**: Passwords are never stored in plain text
3. **HTTPS Recommended**: Production deployments should use HTTPS
4. **Environment Variables**: Sensitive configuration is externalized
5. **Input Validation**: All user inputs are validated
6. **CORS Protection**: Restricts cross-origin requests
7. **CSRF Disabled**: For stateless REST APIs (with proper token validation)
8. **Proper Error Handling**: No sensitive information in error responses
