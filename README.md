# Microservices Architecture - Book & Pricing System

This project demonstrates a microservices architecture using Spring Boot, communicating over REST, and orchestrated with Docker Compose.

## 🏗 Architecture Overview

The system consists of the following components:

- **MySQL Database**: Stores book data. Exposed on port `3306`.
- **Pricing Service**: A specialized service for calculating book prices. Runs on port `8082`.
- **Book Service**: Manages book inventory. It connects to the MySQL database and communicates with the Pricing Service.
  - To demonstrate scaling and load balancing, three instances of the Book Service are configured:
    - **Instance 1**: Port `8081`
    - **Instance 2**: Port `8083`
    - **Instance 3**: Port `8084`

All services are containerized and health-checked to ensure reliable startup order.

## 🚀 Getting Started

### Prerequisites
- Docker
- Docker Compose

### Running the Application

1. Clone the repository.
2. Navigate to the project root.
3. Start the services using Docker Compose:

```bash
docker-compose up --build
```

Docker Compose will build the images for the Book and Pricing services and start all containers, ensuring the database is ready before starting the application services.

## 🔗 Endpoints

- **Pricing Service**: `http://localhost:8082`
- **Book Service Instance 1**: `http://localhost:8081`
- **Book Service Instance 2**: `http://localhost:8083`
- **Book Service Instance 3**: `http://localhost:8084`

## 📸 Screenshots

<img width="1648" height="1015" alt="image" src="https://github.com/user-attachments/assets/94d49eb6-a4d2-497d-a987-8f6c772765f1" />
<img width="1413" height="834" alt="image" src="https://github.com/user-attachments/assets/cddc9879-ebe1-4781-8686-b589010a28d2" />
<img width="1419" height="777" alt="image" src="https://github.com/user-attachments/assets/dd3dfcb4-0420-42fb-91e8-bf9d058df45f" />
<img width="1443" height="857" alt="image" src="https://github.com/user-attachments/assets/8c58ff8e-adad-47b3-a260-df3e0730a3b1" />
