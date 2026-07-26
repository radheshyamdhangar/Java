# Spring Boot CRUD Application

A RESTful CRUD (Create, Read, Update, Delete) application built using Java and Spring Boot.

---

## 🚀 Tech Stack

- **Java** 17+
- **Spring Boot**
- **Spring Data JPA**
- **Spring Web**
- **H2 Database / MySQL** (configured via `application.properties`)
- **Maven**

---

## 🛠️ Features

- **Create:** Register/Add new records.
- **Read:** Fetch all records or a specific record by ID.
- **Update:** Modify existing records.
- **Delete:** Remove records by ID.

---

## 📌 API Endpoints

| HTTP Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/items` | Retrieve all items |
| `GET` | `/api/v1/items/{id}` | Retrieve item by ID |
| `POST` | `/api/v1/items` | Create a new item |
| `PUT` | `/api/v1/items/{id}` | Update an existing item |
| `DELETE` | `/api/v1/items/{id}` | Delete an item by ID |

---

## 💻 Getting Started

### Prerequisites

- [JDK 17 or higher](https://www.oracle.com/java/technologies/downloads/)
- [Maven](https://maven.apache.org/)

### Setup & Execution

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/radheshyamdhangar/Java.git](https://github.com/radheshyamdhangar/Java.git)
   cd Java
