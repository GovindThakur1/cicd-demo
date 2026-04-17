# CICD Demo Project

This is a simple Spring Boot application demonstrating a complete CI/CD pipeline using GitHub Actions, Docker, and deployment to an EC2 instance.

## Features

- **Spring Boot Web Application**: A basic REST API with a greeting endpoint.
- **Dockerized**: Includes a `Dockerfile` for containerization.
- **GitHub Actions**: Automated workflow for building, testing, and deploying.
- **Automated Deployment**: Automatically pushes the Docker image to DockerHub and deploys it to an EC2 instance.

## Project Structure

- `src/main/java`: Source code for the Spring Boot application.
- `Dockerfile`: Configuration for building the Docker image.
- `.github/workflows/deploy.yml`: GitHub Actions workflow definition.

## Prerequisites

- Java 21
- Maven
- Docker
- GitHub account and a DockerHub account
- EC2 instance for deployment

## Getting Started

### Running Locally

1. Clone the repository.
2. Build the project using Maven:
   ```bash
   ./mvnw clean package
   ```
3. Run the application:
   ```bash
   java -jar target/my-cicd-app.jar
   ```
4. Access the endpoint:
   `http://localhost:8080/hello`

### Docker Support

To build and run the Docker container locally:

```bash
docker build -t cicd-demo .
docker run -p 8080:8080 cicd-demo
```

## CI/CD Pipeline

The GitHub Actions workflow (`deploy.yml`) is triggered on every push to the `main` branch. It performs the following steps:

1. **Build**: Compiles the Java code and packages it into a JAR file.
2. **Dockerize**: Builds a Docker image using the `Dockerfile`.
3. **Push**: Pushes the Docker image to DockerHub.
4. **Deploy**: SSHs into the EC2 instance, pulls the latest image, and restarts the container.

## API Endpoints

- `GET /hello`: Returns a friendly greeting.
