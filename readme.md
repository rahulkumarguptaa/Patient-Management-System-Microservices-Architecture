🏥 Patient Management System — Microservices Architecture

A production-style Patient Management System built using Java Spring Boot Microservices, demonstrating distributed system design, secure authentication, event-driven communication, and cloud-ready infrastructure deployment.

This project simulates a real-world backend platform where independent services communicate using REST APIs, gRPC, and Apache Kafka, and infrastructure is provisioned using Infrastructure as Code with LocalStack-based AWS simulation.

🚀 Overview

The system manages patient data across multiple independent services following modern backend architecture principles:

* Microservices-based design

* API Gateway routing

* JWT authentication & authorization

* Event-driven messaging

* High-performance service-to-service communication

* Containerized deployment

* Cloud infrastructure simulation

The project focuses on backend system design and distributed architecture, rather than UI development.

🧱 Architecture

                        API Gateway
                             |
        -------------------------------------------
        |                  |                      |
    Patient Service     Auth Service        Billing Service
        |                                          |
        |-------- gRPC Communication --------------|
        |
        Kafka Producer (Patient Events)
        |
        Analytics Service (Kafka Consumer)
    
    Docker Containers → LocalStack (AWS Simulation)
    CloudFormation → Infrastructure Provisioning

⚙️ Tech Stack

Backend:

* Java 17

* Spring Boot

* Spring Security

* Spring Cloud Gateway

* JPA / Hibernate

Communication:

* REST APIs

* gRPC + Protocol Buffers

* Apache Kafka (Event Streaming)

Infrastructure & DevOps

* Docker & Docker Compose

* LocalStack (AWS simulation)

* AWS CloudFormation (Infrastructure as Code)

* AWS CLI

Testing & Documentation

* JUnit

* Integration Testing

* OpenAPI / Swagger

📦 Microservices

| Service               | Responsibility                               |
| --------------------- | -------------------------------------------- |
| **API Gateway**       | Centralized routing and JWT validation       |
| **Patient Service**   | Patient CRUD operations and event publishing |
| **Billing Service**   | Billing account creation via gRPC            |
| **Auth Service**      | Authentication and JWT token management      |
| **Analytics Service** | Kafka consumer for patient events            |


🔄 Communication Patterns

| Type  | Usage                               |
| ----- | ----------------------------------- |
| REST  | Client → Services communication     |
| gRPC  | Internal synchronous service calls  |
| Kafka | Asynchronous event-driven messaging |


🔐 Authentication Flow

1. User authenticates via Auth Service
2. JWT token is generated
3. Client sends token with requests
4. API Gateway validates token
5. Request routed to appropriate service

