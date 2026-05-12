# E-Commerce User Microservice

Java application to Create, Read, Update, and Delete standard E-Commerce Product functionality.
See https://github.com/f-ellison/ecom for a monolithic version of the application.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)

## Features
- Manage Products

## Tech Stack
- Java 25
- Gradle
- Spring Boot
- Spring Web
- PostgreSQL 18
- pgadmin
- Docker
- Lombok

## Installation
1. Clone the repo
```bash
git clone https://github.com/f-ellison/ecom-product
```
2. Run database components. Suggested using docker-compose.yaml and 'docker compose up -d'
3. Run the application:
```
.\gradlew bootRun
```

## Usage
- Start the application
- Use Postman to send requests.
- Use the pgadmin4 console to interact with in memory database.
    - http://localhost:5050/browser
