# QuranApp APIs

Spring Boot application with the following dependencies:
- Spring Web
- Spring Data JPA
- Spring Security
- PostgreSQL Driver

## Prerequisites
- Java 17 or higher
- Maven 3.6+
- PostgreSQL database

## Configuration
Update the database credentials in `src/main/resources/application.properties` or `application.yml`:
- spring.datasource.url
- spring.datasource.username
- spring.datasource.password

## Running the application
```bash
mvn spring-boot:run
```

## Building the application
```bash
mvn clean package
```
