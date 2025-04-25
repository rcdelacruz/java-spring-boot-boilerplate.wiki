# Database Management

This page explains how database management is handled in the Spring Boot Training Boilerplate.

## Database Overview

The application uses PostgreSQL as its primary database and Flyway for database migrations. This combination provides a robust, relational database with version-controlled schema changes.

## Database Configuration

### PostgreSQL Configuration

The database connection is configured in the application properties files:

**Base Configuration (`application.yml`):**
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/trainingdb
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
  
  jpa:
    database-platform: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true
        jdbc.batch_size: 20
```

**Development Configuration (`application-dev.yml`):**
```yaml
spring:
  datasource:
    url: jdbc:postgresql://db:5432/trainingdb
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}
  
  jpa:
    properties:
      hibernate:
        format_sql: true
        show_sql: true
```

**Production Configuration (`application-prod.yml`):**
```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:trainingdb}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 10
  
  jpa:
    properties:
      hibernate:
        format_sql: false
```

### Connection Pooling

The application uses HikariCP for connection pooling, which is the default in Spring Boot. Key configuration parameters:

- **maximum-pool-size**: Maximum number of connections in the pool
- **minimum-idle**: Minimum number of idle connections maintained in the pool

## Database Migrations with Flyway

Flyway is used for database migrations, providing version control for the database schema.

### Flyway Configuration

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
```

### Migration Files

Migration files are stored in `src/main/resources/db/migration` and follow the naming convention:

```
V{version}__{description}.sql
```

For example:
- `V1__create_initial_schema.sql`
- `V2__add_user_roles.sql`

### Initial Schema Migration

The initial schema migration creates the basic database structure:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    enabled BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_roles (
    user_id BIGINT NOT NULL,
    role VARCHAR(50) NOT NULL,
    PRIMARY KEY (user_id, role),
    CONSTRAINT fk_user_roles_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
);
```

### Default Data Migration

The second migration adds a default admin user:

```sql
-- Insert admin user
INSERT INTO users (username, email, password, first_name, last_name, enabled)
VALUES ('admin', 'admin@example.com', '$2a$10$yRxRc5XMKzozH.q55fZV.uujo6k4r/J5l.jQ.xXhhJ.zXnRkZ3BQi', 'Admin', 'User', true);

-- Insert roles for admin user
INSERT INTO user_roles (user_id, role)
VALUES (1, 'ADMIN'), (1, 'USER');

-- Note: The password is 'password' encoded with BCrypt
```

## JPA Entity Mapping

The application uses JPA for object-relational mapping. The main entity is the `User` class:

```java
@Entity
@Table(name = "users")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true, length = 50)
    private String username;
    
    @Column(nullable = false, unique = true)
    private String email;
    
    @Column(nullable = false)
    private String password;
    
    @Column(name = "first_name")
    private String firstName;
    
    @Column(name = "last_name")
    private String lastName;
    
    @Column(nullable = false)
    private boolean enabled = true;
    
    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(name = "user_roles", joinColumns = @JoinColumn(name = "user_id"))
    @Column(name = "role")
    private Set<String> roles = new HashSet<>();
    
    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;
    
    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
}
```

## Data Access Layer

The data access layer is implemented using Spring Data JPA repositories:

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    boolean existsByUsername(String username);
    boolean existsByEmail(String email);
}
```

## Database in Different Environments

### Development Environment

In development, the database is:
- Running in a Docker container
- Accessible at `db:5432` (Docker service name)
- Using a named volume for data persistence
- Initialized with Flyway migrations
- Showing SQL statements for debugging

### Production Environment

In production, the database is:
- Configured with environment variables
- Using larger connection pool
- Not showing SQL statements
- Using a separate named volume for production data

### Local Development Environment

For local development without Docker:
- Database runs on localhost
- Hibernate can create/update schema automatically
- SQL logging is enabled

### Test Environment

For testing:
- H2 in-memory database is used
- Flyway migrations are disabled
- Hibernate creates schema automatically

## Database Operations

### Creating a New Migration

To create a new migration:

1. Create a new SQL file in `src/main/resources/db/migration`
2. Name it following the convention: `V{next_version}__{description}.sql`
3. Write the SQL statements for the migration
4. Run the application to apply the migration

### Accessing the Database

When running with Docker Compose:

```bash
# Connect to the database container
docker-compose exec db psql -U postgres -d trainingdb

# Run SQL commands
trainingdb=# SELECT * FROM users;
```

## Best Practices

1. **Always use migrations** for schema changes
2. **Never modify existing migrations** after they've been applied
3. **Use environment variables** for database credentials
4. **Set appropriate connection pool sizes** based on environment
5. **Include indexes** for frequently queried columns
6. **Use transactions** for complex operations
7. **Validate entities against schema** in production
8. **Backup data** regularly in production environments
