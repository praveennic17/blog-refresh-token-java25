# Blog-Aligned Auth Service
Matches the blog code verbatim (Java 25 + Spring Boot 3.4 + PostgreSQL + JWT Refresh).

Run:
1) Start PostgreSQL and create DB `authdb`.
2) From `auth-service`, run: `mvn spring-boot:run`.
3) Seed a user:
   INSERT INTO users(username,password,role) VALUES('praveen','secret','ROLE_USER');
