# CI/CD Pipeline

This page explains the Continuous Integration and Continuous Deployment (CI/CD) pipeline implemented in the Spring Boot Training Boilerplate.

## CI/CD Overview

The project uses GitHub Actions for CI/CD, automating the build, test, and deployment processes. This ensures code quality and simplifies the release process.

## GitHub Actions Workflows

The project includes multiple GitHub Actions workflows for different branches:

### Development Workflow (`.github/workflows/dev-ci.yml`)

Triggered on:
- Push to the `develop` branch
- Pull requests to the `develop` branch

```yaml
name: Development CI

on:
  push:
    branches: [ develop ]
  pull_request:
    branches: [ develop ]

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

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Build Docker image
      run: docker compose -f docker-compose.yml -f docker-compose.dev.yml build

    - name: Save test results
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: test-results
        path: target/surefire-reports/

    - name: Save build artifact
      uses: actions/upload-artifact@v4
      with:
        name: app-jar
        path: target/*.jar
```

### Production Workflow (`.github/workflows/prod-ci.yml`)

Triggered on:
- Push to the `master` branch
- Pull requests to the `master` branch

```yaml
name: Production CI

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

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

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Build Docker image
      run: docker compose -f docker-compose.yml -f docker-compose.prod.yml build
      env:
        SPRING_PROFILES_ACTIVE: prod
        APP_VERSION: ${{ github.sha }}

    - name: Save test results
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: test-results
        path: target/surefire-reports/
```

## CI/CD Pipeline Steps

The CI/CD pipeline includes the following steps:

### 1. Build

The application is built using Maven:

```bash
mvn clean package
```

This compiles the code, runs unit tests, and packages the application as a JAR file.

### 2. Test

Unit tests are run to verify individual components:

```bash
mvn test
```

### 3. Integration Test

Integration tests are run to verify component interactions:

```bash
mvn verify -P integration-test
```

### 4. Docker Build

A Docker image is built for the application:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml build
```

For production:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml build
```

### 5. Artifact Storage

Test results and build artifacts are saved for later inspection:

```yaml
- name: Save test results
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: test-results
    path: target/surefire-reports/

- name: Save build artifact
  uses: actions/upload-artifact@v4
  with:
    name: app-jar
    path: target/*.jar
```

## Extending the Pipeline

The current pipeline can be extended to include deployment steps:

### Development Deployment

```yaml
- name: Deploy to Development
  if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
  run: |
    # Deploy commands here
    echo "Deploying to development environment"
```

### Production Deployment

```yaml
- name: Deploy to Production
  if: github.event_name == 'push' && github.ref == 'refs/heads/master'
  run: |
    # Deploy commands here
    echo "Deploying to production environment"
```

## Branching Strategy

The CI/CD pipeline is designed to work with the following branching strategy:

- **`develop`**: Default branch for development work. All feature branches are created from and merged back into this branch.
- **`master`**: Production branch that contains stable, release-ready code.
- **Feature branches**: Created from `develop` for new features or changes (e.g., `feature/add-new-endpoint`).
- **Hotfix branches**: Created from `master` for urgent fixes to production (e.g., `hotfix/fix-critical-bug`).

## Development Workflow

1. Create a feature branch from `develop`:
   ```bash
   git checkout develop
   git pull
   git checkout -b feature/your-feature-name
   ```

2. Make changes, commit, and push to the feature branch:
   ```bash
   git add .
   git commit -m "Implement feature X"
   git push -u origin feature/your-feature-name
   ```

3. Create a Pull Request (PR) from your feature branch to `develop`.

4. After review and approval, merge the PR into `develop`.

5. When ready for release, create a PR from `develop` to `master`.

6. After testing and approval, merge the PR into `master` for production deployment.

## CI/CD Best Practices

1. **Keep the pipeline fast**: Optimize build and test steps
2. **Fail fast**: Run critical tests early in the pipeline
3. **Automate everything**: Minimize manual steps
4. **Use caching**: Speed up builds by caching dependencies
5. **Secure secrets**: Use GitHub Secrets for sensitive information
6. **Test in production-like environments**: Use the same Docker images
7. **Version artifacts**: Tag Docker images with meaningful versions
8. **Monitor pipeline health**: Track build times and failure rates
9. **Implement quality gates**: Enforce code coverage and static analysis
10. **Practice continuous deployment**: Automate releases to production
