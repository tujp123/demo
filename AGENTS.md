# AGENTS.md

## Cursor Cloud specific instructions

This repository now contains a Spring Boot backend project (`Java 17`, Maven wrapper).

### Project setup

- Preferred build tool: Maven Wrapper (`./mvnw`)
- Main language/runtime: Java 17+

### Build / test commands

- Run tests: `./mvnw test`
- Build jar: `./mvnw clean package`

### Run commands

- Default run (local profile, H2 in-memory DB): `./mvnw spring-boot:run`
- MySQL run:
  `SPRING_PROFILES_ACTIVE=mysql MYSQL_HOST=localhost MYSQL_PORT=3306 MYSQL_DATABASE=demo_db MYSQL_USERNAME=root MYSQL_PASSWORD=root ./mvnw spring-boot:run`

### Notes

- There is no frontend in this repo.
- For automated checks, prefer targeted Maven commands above.