# Student Management API

A Spring Boot REST API for managing students and their courses, backed by MySQL. I built this project across a series of lab exercises covering CRUD operations, JPA relationships, input validation, centralized error handling, automated testing, and Basic Authentication with Spring Security.

## Tech Stack

- Java 21
- Spring Boot 3.2.5 (Web, Data JPA, Validation, Security)
- MySQL
- Maven
- JUnit 5 & MockMvc
 
## Project Structure

- `Student.java` / `Course.java` — JPA entities with a one-to-many relationship (`Student` -> `Course`)
- `StudentRepository.java` / `CourseRepository.java` — Spring Data JPA repositories with custom finder methods
- `HelloController.java` — REST endpoints for students, courses, search, sorting, and pagination
- `GlobalExceptionHandler.java` — Catches validation failures (`MethodArgumentNotValidException`) and returns clean 400 Bad Request JSON responses
- `SecurityConfig.java` — Configures HTTP Basic Auth and leaves `GET /hello` open for testing
- `StudentManagementApplicationTests.java` — Basic MockMvc tests for `/hello` and validation on `POST /students`

## Setup & Running Locally

1. **Create the MySQL database**
   Make sure MySQL is running locally and create the database:
   ```sql
   CREATE DATABASE studentdb;
   ```

2. **Update database credentials**
   Open `src/main/resources/application.properties` and set your own MySQL username and password:
   ```properties
   server.port=8081
   spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
   spring.datasource.username=your_mysql_username
   spring.datasource.password=your_mysql_password
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true

   spring.security.user.name=admin
   spring.security.user.password=admin123
   ```

3. **Run the application**
   Open the project in IntelliJ IDEA, let Maven load the dependencies, and run `StudentManagementApplication.java`.
   Or run it from the terminal:
   ```bash
   ./mvnw spring-boot:run
   ```
   The server starts on `http://localhost:8081`.

## Authentication

All endpoints except `GET /hello` require HTTP Basic Auth.
Default local credentials (configured in `application.properties`):
- **Username:** `admin`
- **Password:** `admin123`

## API Endpoints

### Public
- `GET /hello` — Returns `"Hello, Spring Boot!"`

### Students (Auth Required)
- `GET /students` — Get all students
- `GET /students/{id}` — Get a student by ID
- `POST /students` — Add a new student (validates non-blank name and valid email)
- `PUT /students/{id}` — Update an existing student
- `DELETE /students/{id}` — Delete a student
- `GET /students/page` — Paginated list of students (e.g., `?page=0&size=5`)
- `GET /students/sort/name` — Get students sorted alphabetically by name
- `GET /students/search/name/{name}` — Exact name search
- `GET /students/search/name/contains/{keyword}` — Partial name search
- `GET /students/search/email/{email}` — Search by email

### Courses (Auth Required)
- `GET /courses` — Get all courses
- `POST /students/{studentId}/courses` — Add a course to a specific student

## Quick Test with cURL

Check the public endpoint:
```bash
curl -i http://localhost:8081/hello
```

Fetch all students with Basic Auth:
```bash
curl -i -u admin:admin123 http://localhost:8081/students
```

Create a new student:
```bash
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Karan Verma\",\"email\":\"karan@example.com\"}"
```

Test validation error handling (returns 400 Bad Request):
```bash
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"\",\"email\":\"not-an-email\"}"
```

## Running Tests

```bash
./mvnw test
```
