# Flower Sales Manager

A Spring Boot MVC web application for managing flower sales. It uses Spring Data JPA with MySQL for persistence and Thymeleaf for the HTML frontend.

## Tech Stack

- Java 17
- Spring Boot 4.0.9 (Maven, jar packaging)
- Spring Web MVC
- Spring Data JPA (Hibernate)
- Thymeleaf
- MySQL Driver
- Spring Boot DevTools

**Project metadata:** Group `com.company` · Artifact `flower-sales-manager`

## Project Flow
Browser (Thymeleaf HTML)
        ↓
Controller   (com.company.controller)
        ↓
Service      (com.company.service)
        ↓
Repository   (com.company.repository)
        ↓
Entity       (com.company.entity)  →  MySQL


### 1. Entity (`com.company.entity`)
- One entity class per database table, created one by one.
- Annotations: `@Entity`, `@Table(name = "...")`, `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` (auto-increment), `@Column(name = "...")`.
- Foreign keys use `@ManyToOne` / `@OneToOne` with `@JoinColumn`.
- Each class has a default constructor plus getters and setters for every field.

### 2. Repository (`com.company.repository`)
- One interface per entity, extending `JpaRepository<Entity, PrimaryKeyType>`.
- Custom derived queries (e.g. `findBy...OrderBy...Desc`) or `@Query` can be added when the defaults are not enough.

### 3. Service (`com.company.service`)
- An interface (`NameService`) declares the business features, e.g. CRUD:
  `insertFlowers`, `showAllFlowers`, `pickById`, `deleteById`.
- An implementation class (`NameServiceImpl`) annotated with `@Service` implements it.
- The repository is injected with `@Autowired` (or setter / constructor injection) and the methods call suitable JPA methods such as `save()`.

### 4. Controller (`com.company.controller`)
- One controller per service, annotated with `@Controller` and a base `@RequestMapping("/flower-details")`.
- The service is injected with `@Autowired`.

### 5. Frontend (Thymeleaf)
- Templates live in `src/main/resources/templates/` as `name.html`.
- The string returned by a controller method is the template name.
- Declare the namespace: `<html xmlns:th="http://www.thymeleaf.org">`
- Link to endpoints with `th:href="@{/flower-details/add}"`.
- Pre-styled HTML pages were reused, with mappings updated and unused tags removed.

## Configuration

Edit `src/main/resources/application.properties`:

properties
# Datasource
spring.datasource.url=jdbc:mysql://localhost:3306/<your_db>
spring.datasource.username=<your_username>
spring.datasource.password=<your_password>

# JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Thymeleaf
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
spring.thymeleaf.cache=false


