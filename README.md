<div align="center">

# 🛍️ TokoNyaDia - E-Commerce REST API

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.15-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-11-orange.svg)](https://www.oracle.com/java/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**A Modern E-Commerce Backend API built with Spring Boot**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [API Documentation](#-api-documentation) • [Contact](#-connect-with-me)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Database Setup](#-database-setup)
- [Configuration](#-configuration)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Project Structure](#-project-structure)
- [Connect With Me](#-connect-with-me)
- [License](#-license)

---

## 🎯 About

**TokoNyaDia** is a robust and scalable RESTful API for e-commerce applications built with Spring Boot. This project provides a complete backend solution for managing online stores, products, customers, and orders with secure JWT-based authentication.

### Key Highlights

- 🔐 **Secure Authentication** - JWT-based authentication and authorization
- 🏪 **Multi-Store Support** - Manage multiple stores within a single platform
- 📦 **Product Management** - Complete CRUD operations for products with dynamic pricing
- 👥 **Customer Management** - User registration and profile management
- 🛒 **Order Processing** - Full order lifecycle management
- 📊 **RESTful Design** - Clean and intuitive API endpoints
- 🗄️ **Database Integration** - MySQL with JPA/Hibernate ORM

---

## ✨ Features

### 🏬 Store Management
- Create, read, update, and delete stores
- Store profile and information management
- Multi-store support for sellers

### 📦 Product Management
- Complete product CRUD operations
- Product categorization
- Dynamic pricing management
- Product inventory tracking

### 👤 Customer Management
- Customer registration and authentication
- Profile management
- Customer order history

### 🛒 Order Management
- Shopping cart functionality
- Order creation and processing
- Order detail tracking
- Order status management

### 🔒 Security Features
- JWT-based authentication
- Role-based access control (RBAC)
- Secure password encryption
- Protected API endpoints

---

## 🛠️ Tech Stack

### Backend Framework
- **Spring Boot 2.7.15** - Main application framework
- **Spring Data JPA** - Data persistence layer
- **Spring Security** - Authentication and authorization
- **Spring Web** - RESTful API development
- **Spring Validation** - Input validation

### Database
- **MySQL** - Primary relational database
- **Hibernate** - ORM implementation

### Security
- **JWT (JSON Web Tokens)** - Token-based authentication
- **BCrypt** - Password encryption

### Development Tools
- **Maven** - Dependency management and build tool
- **Lombok** - Reduce boilerplate code
- **Spring DevTools** - Development productivity

### Java Version
- **Java 11** - LTS version

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- ☕ **Java JDK 11** or higher
- 🗄️ **MySQL 8.0** or higher
- 🔧 **Maven 3.6+** (or use the included Maven wrapper)
- 📝 **IDE** (IntelliJ IDEA, Eclipse, or VS Code recommended)
- 🐙 **Git** for version control

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ketsar28/tokonyadia.git
cd tokonyadia
```

### 2. Configure MySQL Database

Create a new MySQL database:

```sql
CREATE DATABASE tokonyadiadb;
```

### 3. Update Application Properties

Edit `src/main/resources/application.properties`:

```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/tokonyadiadb
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA/Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

# JWT Configuration
jwt.secret=your_jwt_secret_key_here
jwt.expiration=86400000

# Server Configuration
server.port=8080
```

### 4. Install Dependencies

Using Maven Wrapper (recommended):
```bash
./mvnw clean install
```

Or using Maven:
```bash
mvn clean install
```

---

## 🗄️ Database Setup

### Option 1: Automatic Setup (Recommended)

The application uses Hibernate's `ddl-auto=update` which will automatically create tables based on your entities. Just run the application, and tables will be created automatically.

### Option 2: Manual Setup

If you prefer manual control, you can refer to the `database.sql` file for table structures and run them manually:

```bash
mysql -u your_username -p tokonyadiadb < database.sql
```

### Database Tables

The application creates the following main tables:

- `m_user_credential` - User authentication data
- `m_role` - User roles
- `m_customer` - Customer information
- `m_seller` - Seller information
- `m_store` - Store details
- `m_product` - Product information
- `m_product_price` - Product pricing
- `m_order` - Order headers
- `m_order_detail` - Order line items

---

## ⚙️ Configuration

### JWT Configuration

Configure JWT settings in `application.properties`:

```properties
# JWT Secret Key (use a strong, random key in production)
jwt.secret=mySecretKeyForJWTTokenGenerationAndValidation

# JWT Expiration Time (in milliseconds)
# 86400000 ms = 24 hours
jwt.expiration=86400000
```

### Logging Configuration

Configure logging levels:

```properties
logging.level.root=INFO
logging.level.com.enigma.tokonyadia=DEBUG
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate=INFO
```

---

## 🏃‍♂️ Running the Application

### Development Mode

Using Maven Wrapper:
```bash
./mvnw spring-boot:run
```

Or using Maven:
```bash
mvn spring-boot:run
```

### Production Mode

Build the JAR file:
```bash
./mvnw clean package
```

Run the JAR:
```bash
java -jar target/tokonyadia-project-0.0.1-SNAPSHOT.jar
```

The application will start on `http://localhost:8080`

---

## 📚 API Documentation

### Base URL
```
http://localhost:8080
```

### Authentication Endpoints

#### Register New User
```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "password": "securePassword123",
  "email": "john@example.com"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "john_doe",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400000
}
```

### Customer Endpoints

#### Get All Customers
```http
GET /api/customers
Authorization: Bearer {token}
```

#### Get Customer by ID
```http
GET /api/customers/{id}
Authorization: Bearer {token}
```

#### Create Customer
```http
POST /api/customers
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+6281234567890",
  "address": "Jakarta, Indonesia"
}
```

#### Update Customer
```http
PUT /api/customers/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "John Doe Updated",
  "email": "john.updated@example.com",
  "phone": "+6281234567890",
  "address": "Bandung, Indonesia"
}
```

#### Delete Customer
```http
DELETE /api/customers/{id}
Authorization: Bearer {token}
```

### Store Endpoints

#### Get All Stores
```http
GET /api/stores
Authorization: Bearer {token}
```

#### Create Store
```http
POST /api/stores
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "My Awesome Store",
  "phone": "+6281234567890",
  "address": "Jakarta, Indonesia"
}
```

### Product Endpoints

#### Get All Products
```http
GET /api/products
Authorization: Bearer {token}
```

#### Get Product by ID
```http
GET /api/products/{id}
Authorization: Bearer {token}
```

#### Create Product
```http
POST /api/products
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Laptop Gaming",
  "description": "High-end gaming laptop",
  "price": 15000000,
  "stock": 10,
  "storeId": "store-uuid"
}
```

#### Update Product
```http
PUT /api/products/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Laptop Gaming Pro",
  "description": "Updated description",
  "price": 16000000,
  "stock": 8
}
```

#### Delete Product
```http
DELETE /api/products/{id}
Authorization: Bearer {token}
```

### Order Endpoints

#### Get All Orders
```http
GET /api/orders
Authorization: Bearer {token}
```

#### Get Order by ID
```http
GET /api/orders/{id}
Authorization: Bearer {token}
```

#### Create Order
```http
POST /api/orders
Authorization: Bearer {token}
Content-Type: application/json

{
  "customerId": "customer-uuid",
  "orderDetails": [
    {
      "productId": "product-uuid",
      "quantity": 2
    },
    {
      "productId": "product-uuid-2",
      "quantity": 1
    }
  ]
}
```

### Common Response Format

All API responses follow this structure:

**Success Response:**
```json
{
  "statusCode": 200,
  "message": "Success",
  "data": { ... },
  "paging": {
    "page": 1,
    "size": 10,
    "totalPages": 5,
    "totalElements": 50
  }
}
```

**Error Response:**
```json
{
  "statusCode": 400,
  "message": "Error message description",
  "errors": ["Validation error details"]
}
```

---

## 📁 Project Structure

```
tokonyadia/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── enigma/
│   │   │           └── tokonyadia/
│   │   │               ├── controller/          # REST Controllers
│   │   │               │   ├── CustomerController.java
│   │   │               │   ├── OrderController.java
│   │   │               │   ├── ProductController.java
│   │   │               │   └── StoreController.java
│   │   │               ├── entity/              # JPA Entities
│   │   │               │   ├── Customer.java
│   │   │               │   ├── Order.java
│   │   │               │   ├── Product.java
│   │   │               │   └── Store.java
│   │   │               ├── model/               # DTOs
│   │   │               │   ├── request/         # Request DTOs
│   │   │               │   └── response/        # Response DTOs
│   │   │               ├── repository/          # JPA Repositories
│   │   │               │   ├── CustomerRepository.java
│   │   │               │   ├── OrderRepository.java
│   │   │               │   ├── ProductRepository.java
│   │   │               │   └── StoreRepository.java
│   │   │               ├── service/             # Business Logic
│   │   │               │   ├── impl/            # Service Implementations
│   │   │               │   └── interfaces/      # Service Interfaces
│   │   │               ├── security/            # Security Configuration
│   │   │               └── TokonyadiaApplication.java
│   │   └── resources/
│   │       ├── application.properties           # App Configuration
│   │       └── static/
│   └── test/                                    # Unit & Integration Tests
├── .gitignore
├── database.sql                                 # Database Scripts
├── pom.xml                                      # Maven Dependencies
├── mvnw                                         # Maven Wrapper (Unix)
├── mvnw.cmd                                     # Maven Wrapper (Windows)
└── README.md
```

---

## 🚀 Deployment

### Docker Deployment (Optional)

Create a `Dockerfile`:

```dockerfile
FROM openjdk:11-jdk-slim
VOLUME /tmp
COPY target/tokonyadia-project-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

Build and run:
```bash
docker build -t tokonyadia-api .
docker run -p 8080:8080 tokonyadia-api
```

---

## 🧪 Testing

Run tests using Maven:

```bash
./mvnw test
```

Run with coverage:
```bash
./mvnw clean test jacoco:report
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🐛 Known Issues & Roadmap

### Known Issues
- [ ] Pagination optimization for large datasets
- [ ] File upload for product images

### Roadmap
- [ ] Add product image upload functionality
- [ ] Implement product categories
- [ ] Add payment gateway integration
- [ ] Implement email notifications
- [ ] Add product review and rating system
- [ ] Implement real-time order tracking
- [ ] Add analytics and reporting features

---

## 📞 Connect With Me

<div align="center">

### Let's Connect and Collaborate!

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar_Ali-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat_Now-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hi%20Ketsar,%20I%20found%20your%20project%20on%20GitHub!)

</div>

### 👨‍💻 About the Developer

Hi! I'm **Ketsar Ali**, a passionate Full Stack Developer specializing in:

- ☕ Java & Spring Boot Development
- ⚛️ React & Modern Frontend Technologies
- 🗄️ Database Design & Optimization
- 🔐 Security & Authentication Systems
- 🚀 RESTful API Development

Feel free to reach out for:
- 💼 Collaboration opportunities
- 🤝 Open source contributions
- 💡 Technical discussions
- 📧 Project inquiries

---

## 📄 License

```
MIT License

Copyright (c) 2025 Ketsar Ali

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">

### 🌟 Star this repository if you find it helpful!

**Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28/)**

© 2025 Ketsar Ali. All Rights Reserved.

</div>
