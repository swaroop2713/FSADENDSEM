# Employee Management API

A simple REST API built with **Spring Boot** for managing employee data. This project demonstrates how to create a REST API with:
- `@RestController` annotation
- `@PostMapping` for creating resources
- `@GetMapping` for retrieving resources
- Database integration with JPA/Hibernate
- CRUD operations

## 🎯 Features

✅ Create employees (POST)  
✅ Retrieve all employees (GET)  
✅ Retrieve employee by ID (GET)  
✅ Search employees by email, department, and position  
✅ Update employee details (PUT)  
✅ Delete employees (DELETE)  
✅ Employee count statistics  
✅ H2 in-memory database for development  
✅ MySQL support for production  

## 📋 Prerequisites

- **Java 17** or higher
- **Maven 3.6** or higher
- **IDE** (IntelliJ IDEA, VS Code, or Eclipse)
- **Postman** (for testing APIs)
- **MySQL** (optional, for production)

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/EmployeeManagementAPI.git
cd EmployeeManagementAPI
```

### 2. Build the Project
```bash
mvn clean install
```

### 3. Run the Application
```bash
mvn spring-boot:run
```

Or run directly from your IDE by right-clicking the main class and selecting **Run**.

The application will start on: **http://localhost:8080**

## 📌 Project Structure

```
EmployeeManagementAPI/
├── src/
│   ├── main/
│   │   ├── java/com/api/employee/
│   │   │   ├── EmployeeManagementApiApplication.java  (Main class)
│   │   │   ├── controller/
│   │   │   │   └── EmployeeController.java            (REST endpoints)
│   │   │   ├── entity/
│   │   │   │   └── Employee.java                       (JPA entity)
│   │   │   ├── service/
│   │   │   │   └── EmployeeService.java                (Business logic)
│   │   │   └── repository/
│   │   │       └── EmployeeRepository.java             (Database access)
│   │   └── resources/
│   │       └── application.properties                  (Configuration)
│   └── test/
│       └── java/com/api/employee/                      (Test classes)
├── pom.xml                                              (Maven configuration)
├── .gitignore                                           (Git ignore file)
└── README.md                                            (This file)
```

## 🔌 API Endpoints

### Base URL
```
http://localhost:8080/api/employees
```

---

### 1️⃣ GET All Employees
**Endpoint:** `GET /api/employees`

**Example:**
```bash
curl -X GET http://localhost:8080/api/employees
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "department": "IT",
    "salary": 50000.0,
    "address": "123 Main St",
    "phoneNumber": "9876543210",
    "position": "Software Engineer"
  },
  {
    "id": 2,
    "name": "Jane Smith",
    "email": "jane@example.com",
    "department": "HR",
    "salary": 45000.0,
    "address": "456 Oak Ave",
    "phoneNumber": "9876543211",
    "position": "HR Manager"
  }
]
```

---

### 2️⃣ GET Employee by ID
**Endpoint:** `GET /api/employees/{id}`

**Example:**
```bash
curl -X GET http://localhost:8080/api/employees/1
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "department": "IT",
  "salary": 50000.0,
  "address": "123 Main St",
  "phoneNumber": "9876543210",
  "position": "Software Engineer"
}
```

---

### 3️⃣ GET Employee by Email
**Endpoint:** `GET /api/employees/email/{email}`

**Example:**
```bash
curl -X GET http://localhost:8080/api/employees/email/john@example.com
```

---

### 4️⃣ GET Employees by Department
**Endpoint:** `GET /api/employees/department/{department}`

**Example:**
```bash
curl -X GET http://localhost:8080/api/employees/department/IT
```

---

### 5️⃣ GET Employees by Position
**Endpoint:** `GET /api/employees/position/{position}`

**Example:**
```bash
curl -X GET http://localhost:8080/api/employees/position/Software%20Engineer
```

---

### 6️⃣ POST - Create New Employee ⭐
**Endpoint:** `POST /api/employees`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "department": "Finance",
  "salary": 55000.0,
  "address": "789 Pine Rd",
  "phoneNumber": "9876543212",
  "position": "Financial Analyst"
}
```

**Example with cURL:**
```bash
curl -X POST http://localhost:8080/api/employees \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "department": "Finance",
    "salary": 55000.0,
    "address": "789 Pine Rd",
    "phoneNumber": "9876543212",
    "position": "Financial Analyst"
  }'
```

**Response (201 Created):**
```json
{
  "id": 3,
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "department": "Finance",
  "salary": 55000.0,
  "address": "789 Pine Rd",
  "phoneNumber": "9876543212",
  "position": "Financial Analyst"
}
```

---

### 7️⃣ PUT - Update Employee
**Endpoint:** `PUT /api/employees/{id}`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "John Doe Updated",
  "email": "john.updated@example.com",
  "department": "IT",
  "salary": 60000.0,
  "address": "123 Updated St",
  "phoneNumber": "9876543210",
  "position": "Senior Software Engineer"
}
```

**Example:**
```bash
curl -X PUT http://localhost:8080/api/employees/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe Updated",
    "email": "john.updated@example.com",
    "department": "IT",
    "salary": 60000.0,
    "address": "123 Updated St",
    "phoneNumber": "9876543210",
    "position": "Senior Software Engineer"
  }'
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "John Doe Updated",
  "email": "john.updated@example.com",
  "department": "IT",
  "salary": 60000.0,
  "address": "123 Updated St",
  "phoneNumber": "9876543210",
  "position": "Senior Software Engineer"
}
```

---

### 8️⃣ DELETE - Remove Employee
**Endpoint:** `DELETE /api/employees/{id}`

**Example:**
```bash
curl -X DELETE http://localhost:8080/api/employees/1
```

**Response (200 OK):**
```json
{
  "message": "Employee deleted successfully"
}
```

---

### 9️⃣ GET Employee Statistics
**Endpoint:** `GET /api/employees/stats/count`

**Example:**
```bash
curl -X GET http://localhost:8080/api/employees/stats/count
```

**Response (200 OK):**
```json
{
  "totalEmployees": 5
}
```

---

## 🧪 Testing with Postman

### Import Postman Collection
1. Open **Postman**
2. Click **File → New**
3. Create requests for each endpoint:

#### Create Employee (POST)
```
POST http://localhost:8080/api/employees
Body: raw (JSON)
{
  "name": "Test Employee",
  "email": "test@example.com",
  "department": "IT",
  "salary": 50000,
  "address": "Test Address",
  "phoneNumber": "1234567890",
  "position": "Developer"
}
```

#### Get All Employees (GET)
```
GET http://localhost:8080/api/employees
```

#### Get Employee by ID (GET)
```
GET http://localhost:8080/api/employees/1
```

#### Update Employee (PUT)
```
PUT http://localhost:8080/api/employees/1
Body: raw (JSON)
{
  "name": "Updated Name",
  "email": "updated@example.com",
  "department": "IT",
  "salary": 60000,
  "address": "Updated Address",
  "phoneNumber": "1234567890",
  "position": "Senior Developer"
}
```

#### Delete Employee (DELETE)
```
DELETE http://localhost:8080/api/employees/1
```

---

## 🔐 Key Annotations Used

| Annotation | Purpose |
|-----------|---------|
| `@SpringBootApplication` | Marks the main application class |
| `@RestController` | Combines `@Controller` + `@ResponseBody` for REST endpoints |
| `@RequestMapping` | Maps HTTP requests to controller methods |
| `@GetMapping` | Maps HTTP GET requests |
| `@PostMapping` | Maps HTTP POST requests |
| `@PutMapping` | Maps HTTP PUT requests |
| `@DeleteMapping` | Maps HTTP DELETE requests |
| `@PathVariable` | Extracts values from URL path |
| `@RequestBody` | Maps JSON request body to Java objects |
| `@Transactional` | Manages database transactions |
| `@Entity` | Marks class as JPA entity |
| `@Table` | Specifies database table name |
| `@Id` | Marks primary key |
| `@GeneratedValue` | Auto-generates ID values |
| `@Column` | Defines column properties |
| `@Repository` | Marks repository classes |
| `@Service` | Marks service classes |
| `@Autowired` | Dependency injection |

---

## 🗄️ Database

### H2 Database (Development - Default)
- **URL:** http://localhost:8080/h2-console
- **JDBC URL:** jdbc:h2:mem:testdb
- **Username:** sa
- **Password:** (leave blank)

### MySQL (Production)
To switch to MySQL:

1. **Create database:**
```sql
CREATE DATABASE employee_db;
```

2. **Update `application.properties`:**
```properties
# Comment out H2
# spring.datasource.url=jdbc:h2:mem:testdb
# spring.h2.console.enabled=true

# Uncomment MySQL
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto=update
```

3. **Restart the application**

---

## 📝 HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | OK - Request successful |
| `201` | Created - Resource created successfully |
| `204` | No Content - Successfully deleted |
| `400` | Bad Request - Invalid input data |
| `404` | Not Found - Resource not found |
| `500` | Internal Server Error |

---

## 🐛 Troubleshooting

### Issue: Port 8080 Already in Use
**Solution:** Change port in `application.properties`
```properties
server.port=8081
```

### Issue: Database Connection Error
**Solution:** 
- Ensure MySQL is running (if using MySQL)
- Check username and password in `application.properties`
- For H2, no setup needed (in-memory database)

### Issue: Build Fails
**Solution:**
```bash
mvn clean compile
mvn clean install -DskipTests
```

### Issue: Employee Email Duplicate
**Solution:** Each employee must have a unique email address

---

## 📚 Technology Stack

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Data JPA**
- **Hibernate**
- **H2 Database** (Development)
- **MySQL** (Production)
- **Maven**
- **Lombok**

---

## 📖 Learning Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [REST API Best Practices](https://restfulapi.net/)
- [JPA Documentation](https://jakarta.ee/specifications/persistence/)
- [Maven Guide](https://maven.apache.org/guides/)

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for any improvements.

---

## 📄 License

This project is open source and available under the MIT License.

---

## 👨‍💻 Author

Your Name

---

## 📧 Support

For issues or questions, please open an issue on GitHub or contact through email.

---

**Happy Coding! 🚀**
