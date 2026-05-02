## 🚀 Quick Start Guide

### Step 1: Open Project in IDE

#### IntelliJ IDEA
1. Open IntelliJ IDEA
2. File → Open
3. Select the **EmployeeManagementAPI** folder
4. Click "Open"
5. Wait for Maven to download dependencies

#### VS Code
1. Open VS Code
2. File → Open Folder
3. Select the **EmployeeManagementAPI** folder
4. Install Spring Boot Extension Pack

#### Eclipse
1. File → Import
2. Select "Existing Maven Projects"
3. Browse to **EmployeeManagementAPI** folder
4. Finish

---

### Step 2: Download Dependencies

If you have Maven installed:
```bash
mvn clean install
```

Or use IDE's built-in Maven tool.

---

### Step 3: Run the Application

#### Option 1: From IDE
- Right-click `EmployeeManagementApiApplication.java`
- Click "Run"

#### Option 2: From Terminal
```bash
mvn spring-boot:run
```

#### Option 3: Build and Run JAR
```bash
mvn clean package
java -jar target/employee-management-api-1.0.0.jar
```

**Output should show:**
```
Started EmployeeManagementApiApplication
Server is running on http://localhost:8080
```

---

### Step 4: Test the API

#### Using Browser
- GET All: http://localhost:8080/api/employees
- H2 Console: http://localhost:8080/h2-console

#### Using cURL (Terminal/PowerShell)

**Create Employee:**
```bash
curl -X POST http://localhost:8080/api/employees ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Test User\",\"email\":\"test@example.com\",\"department\":\"IT\",\"salary\":50000,\"address\":\"Test\",\"phoneNumber\":\"1234567890\",\"position\":\"Developer\"}"
```

**Get All Employees:**
```bash
curl http://localhost:8080/api/employees
```

**Get by ID:**
```bash
curl http://localhost:8080/api/employees/1
```

#### Using Postman
1. Download [Postman](https://www.postman.com/downloads/)
2. Create new request
3. Copy endpoint URLs from README.md
4. Test each endpoint

---

### Step 5: Push to GitHub

1. **Initialize Git:**
```bash
cd EmployeeManagementAPI
git init
```

2. **Add files:**
```bash
git add .
```

3. **Commit:**
```bash
git commit -m "Initial commit: Employee Management REST API"
```

4. **Add remote (if not already done):**
```bash
git remote add origin https://github.com/yourusername/EmployeeManagementAPI.git
```

5. **Push:**
```bash
git branch -M main
git push -u origin main
```

---

### Troubleshooting

**Issue:** Build fails
```bash
mvn clean install -DskipTests
```

**Issue:** H2 Console not opening
- Check if `spring.h2.console.enabled=true` in `application.properties`
- Visit: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:testdb`

**Issue:** Port 8080 in use
- Edit `application.properties`
- Change: `server.port=8081`

---

### Key Files to Remember

| File | Purpose |
|------|---------|
| `EmployeeManagementApiApplication.java` | Main entry point |
| `EmployeeController.java` | REST endpoints |
| `Employee.java` | Database entity |
| `EmployeeService.java` | Business logic |
| `application.properties` | Configuration |

---

### Next Steps

1. ✅ Run the application
2. ✅ Test endpoints with Postman
3. ✅ Modify entity fields as needed
4. ✅ Add more business logic in service
5. ✅ Push to GitHub
6. ✅ Deploy to production

---

**Happy coding! 🎉**
