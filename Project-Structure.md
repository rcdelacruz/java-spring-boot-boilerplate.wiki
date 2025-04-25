# Project Structure

This page explains the organization of the Spring Boot Training Boilerplate codebase, following standard Spring Boot conventions and best practices.

## Directory Structure

The project follows a standard Maven project structure with the main code in `src/main/java` and tests in `src/test/java`:

```
src/main/java/com/example/training/
├── config/                 # Configuration classes
│   ├── SecurityConfig.java
│   ├── WebConfig.java
│   └── SwaggerConfig.java
├── controller/             # REST controllers
│   ├── UserController.java
│   ├── AuthController.java
│   └── EnvironmentController.java
├── dto/                    # Data transfer objects
│   ├── UserDto.java
│   ├── AuthRequestDto.java
│   └── AuthResponseDto.java
├── exception/              # Custom exceptions and handler
│   ├── GlobalExceptionHandler.java
│   ├── ResourceNotFoundException.java
│   └── ValidationException.java
├── model/                  # Domain entities
│   └── User.java
├── repository/             # Data access layer
│   └── UserRepository.java
├── security/               # Security configuration
│   ├── JwtAuthenticationFilter.java
│   ├── JwtTokenProvider.java
│   └── CustomUserDetailsService.java
├── service/                # Business logic
│   ├── UserService.java
│   ├── AuthService.java
│   └── impl/
│       ├── UserServiceImpl.java
│       └── AuthServiceImpl.java
├── util/                   # Utility classes
│   └── AppUtils.java
└── TrainingApplication.java  # Application entry point
```

## Key Components

### Configuration (`config/`)

Contains Spring configuration classes:

- **SecurityConfig.java**: Spring Security configuration with JWT authentication
- **WebConfig.java**: Web-related configurations like CORS
- **SwaggerConfig.java**: OpenAPI/Swagger documentation configuration
- **EnvironmentLogger.java**: Logs environment information at startup

### Controllers (`controller/`)

REST controllers that handle HTTP requests:

- **AuthController.java**: Authentication endpoints (login, register)
- **UserController.java**: User management endpoints
- **EnvironmentController.java**: Environment information endpoint

### Data Transfer Objects (`dto/`)

Objects used to transfer data between layers:

- **UserDto.java**: User data for API requests/responses
- **AuthRequestDto.java**: Authentication request data
- **AuthResponseDto.java**: Authentication response with JWT token

### Exceptions (`exception/`)

Custom exceptions and global exception handling:

- **GlobalExceptionHandler.java**: Centralized exception handling
- **ResourceNotFoundException.java**: For 404-like errors
- **ValidationException.java**: For validation errors

### Models (`model/`)

JPA entities that map to database tables:

- **User.java**: User entity with roles

### Repositories (`repository/`)

Spring Data JPA repositories for database access:

- **UserRepository.java**: User data access methods

### Security (`security/`)

Security-related components:

- **JwtAuthenticationFilter.java**: Filter for JWT authentication
- **JwtTokenProvider.java**: JWT token generation and validation
- **CustomUserDetailsService.java**: User details service for authentication

### Services (`service/`)

Business logic implementation:

- **UserService.java** & **UserServiceImpl.java**: User management logic
- **AuthService.java** & **AuthServiceImpl.java**: Authentication logic

## Resource Files

The `src/main/resources` directory contains:

- **application.yml**: Common application configuration
- **application-dev.yml**: Development-specific configuration
- **application-prod.yml**: Production-specific configuration
- **application-local.yml**: Local development configuration
- **application-test.yml**: Test configuration
- **db/migration/**: Flyway database migration scripts

## Test Structure

The `src/test/java` directory mirrors the main structure:

```
src/test/java/com/example/training/
├── controller/             # Controller tests
├── repository/             # Repository tests
├── service/                # Service tests
└── TrainingApplicationTests.java  # Main application test
```

## Docker Configuration

- **Dockerfile**: Multi-stage build for the application
- **docker-compose.yml**: Base Docker Compose configuration
- **docker-compose.dev.yml**: Development-specific Docker configuration
- **docker-compose.prod.yml**: Production-specific Docker configuration

## CI/CD Configuration

- **.github/workflows/dev-ci.yml**: CI/CD workflow for the develop branch
- **.github/workflows/prod-ci.yml**: CI/CD workflow for the master branch

## Layered Architecture

The project follows a standard layered architecture:

1. **Presentation Layer** (Controllers): Handles HTTP requests and responses
2. **Service Layer** (Services): Contains business logic
3. **Data Access Layer** (Repositories): Interacts with the database
4. **Domain Layer** (Models): Represents business entities

This separation of concerns makes the code more maintainable, testable, and scalable.
