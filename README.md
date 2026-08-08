# ArenaLink.ok

ArenaLink.ok is a modern backend platform for cinema and event seat booking. It provides secure user authentication, movie and theater management, showtime scheduling, seat availability checks, and booking workflows for end users and administrators.

## Overview

This project is built with Spring Boot and follows a modular service-oriented architecture. It exposes a REST API for managing:

- user registration and authentication
- movies, theaters, and screens
- showtimes and seat availability
- bookings and booking confirmation flows
- health monitoring and API documentation

## Features

- JWT-based authentication and authorization
- Role-aware access for users and administrators
- Movie catalog management
- Theater and screen management
- Showtime creation with overlap validation
- Seat availability and booking status tracking
- Flyway-based database migrations
- Docker Compose support for local PostgreSQL setup
- Swagger/OpenAPI documentation
- Automated integration tests with Testcontainers

## Tech Stack

- Java 25
- Spring Boot 4
- Spring Security
- Spring Data JPA
- PostgreSQL
- Flyway
- JWT (jjwt)
- OpenAPI / Swagger UI
- Docker Compose
- Maven
- Testcontainers

## Project Structure

```text
src/
  main/
    java/
      io/agx/bookmyseat/
        config/
        controller/
        dto/
        entity/
        exception/
        repository/
        security/
        service/
        specification/
    resources/
      application.properties
      db/migration/
  test/
    java/
```

## API Endpoints

The application exposes REST endpoints under the following base paths:

- Auth: `/api/auth`
- Users: `/api/users`
- Movies: `/api/movies`
- Theaters and screens: `/api/theaters`
- Showtimes: `/api/showtimes`
- Bookings: `/api/bookings`

Swagger UI is available at:

- `/swagger-ui.html`
- `/v3/api-docs`

## Prerequisites

Before running the project locally, make sure you have:

- Java 25
- Maven
- Docker Desktop (optional for local database container)
- PostgreSQL (or use Docker Compose)

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd BookMySeat
```

### 2. Start the database

The repository includes a Docker Compose file for PostgreSQL:

```bash
docker compose up -d postgres
```

### 3. Run the application

```bash
./mvnw spring-boot:run
```

The application will start on the default Spring Boot port, usually `8080`.

### 4. Explore the API

Open the Swagger UI in your browser:

```text
http://localhost:8080/swagger-ui.html
```

## Configuration

Configuration is managed in:

- [src/main/resources/application.properties](src/main/resources/application.properties)

Key settings include:

- database connection and JPA behavior
- JWT secret and expiration settings
- Swagger UI and OpenAPI paths
- Docker Compose lifecycle management

## Docker

A Dockerfile is included for packaging the app as a container image.

Build the image:

```bash
./mvnw clean package

docker build -t arenalink-ok .
```

## Testing

Run the test suite with:

```bash
./mvnw test
```

The project uses Spring Boot test support and Testcontainers for repository and controller-level integration tests.

## Deployment Notes

The repository also contains Terraform configuration for infrastructure provisioning, including ECS, RDS, ALB, and GitHub OIDC integration under the `terraform/` folder.

## License

This project is intended for educational and demonstration purposes unless a separate license is provided.
