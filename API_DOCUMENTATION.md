# API Documentation

## Overview
The Employee Management API is a RESTful web service built with Spring Boot for managing employee data. It provides endpoints for creating, retrieving, updating, and deleting employee records.

## Base URL
```
http://localhost:8080/api/employees
```

## Authentication
Currently, this API does not require authentication. (This is for learning purposes. In production, implement JWT or OAuth2)

---

## Endpoints

### 1. Create Employee
Creates a new employee record in the database.

**Method:** `POST`  
**Endpoint:** `/api/employees`  
**Content-Type:** `application/json`

**Request Body:**
```json
{
  "name": "string (required, max 100 chars)",
  "email": "string (required, unique, valid email)",
  "department": "string (required)",
  "salary": "number (required, positive value)",
  "address": "string (optional, max 500 chars)",
  "phoneNumber": "string (required)",
  "position": "string (required)"
}
```

**Example Request:**
```bash
curl -X POST http://localhost:8080/api/employees \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice Johnson",
    "email": "alice@company.com",
    "department": "Finance",
    "salary": 55000,
    "address": "789 Pine Rd, Chicago",
    "phoneNumber": "5551234567",
    "position": "Financial Analyst"
  }'
```

**Success Response (201 Created):**
```json
{
  "id": 1,
  "name": "Alice Johnson",
  "email": "alice@company.com",
  "department": "Finance",
  "salary": 55000.0,
  "address": "789 Pine Rd, Chicago",
  "phoneNumber": "5551234567",
  "position": "Financial Analyst"
}
```

**Error Response (400 Bad Request):**
```json
{
  "error": "Email already exists: alice@company.com"
}
```

---

### 2. Get All Employees
Retrieves a list of all employees.

**Method:** `GET`  
**Endpoint:** `/api/employees`

**Example Request:**
```bash
curl http://localhost:8080/api/employees
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@company.com",
    "department": "IT",
    "salary": 50000.0,
    "address": "123 Main St, New York",
    "phoneNumber": "5559876543",
    "position": "Software Engineer"
  },
  {
    "id": 2,
    "name": "Jane Smith",
    "email": "jane@company.com",
    "department": "HR",
    "salary": 45000.0,
    "address": "456 Oak Ave, Boston",
    "phoneNumber": "5559876544",
    "position": "HR Manager"
  }
]
```

---

### 3. Get Employee by ID
Retrieves a specific employee by their ID.

**Method:** `GET`  
**Endpoint:** `/api/employees/{id}`

**Path Parameters:**
- `id` (long): The employee ID

**Example Request:**
```bash
curl http://localhost:8080/api/employees/1
```

**Success Response (200 OK):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@company.com",
  "department": "IT",
  "salary": 50000.0,
  "address": "123 Main St, New York",
  "phoneNumber": "5559876543",
  "position": "Software Engineer"
}
```

**Error Response (404 Not Found):**
```json
(empty response body)
```

---

### 4. Get Employee by Email
Retrieves a specific employee by their email address.

**Method:** `GET`  
**Endpoint:** `/api/employees/email/{email}`

**Path Parameters:**
- `email` (string): The employee's email address

**Example Request:**
```bash
curl http://localhost:8080/api/employees/email/john@company.com
```

**Success Response (200 OK):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@company.com",
  "department": "IT",
  "salary": 50000.0,
  "address": "123 Main St, New York",
  "phoneNumber": "5559876543",
  "position": "Software Engineer"
}
```

---

### 5. Get Employees by Department
Retrieves all employees in a specific department.

**Method:** `GET`  
**Endpoint:** `/api/employees/department/{department}`

**Path Parameters:**
- `department` (string): The department name

**Example Request:**
```bash
curl http://localhost:8080/api/employees/department/IT
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@company.com",
    "department": "IT",
    "salary": 50000.0,
    "address": "123 Main St, New York",
    "phoneNumber": "5559876543",
    "position": "Software Engineer"
  },
  {
    "id": 4,
    "name": "Sarah Williams",
    "email": "sarah@company.com",
    "department": "IT",
    "salary": 52000.0,
    "address": "321 Elm St, Dallas",
    "phoneNumber": "5559876546",
    "position": "Senior Developer"
  }
]
```

---

### 6. Get Employees by Position
Retrieves all employees with a specific position.

**Method:** `GET`  
**Endpoint:** `/api/employees/position/{position}`

**Path Parameters:**
- `position` (string): The job position

**Example Request:**
```bash
curl http://localhost:8080/api/employees/position/Software%20Engineer
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@company.com",
    "department": "IT",
    "salary": 50000.0,
    "address": "123 Main St, New York",
    "phoneNumber": "5559876543",
    "position": "Software Engineer"
  }
]
```

---

### 7. Update Employee
Updates an existing employee's information.

**Method:** `PUT`  
**Endpoint:** `/api/employees/{id}`  
**Content-Type:** `application/json`

**Path Parameters:**
- `id` (long): The employee ID

**Request Body:**
```json
{
  "name": "string",
  "email": "string",
  "department": "string",
  "salary": "number",
  "address": "string",
  "phoneNumber": "string",
  "position": "string"
}
```

**Example Request:**
```bash
curl -X PUT http://localhost:8080/api/employees/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe Updated",
    "email": "john.updated@company.com",
    "department": "IT",
    "salary": 60000,
    "address": "123 Updated St, New York",
    "phoneNumber": "5559876543",
    "position": "Senior Software Engineer"
  }'
```

**Success Response (200 OK):**
```json
{
  "id": 1,
  "name": "John Doe Updated",
  "email": "john.updated@company.com",
  "department": "IT",
  "salary": 60000.0,
  "address": "123 Updated St, New York",
  "phoneNumber": "5559876543",
  "position": "Senior Software Engineer"
}
```

**Error Response (404 Not Found):**
```json
(empty response body)
```

---

### 8. Delete Employee
Deletes an employee record from the database.

**Method:** `DELETE`  
**Endpoint:** `/api/employees/{id}`

**Path Parameters:**
- `id` (long): The employee ID

**Example Request:**
```bash
curl -X DELETE http://localhost:8080/api/employees/1
```

**Success Response (200 OK):**
```json
{
  "message": "Employee deleted successfully"
}
```

**Error Response (404 Not Found):**
```json
(empty response body)
```

---

### 9. Get Employee Statistics
Retrieves the total count of employees in the system.

**Method:** `GET`  
**Endpoint:** `/api/employees/stats/count`

**Example Request:**
```bash
curl http://localhost:8080/api/employees/stats/count
```

**Response (200 OK):**
```json
{
  "totalEmployees": 5
}
```

---

## Response Status Codes

| Code | Status | Meaning |
|------|--------|---------|
| 200 | OK | Request successful, resource retrieved or updated |
| 201 | Created | New resource created successfully |
| 204 | No Content | Request successful but no content to return |
| 400 | Bad Request | Invalid request data or duplicate email |
| 404 | Not Found | Resource not found |
| 500 | Internal Server Error | Server error |

---

## Field Validation

| Field | Type | Requirements |
|-------|------|--------------|
| `id` | Long | Auto-generated, read-only |
| `name` | String | Required, max 100 characters |
| `email` | String | Required, unique, valid email format |
| `department` | String | Required |
| `salary` | Double | Required, must be positive |
| `address` | String | Optional, max 500 characters |
| `phoneNumber` | String | Required |
| `position` | String | Required |

---

## Error Handling

### Duplicate Email Error
```json
{
  "error": "Email already exists: email@example.com"
}
```

### Invalid Request Body
```json
{
  "error": "Invalid JSON or missing required fields"
}
```

### Employee Not Found
```
HTTP 404 Not Found
(empty body)
```

---

## Rate Limiting
Currently, there is no rate limiting. (To be implemented in production)

---

## CORS
Cross-Origin Resource Sharing (CORS) is enabled for all origins (`*`).

---

## Version
- API Version: 1.0.0
- Spring Boot Version: 3.2.0
- Java Version: 17

---

## Support
For issues or questions, please refer to the README.md file or open an issue on GitHub.
