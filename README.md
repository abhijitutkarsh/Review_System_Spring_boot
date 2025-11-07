# Review System - Spring Boot

A comprehensive review management system built with Spring Boot that allows users to create, manage, and submit reviews for various products or services.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

The Review System is a RESTful API service that enables users to:
- Submit reviews for products/services
- View and manage reviews
- Rate items on a customizable scale
- Filter and search reviews
- Manage user authentication and authorization

This system is designed to be scalable, secure, and easy to integrate with frontend applications.

## Features

- **User Management**
  - User registration and authentication
  - Role-based access control (Admin, User)
  - Profile management

- **Review Management**
  - Create, read, update, and delete reviews
  - Rating system (1-5 stars)
  - Review moderation capabilities
  - Timestamp tracking for reviews

- **Search and Filter**
  - Search reviews by keyword
  - Filter by rating, date, user
  - Sort reviews by various criteria

- **Security**
  - JWT-based authentication
  - Secure password storage with BCrypt
  - Role-based authorization
  - Input validation and sanitization

- **Data Persistence**
  - MySQL/PostgreSQL database support
  - JPA/Hibernate ORM
  - Database migration support

## Technology Stack

- **Framework**: Spring Boot 3.x
- **Language**: Java 17+
- **Database**: MySQL/PostgreSQL
- **ORM**: Spring Data JPA / Hibernate
- **Security**: Spring Security with JWT
- **Build Tool**: Maven/Gradle
- **Testing**: JUnit 5, Mockito, Spring Boot Test
- **API Documentation**: Swagger/OpenAPI
- **Logging**: SLF4J with Logback

## Prerequisites

Before you begin, ensure you have the following installed:

- Java Development Kit (JDK) 17 or higher
- Maven 3.6+ or Gradle 7+
- MySQL 8.0+ or PostgreSQL 13+
- Git
- IDE (IntelliJ IDEA, Eclipse, or VS Code recommended)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/abhijitutkarsh/Review_System_Spring_boot.git
   cd Review_System_Spring_boot
   ```

2. **Set up the database**
   
   For MySQL:
   ```sql
   CREATE DATABASE review_system;
   CREATE USER 'reviewuser'@'localhost' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON review_system.* TO 'reviewuser'@'localhost';
   FLUSH PRIVILEGES;
   ```

   For PostgreSQL:
   ```sql
   CREATE DATABASE review_system;
   CREATE USER reviewuser WITH PASSWORD 'your_password';
   GRANT ALL PRIVILEGES ON DATABASE review_system TO reviewuser;
   ```

3. **Install dependencies**
   
   Using Maven:
   ```bash
   mvn clean install
   ```
   
   Using Gradle:
   ```bash
   ./gradlew build
   ```

## Configuration

1. **Application Properties**
   
   Create or update `src/main/resources/application.properties`:
   
   ```properties
   # Server Configuration
   server.port=8080
   
   # Database Configuration
   spring.datasource.url=jdbc:mysql://localhost:3306/review_system
   spring.datasource.username=reviewuser
   spring.datasource.password=your_password
   spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
   
   # JPA Configuration
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
   
   # JWT Configuration
   jwt.secret=your_jwt_secret_key_here
   jwt.expiration=86400000
   
   # Logging
   logging.level.root=INFO
   logging.level.com.reviewsystem=DEBUG
   ```

2. **Environment Variables** (Optional)
   
   You can also use environment variables:
   ```bash
   export DB_URL=jdbc:mysql://localhost:3306/review_system
   export DB_USERNAME=reviewuser
   export DB_PASSWORD=your_password
   export JWT_SECRET=your_jwt_secret_key
   ```

## Running the Application

### Development Mode

Using Maven:
```bash
mvn spring-boot:run
```

Using Gradle:
```bash
./gradlew bootRun
```

Using Java:
```bash
java -jar target/review-system-0.0.1-SNAPSHOT.jar
```

### Production Mode

1. **Build the application**
   ```bash
   mvn clean package -DskipTests
   ```

2. **Run the JAR file**
   ```bash
   java -jar target/review-system-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
   ```

The application will start on `http://localhost:8080` by default.

## API Documentation

Once the application is running, you can access:

- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **API Docs**: `http://localhost:8080/v3/api-docs`

### Key Endpoints

#### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and receive JWT token
- `POST /api/auth/logout` - Logout user

#### Reviews
- `GET /api/reviews` - Get all reviews (with pagination)
- `GET /api/reviews/{id}` - Get a specific review
- `POST /api/reviews` - Create a new review (authenticated)
- `PUT /api/reviews/{id}` - Update a review (authenticated)
- `DELETE /api/reviews/{id}` - Delete a review (authenticated)

#### Users
- `GET /api/users/me` - Get current user profile
- `PUT /api/users/me` - Update current user profile
- `GET /api/users/{id}/reviews` - Get reviews by a specific user

For detailed API documentation, please refer to [API_DOCUMENTATION.md](./docs/API_DOCUMENTATION.md).

## Testing

### Run All Tests

Using Maven:
```bash
mvn test
```

Using Gradle:
```bash
./gradlew test
```

### Run Specific Test Class

```bash
mvn test -Dtest=ReviewServiceTest
```

### Run Integration Tests

```bash
mvn verify
```

### Test Coverage

Generate test coverage report:
```bash
mvn jacoco:report
```

The report will be available at `target/site/jacoco/index.html`.

## Project Structure

```
Review_System_Spring_boot/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── reviewsystem/
│   │   │           ├── ReviewSystemApplication.java
│   │   │           ├── config/          # Configuration classes
│   │   │           ├── controller/      # REST controllers
│   │   │           ├── dto/             # Data Transfer Objects
│   │   │           ├── entity/          # JPA entities
│   │   │           ├── exception/       # Custom exceptions
│   │   │           ├── repository/      # Data repositories
│   │   │           ├── security/        # Security configuration
│   │   │           ├── service/         # Business logic
│   │   │           └── util/            # Utility classes
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       ├── application-prod.properties
│   │       └── db/
│   │           └── migration/           # Database migration scripts
│   └── test/
│       └── java/
│           └── com/
│               └── reviewsystem/        # Test classes
├── docs/                                # Additional documentation
├── .gitignore
├── pom.xml / build.gradle               # Build configuration
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details on:

- Code of Conduct
- Development process
- How to submit pull requests
- Coding standards
- Testing requirements

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

**Project Maintainer**: Abhijit Utkarsh
- GitHub: [@abhijitutkarsh](https://github.com/abhijitutkarsh)
- Repository: [Review_System_Spring_boot](https://github.com/abhijitutkarsh/Review_System_Spring_boot)

## Acknowledgments

- Spring Boot team for the excellent framework
- All contributors who help improve this project
- Open source community for inspiration and support

## Roadmap

- [ ] Add email notification system
- [ ] Implement review analytics dashboard
- [ ] Add image upload support for reviews
- [ ] Implement review reply/comment feature
- [ ] Add internationalization (i18n) support
- [ ] Create Docker containerization
- [ ] Set up CI/CD pipeline
- [ ] Add GraphQL API support

---

For more detailed information, please check the [documentation](./docs) folder.