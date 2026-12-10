# Employee Management System – DevOps Project

![CI](https://github.com/Shreeratna15/employee-management-system/actions/workflows/ci.yml/badge.svg)

## Project Overview

A Spring Boot-based Employee Management System that provides REST APIs for managing employee records using MySQL.

This project demonstrates CI/CD automation, containerization, and Kubernetes deployment.

## Technologies Used

- Java 25
- Spring Boot 4.2.0
- Maven
- MySQL 8.4
- Git and GitHub
- GitHub Actions
- Jenkins
- Docker and Docker Hub
- Kubernetes and Minikube

## Architecture

Developer → GitHub → GitHub Actions → Jenkins → Maven → Docker → Docker Hub → Kubernetes → Spring Boot Application → MySQL

## Application Features

- Add employees
- View employee records
- Update employee information
- Delete employee records
- Store employee data in MySQL

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Add employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

## GitHub Actions – Continuous Integration

GitHub Actions automatically runs when code is pushed to the main branch or a pull request is created.

Workflow:
1. Checkout source code.
2. Set up Java 25.
3. Start a temporary MySQL service.
4. Build and test the application using Maven.

Workflow file: `.github/workflows/ci.yml`

## Jenkins – Continuous Delivery and Deployment

Jenkins automates the following stages:
1. Build the Spring Boot application using Maven.
2. Build the Docker image.
3. Push the image to Docker Hub.
4. Update the Kubernetes Deployment.
5. Verify the Kubernetes rollout.

## Docker Implementation

The application is packaged into a Docker image.

Docker Hub image:

`shreeratna15/employee-management-app`

## Kubernetes Implementation

The application is deployed using Minikube.

Resources:
- Namespace: `employee-management`
- Deployment: `employee-app`
- Service: `employee-service`
- Secret: `employee-db-secret`

Kubernetes manages application pods and rolling updates.

## Testing and Verification

- Employee CRUD API operations tested.
- MySQL database connectivity verified.
- GitHub Actions CI workflow successful.
- Docker image successfully pushed to Docker Hub.
- Jenkins pipeline successfully deployed the application.
- Kubernetes rolling update verified.

## GitHub Repository

https://github.com/Shreeratna15/employee-management-system

## Conclusion

This project demonstrates the use of GitHub Actions, Jenkins, Maven, Docker, and Kubernetes to automate the build, testing, containerization, and deployment of a Spring Boot application.
