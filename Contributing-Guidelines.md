# Contributing Guidelines

This page provides guidelines for contributing to the Spring Boot Training Boilerplate project.

## How to Contribute

We welcome contributions from the community! Here's how you can contribute:

1. **Report bugs**: Submit issues for any bugs you encounter
2. **Suggest enhancements**: Submit issues for feature requests
3. **Submit pull requests**: Contribute code improvements
4. **Improve documentation**: Help us make the documentation better
5. **Share feedback**: Let us know how we can improve

## Issue Guidelines

When creating an issue, please include:

### For Bug Reports

1. Clear and descriptive title
2. Steps to reproduce the issue
3. Expected behavior
4. Actual behavior
5. Screenshots or logs (if applicable)
6. Environment information (OS, Java version, etc.)

### For Feature Requests

1. Clear and descriptive title
2. Detailed explanation of the enhancement
3. Possible implementation approaches, if you have ideas

## Pull Request Guidelines

### Getting Started

1. Fork the repository
2. Create a new branch from `develop`
3. Make your changes
4. Run the tests to ensure they still pass
5. Submit a pull request to the `develop` branch

### Pull Request Requirements

1. Update the README.md with details of any interface changes if applicable
2. Update the documentation if necessary
3. The PR should work for Java 17 or higher
4. Follow the existing code style
5. Include appropriate tests for your changes

## Development Setup

1. Clone the repository
2. Install JDK 17 or higher
3. Configure your IDE (IntelliJ IDEA recommended)
4. Run `./mvnw clean install` to build

## Branching Strategy

We follow the Git Flow branching strategy:

- **`develop`**: Default branch for development work
- **`master`**: Production branch with stable code
- **Feature branches**: Created from `develop` (e.g., `feature/add-new-endpoint`)
- **Hotfix branches**: Created from `master` (e.g., `hotfix/fix-critical-bug`)

## Commit Message Guidelines

We follow the Conventional Commits specification:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

Types:
- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code changes that neither fix bugs nor add features
- **perf**: Performance improvements
- **test**: Adding or fixing tests
- **chore**: Changes to the build process or tools

Examples:
- `feat(auth): add support for OAuth2 authentication`
- `fix(api): resolve null pointer in user controller`
- `docs(readme): update installation instructions`

## Code Style Guidelines

### Java Code Style

- Use 4 spaces for indentation
- Follow Java naming conventions
- Use meaningful names for variables, methods, and classes
- Keep methods small and focused
- Add comments for complex logic
- Use lombok annotations to reduce boilerplate

### Testing Guidelines

- Write tests for all new features and bug fixes
- Aim for high test coverage
- Follow the AAA pattern (Arrange, Act, Assert)
- Use meaningful test names that describe the behavior

## Review Process

1. All PRs require at least one review before merging
2. CI checks must pass (build, tests, code style)
3. Reviewers may request changes before approving
4. Once approved, PRs can be merged

## Getting Help

If you need help with your contribution, you can:

1. Comment on the issue you're working on
2. Reach out to the maintainers
3. Ask questions in the repository discussions

## Code of Conduct

We expect all contributors to follow our Code of Conduct:

1. Be respectful and inclusive
2. Be collaborative
3. Be constructive in feedback
4. Focus on what is best for the community

## License

By contributing to this project, you agree that your contributions will be licensed under the project's license.
