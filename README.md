# 📝 ThoughtAppBackend

A RESTful backend API for a Thought & Journal application built with **Java**, **Spring Boot**, and **MongoDB**. It provides secure authentication, user management, and CRUD operations for personal journal entries.

---

## 🚀 Features

- 🔐 User Registration & Authentication
- 👤 User Profile Management
- 📖 Create, Read, Update & Delete Journal Entries
- 🌍 Public APIs
- 🛡️ Spring Security Authentication
- 💾 MongoDB Integration
- ⚡ RESTful API Architecture
- 📦 Layered Architecture (Controller → Service → Repository)

---

## 🛠 Tech Stack

- Java 17
- Spring Boot
- Spring Security
- Spring Data MongoDB
- MongoDB
- Maven
- REST APIs

---

## 📂 Project Structure

```
src
├── controller
├── service
├── repository
├── entity
├── dto
├── config
├── utils
└── resources
```

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/Adarshsingh99/ThoughtAppBackend.git
cd ThoughtAppBackend
```

### 2. Configure MongoDB

Update `application.properties`

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/thoughtapp
```

If using MongoDB Atlas

```properties
spring.data.mongodb.uri=YOUR_MONGODB_ATLAS_URI
```

---

### 3. Build Project

```bash
./mvnw clean install
```

Windows

```bash
mvnw.cmd clean install
```

---

### 4. Run Application

```bash
./mvnw spring-boot:run
```

or

```bash
java -jar target/ThoughtAppBackend.jar
```

Application runs on

```
http://localhost:8080
```

---

# 📌 API Endpoints

## Authentication

### Register User

```
POST /public/signup
```

Request

```json
{
    "username":"adarsh",
    "password":"password123"
}
```

---

### Login

```
POST /login
```

---

## Journal APIs

### Create Journal

```
POST /journal
```

```json
{
    "title":"My First Thought",
    "content":"Today I learned Spring Boot."
}
```

---

### Get All Journals

```
GET /journal
```

---

### Get Journal By Id

```
GET /journal/{id}
```

---

### Update Journal

```
PUT /journal/{id}
```

---

### Delete Journal

```
DELETE /journal/{id}
```

---

## 👤 User APIs

```
GET /user
PUT /user
DELETE /user
```

---

## 🔒 Security

- Spring Security
- Password Encryption
- Authenticated Endpoints
- Public APIs separated from protected APIs

---

## 🧪 Testing

You can test APIs using:

- Postman
- Thunder Client
- Insomnia

---

## 📷 Future Improvements

- JWT Authentication
- Email Verification
- Swagger Documentation
- Docker Support
- Unit Testing
- Role-Based Authorization
- Refresh Tokens

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a branch

```bash
git checkout -b feature/new-feature
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push changes

```bash
git push origin feature/new-feature
```

5. Create a Pull Request

---

## ⭐ Support

If you found this project useful, consider giving it a **Star ⭐** on GitHub.

---

## 👨‍💻 Author

**Adarsh Singh**

GitHub:
https://github.com/Adarshsingh99

LinkedIn:
https://www.linkedin.com/in/adarshsingh99

---

## 📄 License

This project is licensed under the MIT License.
