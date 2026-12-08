# spring-boot-app

Minimal Spring Boot (Java 11, Maven) web app used as the base for a CI/CD pipeline.

## Run locally
    mvn clean package
    java -jar target/spring-boot-web.jar
    # http://localhost:8080

## Run with Docker
    docker build -t spring-boot-app:latest .
    docker run -p 8080:8080 spring-boot-app:latest
