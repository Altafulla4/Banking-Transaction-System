# 🏦 Banking Transaction System

### 💳 A RESTful Banking Backend Application built with Java 21 and Spring Boot

A backend application designed to manage bank accounts and perform essential banking operations such as account creation, deposits, withdrawals, and account retrieval using RESTful APIs.

Built with **Java 21, Spring Boot, Spring Data JPA, and MySQL**, this project demonstrates practical backend development, database integration, layered architecture, and Docker containerization.

---

## 🚀 Features

- 📝 **Account Creation** – Create new bank accounts.
- 📋 **Account Management** – Retrieve and manage account information.
- 💰 **Deposit Money** – Deposit money into existing accounts.
- 💸 **Withdraw Money** – Perform withdrawal operations.
- 🔗 **RESTful APIs** – Expose endpoints for banking operations.
- 🗄️ **Database Integration** – Manage data using Spring Data JPA.
- ✅ **Input Validation** – Validate incoming request data.
- 🐳 **Docker Support** – Build and run the application inside Docker containers.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| ☕ Java 21 | Programming Language |
| 🌱 Spring Boot 3.4.1 | Backend Framework |
| 🔗 Spring Web | REST API Development |
| 🗄️ Spring Data JPA | Database Operations |
| 🔄 Hibernate | ORM |
| 🐬 MySQL | Relational Database |
| 📦 Maven | Build and Dependency Management |
| 🐳 Docker | Containerization |
| 📮 Postman | API Testing |
| 🌐 Git & GitHub | Version Control |

---

## 🏗️ Project Architecture

The application follows a layered architecture to maintain clean code organization, separation of concerns, and maintainability.

```text
Banking-Transaction-System
│
├── 📂 src
│   └── 📂 main
│       ├── 📂 java
│       │   └── 📂 com.example.bankingsystem
│       │       ├── 📂 controller
│       │       ├── 📂 service
│       │       ├── 📂 repository
│       │       ├── 📂 entity
│       │       └── BankingSystemApplication.java
│       │
│       └── 📂 resources
│           └── application.properties
│
├── 📄 Dockerfile
├── 📄 pom.xml
├── 📄 mvnw
├── 📄 mvnw.cmd
└── 📄 README.md
```

### 🔍 Architecture Overview

- 🎮 **Controller Layer:** Handles incoming HTTP requests and API responses.
- ⚙️ **Service Layer:** Implements business logic and banking operations.
- 🗃️ **Repository Layer:** Performs database operations using Spring Data JPA.
- 📦 **Entity Layer:** Defines the application data model.

---

## 🔗 REST API Endpoints

**Base URL:**

```text
http://localhost:8080
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| 🟢 POST | `/api/accounts` | Create a new account |
| 🔵 GET | `/api/accounts` | Retrieve all accounts |
| 🟠 PUT | `/api/accounts/{id}/deposit?amount=500` | Deposit money |
| 🔴 PUT | `/api/accounts/{id}/withdraw?amount=200` | Withdraw money |

### 1️⃣ Create a Bank Account

**POST** `/api/accounts`

Request Body:

```json
{
  "name": "Altaf",
  "balance": 1000.0
}
```

### 2️⃣ Retrieve All Accounts

**GET** `/api/accounts`

Retrieves the available bank account records.

### 3️⃣ Deposit Money

**PUT** `/api/accounts/1/deposit?amount=500`

Deposits the specified amount into an existing account.

### 4️⃣ Withdraw Money

**PUT** `/api/accounts/1/withdraw?amount=200`

Withdraws the specified amount from an existing account.

---

## ⚙️ Getting Started

Follow these instructions to set up and run the project locally.

### 📌 Prerequisites

Make sure you have installed:

- ☕ Java JDK 21
- 💻 IntelliJ IDEA (or any Java IDE)
- 📦 Maven (optional, Maven Wrapper is included)
- 🐬 MySQL Server
- 🐳 Docker Desktop (optional)

### 📥 1. Clone the Repository

```bash
git clone https://github.com/Altafulla4/Banking-Transaction-System.git
```

### 📂 2. Navigate to the Project Directory

```bash
cd Banking-Transaction-System
```

### 🗄️ 3. Configure the Database

Create a MySQL database:

```sql
CREATE DATABASE banking_db;
```

Update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/banking_db
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

Set your database username and password as environment variables.

### 🔨 4. Build the Project

**Windows:**

```bash
mvnw.cmd clean install
```

**Linux/macOS:**

```bash
./mvnw clean install
```

### ▶️ 5. Run the Application

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

**Linux/macOS:**

```bash
./mvnw spring-boot:run
```

🎉 The application will start at:

```text
http://localhost:8080
```

---

## 🐳 Docker Integration

The project includes Docker support to package and run the Spring Boot application in a container.

### 1️⃣ Build Docker Image

```bash
docker build -t banking-system .
```

### 2️⃣ Run Docker Container

```bash
docker run -d -p 8080:8080 --name banking-app banking-system
```

### 3️⃣ Check Running Containers

```bash
docker ps
```

### 4️⃣ View Application Logs

```bash
docker logs banking-app
```

💡 **Note:** Configure the database connection so the container can access your MySQL instance. If MySQL runs in another container, use its container or service name instead of `localhost`.

---

## 🧪 API Testing

Use **Postman** to test the REST APIs.

Test the following operations:

- ✅ Create a new bank account.
- ✅ Retrieve all bank accounts.
- ✅ Deposit money.
- ✅ Withdraw money.

---

## 🔮 Future Enhancements

The following features are planned for future development:

- 🔐 User Authentication and Authorization using Spring Security and JWT.
- 📜 Transaction History and Statement Generation.
- 👥 Role-Based Access Control.
- 🛡️ Enhanced Exception Handling and Logging.
- 🐳 Docker Compose for application and database orchestration.
- 🧪 Unit Testing and Integration Testing.
- 🎨 React-based frontend integration.

---

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- ☕ Java programming and object-oriented principles.
- 🌱 Spring Boot application development.
- 🔗 RESTful API development.
- 🗄️ Spring Data JPA and database integration.
- 🏗️ Layered application architecture.
- 📦 Maven dependency and build management.
- 🐳 Docker image creation and containerization.
- 📮 API testing using Postman.
- 🌐 Git and GitHub version control.

---

## 👨‍💻 Author

### Altaf Hurkadli

💼 Aspiring Software Engineer | Java | Spring Boot | REST APIs

- 🐙 GitHub: [@Altafulla4](https://github.com/Altafulla4)
- 📌 Project Repository: [Banking Transaction System](https://github.com/Altafulla4/Banking-Transaction-System)

---

### ⭐ If you find this project useful, don't forget to give it a star!

💡 *Built with Java, Spring Boot, and a passion for backend development.*
