# Spring Boot CI/CD Demo

A minimal Spring Boot application demonstrating CI/CD pipeline with Jenkins and Docker.

## Features
- Spring Boot web application
- RESTful endpoints
- Maven build configuration
- Docker containerization
- Jenkins pipeline integration

## Endpoints
- `GET /` - Hello message
- `GET /health` - Health check

## Build and Run Locally
```bash
mvn clean package
java -jar target/springboot-demo-1.0.0.jar
```

## Docker Build and Run
```bash
mvn clean package
docker build -t springboot-demo .
docker run -p 8080:8080 springboot-demo
```

## Jenkins Pipeline
The project includes a `Jenkinsfile` that defines a complete CI/CD pipeline:
1. Clone repository
2. Build with Maven
3. Run tests
4. Build Docker image
5. Push to Docker Hub
