# Docker Setup

This page explains how to use Docker and Docker Compose with the Spring Boot Training Boilerplate.

## Docker Overview

The application is containerized using Docker, which provides several benefits:

- Consistent environment across development, testing, and production
- Easy setup without installing dependencies locally
- Simplified deployment process
- Isolation from the host system

## Docker Components

### Dockerfile

The `Dockerfile` uses a multi-stage build process:

1. **Build Stage**: Uses Maven to compile and package the application
2. **Run Stage**: Uses a minimal JRE image to run the application

```dockerfile
# Build stage
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app

# Copy maven files first to leverage Docker cache
COPY pom.xml .

# Copy source code
COPY src ./src

# Build the application
RUN mvn clean package -DskipTests

# Run stage
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Docker Compose Files

The project uses multiple Docker Compose files for different environments:

- **`docker-compose.yml`**: Base configuration shared across environments
- **`docker-compose.dev.yml`**: Development-specific configuration
- **`docker-compose.prod.yml`**: Production-specific configuration

This approach allows for environment-specific settings while reusing common configuration.

## Running with Docker Compose

### Development Environment

```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

This will:
- Build the application image
- Start the application with the `dev` profile
- Start a PostgreSQL database
- Create a named volume for development data
- Configure appropriate environment variables

### Production Environment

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

This will:
- Build the application image with production settings
- Start the application with the `prod` profile
- Start a PostgreSQL database with production configuration
- Apply resource limits for containers
- Use environment variables for sensitive information

## Docker Compose Configuration

### Base Configuration (`docker-compose.yml`)

```yaml
# Base configuration that can be extended by dev or prod configurations
services:
  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
```

### Development Configuration (`docker-compose.dev.yml`)

```yaml
# Development environment configuration
services:
  app:
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/trainingdb
      - SPRING_DATASOURCE_USERNAME=postgres
      - SPRING_DATASOURCE_PASSWORD=postgres
      - LOGGING_LEVEL_COM_EXAMPLE_TRAINING=DEBUG
      - LOGGING_LEVEL_ORG_SPRINGFRAMEWORK=DEBUG
      - JWT_SECRET=dev-secret-key-for-local-development-only

  db:
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=trainingdb
    volumes:
      - postgres-dev-data:/var/lib/postgresql/data

volumes:
  postgres-dev-data:
    name: training-postgres-dev-data
```

### Production Configuration (`docker-compose.prod.yml`)

```yaml
services:
  app:
    build:
      context: .
      args:
        - SPRING_PROFILES_ACTIVE=prod
    image: ${DOCKER_REGISTRY:-localhost}/training-app:${APP_VERSION:-latest}
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/${DB_NAME:-trainingdb}
      - SPRING_DATASOURCE_USERNAME=${DB_USERNAME:-postgres}
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD:-postgres}
      - JWT_SECRET=${JWT_SECRET}
      - LOGGING_LEVEL_COM_EXAMPLE_TRAINING=INFO
      - LOGGING_LEVEL_ORG_SPRINGFRAMEWORK=INFO
      - CORS_ALLOWED_ORIGINS=${CORS_ALLOWED_ORIGINS:-https://example.com}
    restart: always
    depends_on:
      - db
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
```

## Docker Commands

### Building the Docker Image

```bash
# Build with default configuration
docker build -t training-app .

# Build with specific arguments
docker build --build-arg SPRING_PROFILES_ACTIVE=prod -t training-app:prod .
```

### Running the Docker Container

```bash
# Run the container
docker run -p 8080:8080 training-app

# Run with environment variables
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e JWT_SECRET=your-secret \
  training-app
```

### Managing Docker Compose

```bash
# Start services
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f

# Rebuild and restart services
docker-compose up -d --build
```

### Managing Volumes

```bash
# List volumes
docker volume ls

# Inspect a volume
docker volume inspect training-postgres-dev-data

# Remove a volume (will delete data!)
docker volume rm training-postgres-dev-data
```

## Best Practices

1. **Use multi-stage builds** to keep images small
2. **Leverage Docker cache** for faster builds
3. **Use environment variables** for configuration
4. **Set resource limits** in production
5. **Use named volumes** for persistent data
6. **Tag images** with meaningful versions
7. **Use health checks** to ensure services are ready
8. **Keep sensitive data out of images** using environment variables or secrets
