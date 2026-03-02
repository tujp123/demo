# Spring Boot Demo (JDK 17 + MySQL)

一个最小 Spring Boot 框架示例，包含：
- Spring Boot 4
- Java 17
- Spring Web + Spring Data JPA
- MySQL 驱动
- `User` 实体与基础 REST API

## 环境要求

- JDK 17+
- 推荐使用仓库自带 Maven Wrapper：`./mvnw`

## 运行方式

### 1) 本地快速运行（无需 MySQL）

项目默认 `local` profile，使用 H2 内存数据库：

- 启动：`./mvnw spring-boot:run`
- H2 控制台：`http://localhost:8080/h2-console`

### 2) 使用 MySQL 运行

启用 `mysql` profile，并通过环境变量配置连接：

- `MYSQL_HOST`（默认 `localhost`）
- `MYSQL_PORT`（默认 `3306`）
- `MYSQL_DATABASE`（默认 `demo_db`）
- `MYSQL_USERNAME`（默认 `root`）
- `MYSQL_PASSWORD`（默认 `root`）

示例：

`SPRING_PROFILES_ACTIVE=mysql MYSQL_HOST=127.0.0.1 MYSQL_PORT=3306 MYSQL_DATABASE=demo_db MYSQL_USERNAME=root MYSQL_PASSWORD=123456 ./mvnw spring-boot:run`

## API 示例

基础路径：`/api/users`

- `GET /api/users`：获取用户列表
- `GET /api/users/{id}`：按 ID 获取用户
- `POST /api/users`：创建用户

请求体示例：

`{"name":"Alice","email":"alice@example.com"}`

## 测试

- `./mvnw test`