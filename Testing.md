# Testing

This page explains the testing approach and practices in the Spring Boot Training Boilerplate.

## Testing Overview

The application includes a comprehensive testing strategy with unit tests, integration tests, and end-to-end tests. Testing is a critical part of the development process to ensure code quality and prevent regressions.

## Test Structure

The test code is organized in the `src/test/java` directory, mirroring the main application structure:

```
src/test/java/com/example/training/
├── controller/             # Controller tests
├── repository/             # Repository tests
├── service/                # Service tests
└── TrainingApplicationTests.java  # Main application test
```

## Test Configuration

### Test Properties

The application uses a separate configuration for tests in `application-test.yml`:

```yaml
spring:
  # Use H2 in-memory database for testing
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
    username: sa
    password: 
  
  # H2 console settings (optional)
  h2:
    console:
      enabled: true
      path: /h2-console
  
  # Use create-drop for tests
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate:
      ddl-auto: create-drop
  
  # Disable flyway for tests
  flyway:
    enabled: false

# Disable security for tests
app:
  security:
    jwt:
      secret: test-secret-key-for-unit-tests
```

This configuration:
- Uses an H2 in-memory database instead of PostgreSQL
- Disables Flyway migrations
- Lets Hibernate create the schema automatically
- Uses a test-specific JWT secret

## Types of Tests

### Unit Tests

Unit tests focus on testing individual components in isolation, using mocks for dependencies.

Example unit test for the `UserService`:

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @Mock
    private PasswordEncoder passwordEncoder;

    @InjectMocks
    private UserServiceImpl userService;

    private User user;
    private UserDto userDto;

    @BeforeEach
    void setUp() {
        user = new User();
        user.setId(1L);
        user.setUsername("testuser");
        user.setEmail("test@example.com");
        user.setPassword("encoded_password");
        user.setFirstName("Test");
        user.setLastName("User");
        user.setRoles(Set.of("USER"));
        user.setEnabled(true);

        userDto = new UserDto();
        userDto.setId(1L);
        userDto.setUsername("testuser");
        userDto.setEmail("test@example.com");
        userDto.setPassword("password");
        userDto.setFirstName("Test");
        userDto.setLastName("User");
        userDto.setRoles(Set.of("USER"));
    }

    @Test
    void shouldReturnUserWhenFoundById() {
        // Arrange
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        // Act
        UserDto result = userService.getUserById(1L);

        // Assert
        assertNotNull(result);
        assertEquals(1L, result.getId());
        assertEquals("testuser", result.getUsername());
        verify(userRepository).findById(1L);
    }
}
```

### Integration Tests

Integration tests verify that different components work together correctly. They typically use:
- A real database (H2 in-memory)
- Real Spring context
- Mock external services

Example integration test:

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class UserControllerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private UserRepository userRepository;

    @BeforeEach
    void setUp() {
        userRepository.deleteAll();
    }

    @Test
    void shouldCreateUser() throws Exception {
        // Arrange
        UserDto userDto = new UserDto();
        userDto.setUsername("newuser");
        userDto.setEmail("new@example.com");
        userDto.setPassword("password");
        userDto.setFirstName("New");
        userDto.setLastName("User");
        userDto.setRoles(Set.of("USER"));

        // Act & Assert
        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(userDto)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.username").value("newuser"))
                .andExpect(jsonPath("$.email").value("new@example.com"));
    }
}
```

### End-to-End Tests

End-to-end tests verify the entire application stack, including:
- Real database
- Real application context
- Real external services (if applicable)

These tests are typically run as part of the integration test phase with a specific profile.

## Running Tests

### Running Unit Tests

```bash
./mvnw test
```

### Running Integration Tests

```bash
./mvnw verify -P integration-test
```

### Running All Tests

```bash
./mvnw verify
```

## Test Coverage

The project uses JaCoCo for test coverage reporting. To generate a coverage report:

```bash
./mvnw verify -P coverage
```

The report will be available in `target/site/jacoco/index.html`.

## CI/CD Integration

Tests are automatically run as part of the CI/CD pipeline:

```yaml
jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Set up JDK 17
      uses: actions/setup-java@v4
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: maven

    - name: Build with Maven
      run: mvn clean package

    - name: Run tests
      run: mvn test

    - name: Run integration tests
      run: mvn verify -P integration-test

    - name: Save test results
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: test-results
        path: target/surefire-reports/
```

## Testing Best Practices

1. **Write tests first** (Test-Driven Development)
2. **Test the public API** of each component
3. **Use meaningful test names** that describe the behavior being tested
4. **Follow the AAA pattern**: Arrange, Act, Assert
5. **Use appropriate test scope**:
   - Unit tests for business logic
   - Integration tests for component interactions
   - End-to-end tests for critical paths
6. **Mock external dependencies** in unit tests
7. **Use test data builders** for complex test data
8. **Clean up test data** after tests
9. **Don't test framework code** (focus on your business logic)
10. **Aim for high test coverage** but prioritize critical paths
