# Student Performance Analytics System

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.0-6DB33F?logo=spring&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=java&logoColor=white)](https://www.java.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apache-maven&logoColor=white)](https://maven.apache.org/)

A web application developed using Java, Spring Boot, JSP, and MySQL to manage and analyze student academic performance. The system provides role-based access for students and teachers, enabling marks tracking, report generation, and recommendations.

## Features

- **Role-based Access**: Separate authentication and dashboards for Students and Teachers
- **Student Management**: Registration, login, profile viewing and updating
- **Teacher Management**: Teacher login, dashboard, and student oversight
- **Marks Management**: Record and track student marks per course
- **Reports Generation**: Generate performance reports with automatic percentage calculation
- **Recommendations System**: Provide course recommendations for students

## Tech Stack

- **Backend**: Spring Boot 3.4.0
- **Java Version**: 21
- **Database**: MySQL 8.0
- **View**: JSP with JSTL
- **Build Tool**: Maven
- **Server**: Apache Tomcat (embedded)
- **Libraries**: Lombok, Jakarta Servlet, MySQL Connector

---

## Prerequisites

- Java 21
- Maven 3.x
- MySQL 8.0+
- Git

---

## Quick Start (Windows)

1. Clone the repository

```powershell
git clone https://github.com/deepu-arepalli/Student-Performance-Analytics-System.git
cd Student-Performance-Analytics-System
```

2. Configure MySQL database

- Create a database named `sdpproject`
- Copy `src/main/resources/application.properties.example` to `src/main/resources/application.properties` and update it with your local database credentials:

3. Build the project

```powershell
mvn clean install
```

4. Run the application

```powershell
mvn spring-boot:run
```

5. Open in your browser

- Site: `http://localhost:2791/`

---

## Important URLs

### Student Endpoints

- **Home**: `/`
- **Register**: `/studentregister`
- **Login**: `studentlogin`
- **Student Home**: `/studenthome`
- **Profile**: `/studentProfile`
- **Update Profile**: `updateprofile`

### Teacher Endpoints

- **Teacher Login**: `teacherlogin`
- **Teacher Home**: `teacherhome`
- **View Students**: `viewstudents`
- **Add Student**: `/addstudent`
- **Delete Student**: `deletestudent`
- **View Student by ID**: `viewstudentbyid`
- **Add Marks**: `/addmarks`
- **Add Report**: `/addreport`
- **View Reports**: `/viewstudentreports`
- **Add Recommendation**: `/addrecommendation`
- **Logout**: `logout`

---

## Configuration

After copying `application.properties.example` to `application.properties`, update the following values:

```properties
server.port=2791
spring.datasource.url=jdbc:mysql://localhost:3306/sdpproject
spring.datasource.username=root
spring.datasource.password=YOUR_DB_PASSWORD
```

---

## Project Structure

```
src/main/
├── java/com/klef/jfsd/springboot/
│   ├── controller/
│   │   ├── StudentController.java
│   │   └── TeacherController.java
│   ├── model/
│   │   ├── Student.java, Teacher.java, Course.java
│   │   ├── Marks.java, Reports.java, Recommendations.java
│   ├── repository/
│   │   └── (JPA repositories for each model)
│   └── service/
│       └── (Service interfaces and implementations)
├── resources/
│   └── application.properties.example
└── webapp/
    └── (JSP view files)
```

---

## License

This project is released under the MIT License.