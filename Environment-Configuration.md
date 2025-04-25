# Environment Configuration

This page explains how to configure different environments in the Spring Boot Training Boilerplate.

## Environment Overview

The application supports multiple environments with clear separation between development and production configurations. This allows for different settings based on where the application is running.

## Environment Structure

The project uses the following files for environment configuration:

### Base Configuration

- **`application.yml`**: Common settings for all environments
- **`docker-compose.yml`**: Base Docker Compose configuration

### Development Environment

- **`application-dev.yml`**: Development-specific application settings
- **`docker-compose.dev.yml`**: Development-specific Docker settings
- **`.github/workflows/dev-ci.yml`**: CI/CD pipeline for the develop branch

### Production Environment

- **`application-prod.yml`**: Production-specific application settings
- **`docker-compose.prod.yml`**: Production-specific Docker settings
- **`.github/workflows/prod-ci.yml`**: CI/CD pipeline for the master branch

### Local Development Environment

- **`application-local.yml`**: Local development-specific settings

### Test Environment

- **`application-test.yml`**: Test-specific settings (uses H2 in-memory database)

## Spring Profiles

Spring profiles are used to activate different configurations:

- **`local`**: Local development (default)
- **`dev`**: Development environment
- **`prod`**: Production environment
- **`test`**: Testing environment

## Setting the Active Profile

### With Maven

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

### With Java

```bash
java -jar app.jar --spring.profiles.active=dev
```

### With Docker Compose

```bash
# Development
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Production
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### With Environment Variable

```bash
export SPRING_PROFILES_ACTIVE=dev
```

## Environment-Specific Settings

### Development Environment

Development environment is optimized for developer productivity:

- Debug-level logging
- Detailed SQL logging
- Swagger UI enabled
- All actuator endpoints exposed
- Simplified security (all endpoints accessible)
- Default credentials and secrets

To start the development environment:

```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

This will:
- Set the active profile to `dev`
- Enable debug logging
- Use development-specific settings
- Use a named volume for development data persistence

### Production Environment

Production environment is optimized for security and performance:

- Info-level logging
- Minimal SQL logging
- Swagger UI disabled by default
- Limited actuator endpoints
- Strict security rules
- Environment variables for sensitive information
- Resource limits for containers

To start the production environment:

```bash
# Set required environment variables
export JWT_SECRET=your-secure-jwt-secret
export DB_USERNAME=prod-username
export DB_PASSWORD=prod-password
export DB_NAME=prod-db
export CORS_ALLOWED_ORIGINS=https://your-frontend-domain.com

# Start the production environment
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## Environment Variables

The application uses environment variables for configuration, especially for sensitive information:

| Variable | Description | Default |
|----------|-------------|---------|
| `SPRING_PROFILES_ACTIVE` | Active Spring profile | `local` |
| `JWT_SECRET` | Secret key for JWT tokens | Development value (insecure) |
| `DB_USERNAME` | Database username | `postgres` |
| `DB_PASSWORD` | Database password | `postgres` |
| `DB_NAME` | Database name | `trainingdb` |
| `DB_HOST` | Database host | `localhost` or `db` |
| `DB_PORT` | Database port | `5432` |
| `CORS_ALLOWED_ORIGINS` | Allowed origins for CORS | `http://localhost:3000` |
| `ENABLE_SWAGGER_UI` | Enable Swagger UI in production | `false` |
| `ENABLE_API_DOCS` | Enable API docs in production | `false` |

## Identifying the Current Environment

You can identify which environment the application is running in through multiple methods:

### 1. Application Logs

Check the logs at startup for clear environment indicators:

```
=============================================================
Application Name: training
Application Version: 1.0.0
Build Time: 2023-04-24T08:17:41.173Z
Active Profile: dev|prod
Environment: DEVELOPMENT|PRODUCTION
=============================================================
```

### 2. Environment Endpoint

Use the dedicated environment information endpoint:

```bash
curl http://localhost:8080/api/v1/environment
```

Response:
```json
{
  "activeProfile": "dev|prod",
  "environment": "Development|Production",
  "buildTime": "...",
  "version": "1.0.0"
}
```

### 3. Swagger UI

The Swagger UI includes a visual indicator showing which environment you're currently using:
- **Development**: Blue header
- **Production**: Red header with warning message

## Configuration Properties

The application uses type-safe configuration properties for various settings:

```java
@Value("${spring.profiles.active:}")
private String activeProfile;

@Value("${app.security.jwt.secret}")
private String jwtSecret;
```

## Best Practices

1. **Never commit sensitive information** to version control
2. **Use environment variables** for sensitive configuration
3. **Set appropriate defaults** for development convenience
4. **Override settings** for production environments
5. **Use different database instances** for different environments
6. **Apply stricter security** in production
7. **Limit resource usage** in production to prevent runaway processes
