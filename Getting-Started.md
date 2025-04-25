# Getting Started

This guide will help you set up and run the Spring Boot Training Boilerplate on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK) 17** or higher
- **Maven 3.6+** for building the project
- **Docker** and **Docker Compose** for containerization
- **Git** for version control
- **PostgreSQL** (if running without Docker)
- An IDE such as **IntelliJ IDEA** or **Eclipse** (recommended but optional)

## Clone the Repository

```bash
git clone https://github.com/yourusername/java-spring-boot-boilerplate.git
cd java-spring-boot-boilerplate
```

## Running the Application

### Option 1: Using Docker Compose (Recommended)

The easiest way to get started is using Docker Compose, which will set up both the application and the PostgreSQL database:

```bash
# Start the application with the default configuration
docker-compose up -d

# Or start with the development configuration
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

### Option 2: Using Maven

If you prefer to run the application directly with Maven:

1. Make sure you have PostgreSQL running locally with a database named `trainingdb`
2. Run the application:

```bash
# Run with the local profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

## Verifying the Setup

Once the application is running, you can verify it's working correctly by:

1. Accessing the Swagger UI at: http://localhost:8080/swagger-ui.html
2. Checking the application health at: http://localhost:8080/actuator/health
3. Viewing the environment information at: http://localhost:8080/api/v1/environment

## Default Credentials

The application comes with a default admin user that you can use to log in:

- **Username**: admin
- **Password**: password
- **Roles**: ADMIN, USER

You can use these credentials to authenticate via the `/api/v1/auth/login` endpoint.

## First API Call

Let's make a simple API call to verify everything is working:

```bash
# Get environment information (no authentication required)
curl http://localhost:8080/api/v1/environment

# Login with the default admin user
curl -X POST "http://localhost:8080/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password"}'
```

The login response will include a JWT token that you can use for authenticated requests:

```bash
# Get current user information (authenticated request)
curl -X GET "http://localhost:8080/api/v1/users/me" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Next Steps

Now that you have the application running, you can:

- Explore the [API Documentation](API-Documentation) to understand available endpoints
- Learn about the [Project Structure](Project-Structure) to understand the codebase
- Configure different [Environments](Environment-Configuration) for development and production
- Set up [CI/CD](CI-CD-Pipeline) for automated testing and deployment
