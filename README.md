# Employee Management System – DevOps Project

## Project Overview

The Employee Management System is a Spring Boot-based application that performs employee management operations using REST APIs and a MySQL database.

This project demonstrates DevOps practices by automating application build, Docker image creation, image publishing, and Kubernetes deployment using Jenkins CI/CD.

## Technologies Used

- Java 25
- Spring Boot 4.2.0
- Maven
- MySQL 8.4
- Docker
- Docker Hub
- Kubernetes
- Minikube
- Jenkins
- Git and GitHub

## Project Architecture

GitHub → Jenkins → Maven Build → Docker Build → Docker Hub → Kubernetes Deployment → Employee Application → MySQL Database

## Application Features

- Add new employees
- Retrieve employee details
- Update employee information
- Delete employee records
- Store employee information in MySQL

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Add employee |
| GET | `/api/employees` | Retrieve all employees |
| GET | `/api/employees/{id}` | Retrieve employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

## Docker Implementation

The application is containerized using Docker.

Docker builds an image using the Dockerfile and publishes it to Docker Hub.

Docker Hub image:

`shreeratna15/employee-management-app`

## Kubernetes Implementation

The application is deployed on Kubernetes using Minikube.

Kubernetes resources include:

- Namespace: `employee-management`
- Deployment: `employee-app`
- Service: `employee-service`
- Secret: `employee-db-secret`

Kubernetes manages application pods and supports rolling updates.

## Jenkins CI/CD Pipeline

The Jenkins pipeline automates these stages:

1. Build the application using Maven.
2. Build the Docker image.
3. Push the Docker image to Docker Hub.
4. Deploy the updated image to Kubernetes.
5. Verify the Kubernetes rollout.

## Project Testing

The following have been verified:

- Employee CRUD REST APIs.
- MySQL database connectivity.
- Docker image creation and publishing.
- Kubernetes application deployment.
- Jenkins CI/CD pipeline.
- Kubernetes rolling update.

## Project Repository

GitHub: https://github.com/Shreeratna15/employee-management-system

## Conclusion

This project demonstrates how DevOps tools and practices can automate the build, containerization, and deployment of a Spring Boot application using Jenkins, Docker, and Kubernetes.
