# Exp_03_Student-Entity-and-CRUD-Operations-Using-Spring-Boot-Hibernate

## AIM

To develop a Spring Boot application that performs CRUD (Create, Read, Update, Delete) operations on a Student entity using Spring Data JPA and Hibernate.

## ALGORITHM

1. **Create a Spring Boot Project**
   - Open Spring Initializr.
   - Select Maven and Java.
   - Add the following dependencies:
     - Spring Web
     - Spring Data JPA
     - H2 Database
     - Spring Boot DevTools (Optional)

2. **Configure application.properties**
   - Configure the H2 database connection.
   - Enable Hibernate auto DDL using `spring.jpa.hibernate.ddl-auto`.

3. **Create Student Entity Class**
   - Annotate the class with `@Entity`.
   - Define fields such as `id`, `name`, `department`, and `age`.
   - Use `@Id` and `@GeneratedValue` for the primary key.

4. **Create StudentRepository**
   - Extend `JpaRepository<Student, Long>`.
   - Use the built-in methods for database operations.

5. **Create StudentController**
   - Use `@RestController` and `@RequestMapping`.
   - Implement the following HTTP methods:
     - `POST /students` – Add a student.
     - `GET /students` – Retrieve all students.
     - `GET /students/{id}` – Retrieve a student by ID.
     - `PUT /students/{id}` – Update student details.
     - `DELETE /students/{id}` – Delete a student.

6. **Run and Test the Application**
   - Run the Spring Boot application.
   - Test the CRUD operations using Postman or Swagger UI.

## PROGRAM CODE

### Project Structure

```text
student-crud/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       ├── model/
│       │       │   └── Student.java
│       │       ├── repository/
│       │       │   └── StudentRepository.java
│       │       └── controller/
│       │           └── StudentController.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### 1. pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.2</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>student-crud</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- H2 Database -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Spring Boot DevTools -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

### 2. application.properties

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

### 3. Student.java (Entity Class)

**Location:** `model/Student.java`

```java
package com.example.demo.model;

import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String department;
    private int age;

    // Getters and Setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

### 4. StudentRepository.java

**Location:** `repository/StudentRepository.java`

```java
package com.example.demo.repository;

import com.example.demo.model.Student;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

}
```

### 5. StudentController.java

**Location:** `controller/StudentController.java`

```java
package com.example.demo.controller;

import com.example.demo.model.Student;
import com.example.demo.repository.StudentRepository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@RequestMapping("/students")
public class StudentController {

    @Autowired
    private StudentRepository studentRepository;

    // Add Student
    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return studentRepository.save(student);
    }

    // Get All Students
    @GetMapping
    public List<Student> getAllStudents() {
        return studentRepository.findAll();
    }

    // Get Student By ID
    @GetMapping("/{id}")
    public Optional<Student> getStudent(@PathVariable Long id) {
        return studentRepository.findById(id);
    }

    // Update Student
    @PutMapping("/{id}")
    public Student updateStudent(@PathVariable Long id,
                                 @RequestBody Student studentDetails) {

        Student student = studentRepository.findById(id).orElseThrow();

        student.setName(studentDetails.getName());
        student.setAge(studentDetails.getAge());
        student.setDepartment(studentDetails.getDepartment());

        return studentRepository.save(student);
    }

    // Delete Student
    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable Long id) {
        studentRepository.deleteById(id);
        return "Student with ID " + id + " deleted successfully!";
    }
}
```

### 6. DemoApplication.java (Main Class)

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## API TESTING

**Base URL:** `http://localhost:8080/students`

| HTTP Method | Endpoint | Operation |
|---|---|---|
| POST | `/students` | Add a student |
| GET | `/students` | Get all students |
| GET | `/students/1` | Get student by ID |
| PUT | `/students/1` | Update student |
| DELETE | `/students/1` | Delete student |

### Sample JSON – POST Request

```json
{
    "name": "Harini",
    "department": "CSE",
    "age": 19
}
```

### Sample JSON – PUT Request

```json
{
    "name": "Harini V",
    "department": "CSE",
    "age": 20
}
```

### H2 Database Console

Open the following URL in your browser:

`http://localhost:8080/h2-console`

Use these connection details:

- JDBC URL: `jdbc:h2:mem:testdb`
- User Name: `sa`
- Password: Leave blank

### Output
# POST Request in postman 
<img width="975" height="425" alt="image" src="https://github.com/user-attachments/assets/f1c2a55a-d56e-4e41-b39f-1acc28c16c3a" />

# GET Request in postman
<img width="860" height="560" alt="image" src="https://github.com/user-attachments/assets/4813859f-65a6-4ae0-bd13-a18ab16abc8a" />

# PUT Request in postman
<img width="744" height="410" alt="image" src="https://github.com/user-attachments/assets/2cfc54e6-7779-45b3-b424-62c0b5a0e22c" />

# DELETE Request in postman
<img width="744" height="382" alt="image" src="https://github.com/user-attachments/assets/a75df113-696b-4272-8824-83b36e21e76f" />


# h2-console
<img width="922" height="350" alt="image" src="https://github.com/user-attachments/assets/61542565-e681-44af-a2f3-a854de42dcc5" />



## RESULT

Thus, a Spring Boot application was successfully developed to perform Create, Read, Update, and Delete (CRUD) operations on a Student entity using Spring Data JPA and Hibernate with an H2 in-memory database.
