# API Documentation

## Overview

This document provides detailed information about the Review System REST API endpoints, request/response formats, authentication, and error handling.

## Base URL

```
http://localhost:8080/api
```

## Authentication

The API uses JWT (JSON Web Token) for authentication. Most endpoints require a valid JWT token in the Authorization header.

### Getting a Token

1. Register a new user or login with existing credentials
2. Use the returned JWT token in subsequent requests

### Using the Token

Include the token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

## API Endpoints

### 1. Authentication & Authorization

#### Register User

**Endpoint:** `POST /api/auth/register`

**Description:** Register a new user account

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "johndoe@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "username": "johndoe",
  "email": "johndoe@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "role": "USER",
  "createdAt": "2025-11-07T15:43:00Z"
}
```

**Error Responses:**
- `400 Bad Request` - Invalid input data
- `409 Conflict` - Username or email already exists

---

#### Login

**Endpoint:** `POST /api/auth/login`

**Description:** Authenticate user and receive JWT token

**Request Body:**
```json
{
  "username": "johndoe",
  "password": "SecurePass123!"
}
```

**Response:** `200 OK`
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400,
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "johndoe@example.com",
    "role": "USER"
  }
}
```

**Error Responses:**
- `401 Unauthorized` - Invalid credentials

---

#### Logout

**Endpoint:** `POST /api/auth/logout`

**Description:** Logout current user (invalidate token)

**Headers:**
```
Authorization: Bearer <token>
```

**Response:** `200 OK`
```json
{
  "message": "Successfully logged out"
}
```

---

### 2. Review Management

#### Get All Reviews

**Endpoint:** `GET /api/reviews`

**Description:** Retrieve all reviews with pagination and filtering

**Query Parameters:**
- `page` (optional, default: 0) - Page number
- `size` (optional, default: 10) - Page size
- `sort` (optional, default: createdAt,desc) - Sort field and direction
- `rating` (optional) - Filter by rating (1-5)
- `userId` (optional) - Filter by user ID
- `search` (optional) - Search in title and content

**Example Request:**
```
GET /api/reviews?page=0&size=10&sort=rating,desc&rating=5
```

**Response:** `200 OK`
```json
{
  "content": [
    {
      "id": 1,
      "title": "Excellent Product!",
      "content": "This product exceeded my expectations...",
      "rating": 5,
      "productId": 123,
      "userId": 1,
      "userName": "johndoe",
      "createdAt": "2025-11-07T15:43:00Z",
      "updatedAt": "2025-11-07T15:43:00Z"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10,
    "sort": {
      "sorted": true,
      "unsorted": false
    }
  },
  "totalElements": 50,
  "totalPages": 5,
  "last": false,
  "first": true
}
```

---

#### Get Review by ID

**Endpoint:** `GET /api/reviews/{id}`

**Description:** Retrieve a specific review by ID

**Path Parameters:**
- `id` - Review ID

**Response:** `200 OK`
```json
{
  "id": 1,
  "title": "Excellent Product!",
  "content": "This product exceeded my expectations...",
  "rating": 5,
  "productId": 123,
  "userId": 1,
  "userName": "johndoe",
  "createdAt": "2025-11-07T15:43:00Z",
  "updatedAt": "2025-11-07T15:43:00Z"
}
```

**Error Responses:**
- `404 Not Found` - Review not found

---

#### Create Review

**Endpoint:** `POST /api/reviews`

**Description:** Create a new review (requires authentication)

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Great Product",
  "content": "I really enjoyed using this product. It works perfectly!",
  "rating": 5,
  "productId": 123
}
```

**Validation Rules:**
- `title`: Required, 5-100 characters
- `content`: Required, 10-1000 characters
- `rating`: Required, integer between 1-5
- `productId`: Required, valid product ID

**Response:** `201 Created`
```json
{
  "id": 1,
  "title": "Great Product",
  "content": "I really enjoyed using this product. It works perfectly!",
  "rating": 5,
  "productId": 123,
  "userId": 1,
  "userName": "johndoe",
  "createdAt": "2025-11-07T15:43:00Z",
  "updatedAt": "2025-11-07T15:43:00Z"
}
```

**Error Responses:**
- `400 Bad Request` - Invalid input data
- `401 Unauthorized` - Missing or invalid token

---

#### Update Review

**Endpoint:** `PUT /api/reviews/{id}`

**Description:** Update an existing review (requires authentication and ownership)

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Path Parameters:**
- `id` - Review ID

**Request Body:**
```json
{
  "title": "Updated Title",
  "content": "Updated content with more details...",
  "rating": 4
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "title": "Updated Title",
  "content": "Updated content with more details...",
  "rating": 4,
  "productId": 123,
  "userId": 1,
  "userName": "johndoe",
  "createdAt": "2025-11-07T15:43:00Z",
  "updatedAt": "2025-11-07T16:00:00Z"
}
```

**Error Responses:**
- `400 Bad Request` - Invalid input data
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - User doesn't own this review
- `404 Not Found` - Review not found

---

#### Delete Review

**Endpoint:** `DELETE /api/reviews/{id}`

**Description:** Delete a review (requires authentication and ownership or admin role)

**Headers:**
```
Authorization: Bearer <token>
```

**Path Parameters:**
- `id` - Review ID

**Response:** `204 No Content`

**Error Responses:**
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - User doesn't have permission
- `404 Not Found` - Review not found

---

### 3. User Management

#### Get Current User Profile

**Endpoint:** `GET /api/users/me`

**Description:** Get the authenticated user's profile

**Headers:**
```
Authorization: Bearer <token>
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "username": "johndoe",
  "email": "johndoe@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "role": "USER",
  "createdAt": "2025-11-07T15:43:00Z",
  "reviewCount": 5
}
```

---

#### Update User Profile

**Endpoint:** `PUT /api/users/me`

**Description:** Update the authenticated user's profile

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "newemail@example.com",
  "firstName": "John",
  "lastName": "Smith"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "username": "johndoe",
  "email": "newemail@example.com",
  "firstName": "John",
  "lastName": "Smith",
  "role": "USER",
  "updatedAt": "2025-11-07T16:00:00Z"
}
```

---

#### Get User's Reviews

**Endpoint:** `GET /api/users/{id}/reviews`

**Description:** Get all reviews by a specific user

**Path Parameters:**
- `id` - User ID

**Query Parameters:**
- `page` (optional, default: 0) - Page number
- `size` (optional, default: 10) - Page size

**Response:** `200 OK`
```json
{
  "content": [
    {
      "id": 1,
      "title": "Great Product",
      "rating": 5,
      "productId": 123,
      "createdAt": "2025-11-07T15:43:00Z"
    }
  ],
  "totalElements": 5,
  "totalPages": 1
}
```

---

## Error Handling

### Error Response Format

All errors follow a consistent format:

```json
{
  "timestamp": "2025-11-07T15:43:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed for field 'rating': must be between 1 and 5",
  "path": "/api/reviews"
}
```

### HTTP Status Codes

- `200 OK` - Request succeeded
- `201 Created` - Resource created successfully
- `204 No Content` - Request succeeded with no response body
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Missing or invalid authentication
- `403 Forbidden` - Authenticated but not authorized
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource conflict (e.g., duplicate)
- `500 Internal Server Error` - Server error

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Authenticated users**: 100 requests per minute
- **Unauthenticated users**: 20 requests per minute

Rate limit headers are included in responses:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1699372800
```

## Pagination

List endpoints support pagination with the following parameters:

- `page`: Page number (0-indexed)
- `size`: Number of items per page (max 100)
- `sort`: Sort field and direction (e.g., `createdAt,desc`)

## Versioning

The API version is included in the base URL. Current version: `v1`

Future versions will be available at `/api/v2`, `/api/v3`, etc.

## CORS

The API supports CORS for browser-based clients. Allowed origins can be configured in the application properties.

## Webhooks

*Coming soon* - Webhook support for real-time notifications of review events.

## SDK Support

*Coming soon* - Official SDKs for:
- JavaScript/TypeScript
- Python
- Java
- PHP

---

For questions or issues, please contact the development team or open an issue on GitHub.
