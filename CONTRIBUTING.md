# Contributing to Review System

First off, thank you for considering contributing to Review System! It's people like you that make this project better for everyone.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Process](#development-process)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Testing Requirements](#testing-requirements)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Enhancements](#suggesting-enhancements)

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples** (code snippets, configurations)
- **Describe the behavior you observed and what you expected**
- **Include screenshots** if applicable
- **Note your environment** (OS, Java version, database version)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description** of the proposed functionality
- **Explain why this enhancement would be useful**
- **Include examples** of how it would work
- **List any alternatives** you've considered

### Pull Requests

We actively welcome your pull requests:

1. Fork the repo and create your branch from `main`
2. If you've added code that should be tested, add tests
3. If you've changed APIs, update the documentation
4. Ensure the test suite passes
5. Make sure your code follows the coding standards
6. Issue the pull request

## Development Process

### Setting Up Development Environment

1. **Fork and clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Review_System_Spring_boot.git
   cd Review_System_Spring_boot
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Set up the database**
   - Follow instructions in README.md
   - Use a separate database for development

4. **Install dependencies**
   ```bash
   mvn clean install
   ```

5. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

### Development Workflow

1. **Create a feature branch**
   ```bash
   git checkout -b feature/add-new-feature
   ```

2. **Make your changes**
   - Write clean, readable code
   - Follow coding standards
   - Add/update tests
   - Update documentation

3. **Test your changes**
   ```bash
   mvn test
   mvn verify
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/add-new-feature
   ```

6. **Create a Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Select your branch
   - Fill in the PR template

## Coding Standards

### Java Code Style

- Follow [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- Use meaningful variable and method names
- Keep methods small and focused (single responsibility)
- Add JavaDoc comments for public APIs
- Use proper exception handling

### Code Formatting

```java
// Good - Proper formatting
public class ReviewService {
    private final ReviewRepository reviewRepository;
    
    public ReviewService(ReviewRepository reviewRepository) {
        this.reviewRepository = reviewRepository;
    }
    
    /**
     * Creates a new review for a product.
     *
     * @param reviewDto the review data
     * @return the created review
     * @throws ValidationException if the review data is invalid
     */
    public Review createReview(ReviewDto reviewDto) {
        validateReview(reviewDto);
        Review review = mapToEntity(reviewDto);
        return reviewRepository.save(review);
    }
}
```

### Naming Conventions

- **Classes**: PascalCase (e.g., `ReviewController`, `UserService`)
- **Methods**: camelCase (e.g., `createReview`, `findById`)
- **Variables**: camelCase (e.g., `reviewList`, `userId`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_RATING`, `DEFAULT_PAGE_SIZE`)
- **Packages**: lowercase (e.g., `com.reviewsystem.service`)

### Best Practices

1. **Don't repeat yourself (DRY)**
   - Extract common logic into utility methods
   - Use inheritance and composition appropriately

2. **Keep it simple (KISS)**
   - Avoid over-engineering
   - Write straightforward code

3. **SOLID Principles**
   - Single Responsibility Principle
   - Open/Closed Principle
   - Liskov Substitution Principle
   - Interface Segregation Principle
   - Dependency Inversion Principle

4. **Use dependency injection**
   - Constructor injection preferred
   - Avoid field injection

5. **Handle exceptions properly**
   - Use custom exceptions
   - Provide meaningful error messages
   - Log errors appropriately

## Commit Guidelines

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: Performance improvement
- `test`: Adding or updating tests
- `chore`: Changes to build process or auxiliary tools

### Examples

```
feat(review): add rating validation

Add validation to ensure rating is between 1 and 5.
Throws ValidationException if invalid.

Closes #123
```

```
fix(auth): resolve JWT token expiration issue

Fixed bug where tokens were expiring immediately instead
of after configured timeout period.

Fixes #456
```

```
docs(api): update API documentation for review endpoints

Added examples for pagination and filtering parameters.
```

## Pull Request Process

### Before Submitting

- [ ] Code follows the project's coding standards
- [ ] All tests pass (`mvn test`)
- [ ] New tests added for new functionality
- [ ] Documentation updated (README, API docs, JavaDoc)
- [ ] No merge conflicts with main branch
- [ ] Commit messages follow convention
- [ ] Branch is up to date with main

### PR Description Template

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## How Has This Been Tested?
Describe the tests you ran and how to reproduce them

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code where necessary
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix/feature works
- [ ] New and existing unit tests pass locally
- [ ] Any dependent changes have been merged

## Related Issues
Closes #(issue number)
```

### Review Process

1. At least one maintainer must review and approve the PR
2. All CI checks must pass
3. Code coverage should not decrease
4. No merge conflicts
5. Documentation must be updated if needed

### After Approval

- Maintainers will merge your PR
- Your contribution will be included in the next release
- You'll be added to the contributors list

## Testing Requirements

### Unit Tests

- Write unit tests for all business logic
- Use JUnit 5 for testing
- Use Mockito for mocking dependencies
- Aim for at least 80% code coverage

Example:
```java
@Test
void createReview_ValidInput_ReturnsCreatedReview() {
    // Arrange
    ReviewDto reviewDto = new ReviewDto("Great product", "Excellent!", 5, 123);
    when(reviewRepository.save(any())).thenReturn(mockReview);
    
    // Act
    Review result = reviewService.createReview(reviewDto);
    
    // Assert
    assertNotNull(result);
    assertEquals(5, result.getRating());
    verify(reviewRepository).save(any());
}
```

### Integration Tests

- Test API endpoints end-to-end
- Use `@SpringBootTest` and `MockMvc`
- Test database interactions
- Test security configurations

Example:
```java
@SpringBootTest
@AutoConfigureMockMvc
class ReviewControllerIntegrationTest {
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void createReview_AuthenticatedUser_Returns201() throws Exception {
        mockMvc.perform(post("/api/reviews")
                .contentType(MediaType.APPLICATION_JSON)
                .header("Authorization", "Bearer " + token)
                .content(reviewJson))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.rating").value(5));
    }
}
```

### Running Tests

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=ReviewServiceTest

# Run integration tests
mvn verify

# Generate coverage report
mvn jacoco:report
```

## Documentation

### Code Documentation

- Add JavaDoc for all public classes and methods
- Include parameter descriptions and return values
- Document exceptions that may be thrown
- Add examples where helpful

### API Documentation

- Update OpenAPI/Swagger annotations
- Keep API_DOCUMENTATION.md in sync with code
- Include request/response examples

### README Updates

- Update README.md for new features
- Add configuration examples
- Update installation steps if needed

## Questions?

Feel free to open an issue with the `question` label or reach out to the maintainers.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

---

Thank you for contributing to Review System! 🎉
