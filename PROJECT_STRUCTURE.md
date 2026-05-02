# Project Structure

```
EmployeeManagementAPI/
│
├── src/
│   ├── main/
│   │   ├── java/com/api/employee/
│   │   │   ├── EmployeeManagementApiApplication.java      [Main Class - Entry Point]
│   │   │   ├── controller/
│   │   │   │   └── EmployeeController.java                [REST Endpoints]
│   │   │   ├── entity/
│   │   │   │   └── Employee.java                           [JPA Entity/DB Model]
│   │   │   ├── service/
│   │   │   │   └── EmployeeService.java                    [Business Logic]
│   │   │   └── repository/
│   │   │       └── EmployeeRepository.java                 [Data Access Layer]
│   │   └── resources/
│   │       └── application.properties                      [Configuration]
│   │
│   └── test/
│       └── java/com/api/employee/
│           └── EmployeeManagementApiApplicationTests.java  [Unit Tests]
│
├── pom.xml                                                  [Maven Configuration]
├── mvnw                                                     [Maven Wrapper (Linux/Mac)]
├── mvnw.cmd                                                [Maven Wrapper (Windows)]
├── .gitignore                                              [Git Ignore Rules]
│
├── README.md                                               [Main Documentation]
├── QUICK_START.md                                          [Quick Start Guide]
├── API_DOCUMENTATION.md                                    [Detailed API Docs]
│
├── Employee-API.postman_collection.json                    [Postman Collection]
└── sample-data.sql                                         [Sample Data]
```

---

## 📁 Directory Descriptions

### `/src/main/java/com/api/employee/`
**Main source code directory**

- **EmployeeManagementApiApplication.java** - Spring Boot application main class with `@SpringBootApplication` annotation

### `/src/main/java/com/api/employee/controller/`
**REST Controller Layer**

- **EmployeeController.java** - Handles HTTP requests/responses
  - Uses `@RestController` annotation
  - Contains `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` methods
  - Maps to `/api/employees` endpoint

### `/src/main/java/com/api/employee/entity/`
**JPA Entity Classes**

- **Employee.java** - Represents the Employee database table
  - Uses `@Entity` and `@Table` annotations
  - Defines columns with `@Column` annotations
  - Auto-generated ID with `@GeneratedValue`

### `/src/main/java/com/api/employee/service/`
**Business Logic Layer**

- **EmployeeService.java** - Service layer with business logic
  - Uses `@Service` annotation
  - Contains methods for CRUD operations
  - Handles validation and error checking
  - Uses `@Transactional` for database transactions

### `/src/main/java/com/api/employee/repository/`
**Data Access Layer**

- **EmployeeRepository.java** - Repository interface
  - Extends `JpaRepository<Employee, Long>`
  - Provides database query methods
  - Custom query methods for email, department, position

### `/src/main/resources/`
**Configuration and Resources**

- **application.properties** - Spring Boot configuration
  - Server port, datasource, JPA settings
  - Database configuration (H2 or MySQL)

### `/src/test/`
**Unit Tests**

- **EmployeeManagementApiApplicationTests.java** - Test class
  - Basic application context loading test

---

## 🔑 Key Files Explained

### pom.xml
Maven project configuration file containing:
- Project dependencies (Spring Boot, JPA, H2, MySQL)
- Build plugins
- Project metadata

### application.properties
Spring Boot configuration file:
```properties
server.port=8080                          # Server runs on port 8080
spring.datasource.url=jdbc:h2:mem:testdb # H2 in-memory database
spring.jpa.hibernate.ddl-auto=create-drop # Auto create/drop tables
```

### Employee-API.postman_collection.json
Postman collection with pre-configured requests:
- POST Create Employee
- GET All Employees
- GET Employee by ID
- GET Employee by Email
- GET Employees by Department
- GET Employees by Position
- PUT Update Employee
- DELETE Employee
- GET Employee Count

### .gitignore
Standard Java/Maven project ignore rules:
- Excludes IDE files (.idea, .vscode)
- Excludes build artifacts (target, *.class)
- Excludes dependencies (.m2)
- Excludes environment files (.env)

---

## 📚 Documentation Files

| File | Purpose |
|------|---------|
| **README.md** | Main project documentation with full API details |
| **QUICK_START.md** | Step-by-step setup and testing guide |
| **API_DOCUMENTATION.md** | Comprehensive API endpoint documentation |
| **PROJECT_STRUCTURE.md** | This file - explains directory structure |

---

## 🚀 Getting Started

1. **Open in IDE**: Load the project Root folder in your IDE (IntelliJ, VS Code, Eclipse)
2. **Install Dependencies**: Run `mvn clean install` or let IDE handle it
3. **Run Application**: Right-click main class → Run or `mvn spring-boot:run`
4. **Test APIs**: Use Postman (import Employee-API.postman_collection.json)
5. **Push to GitHub**: Follow QUICK_START.md for git commands

---

## 💾 Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Java 17 |
| Framework | Spring Boot 3.2.0 |
| ORM | JPA/Hibernate |
| Database | H2 (Dev) / MySQL (Prod) |
| Build Tool | Maven |
| Testing | JUnit 5 |
| API Testing | Postman |
| Version Control | Git/GitHub |

---

## 🎯 Required Annotations Reference

| Annotation | Module | Purpose |
|-----------|--------|---------|
| `@SpringBootApplication` | Spring | Main application class |
| `@RestController` | Spring Web | REST API controller |
| `@RequestMapping` | Spring Web | Base URL mapping |
| `@GetMapping` | Spring Web | GET request handler |
| `@PostMapping` | Spring Web | POST request handler |
| `@PutMapping` | Spring Web | PUT request handler |
| `@DeleteMapping` | Spring Web | DELETE request handler |
| `@PathVariable` | Spring Web | Extract path variables |
| `@RequestBody` | Spring Web | Map JSON to objects |
| `@Entity` | JPA | Database entity class |
| `@Table` | JPA | Database table mapping |
| `@Id` | JPA | Primary key |
| `@GeneratedValue` | JPA | Auto-generate ID |
| `@Column` | JPA | Column definition |
| `@Repository` | Spring | Data access class |
| `@Service` | Spring | Business logic class |
| `@Transactional` | Spring | Database transactions |
| `@Autowired` | Spring | Dependency injection |

---

## ✅ Requirements Checklist

- ✅ Spring Boot Project created
- ✅ REST Controller implemented (`@RestController`)
- ✅ POST API to insert data (`@PostMapping`)
- ✅ GET API to retrieve data (`@GetMapping`)
- ✅ Appropriate annotations used throughout
- ✅ Database integration (H2/MySQL)
- ✅ Postman collection provided
- ✅ Comprehensive documentation
- ✅ GitHub-ready (.gitignore, README)
- ✅ Maven wrapper included

---

## 🔗 Quick Links

- Start: Read [QUICK_START.md](QUICK_START.md)
- Learn: Read [README.md](README.md)
- API Details: Read [API_DOCUMENTATION.md](API_DOCUMENTATION.md)
- Import to Postman: [Employee-API.postman_collection.json](Employee-API.postman_collection.json)

---

**Ready to use! Happy coding! 🎉**
