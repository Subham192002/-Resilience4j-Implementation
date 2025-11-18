# Spring Boot Microservice – Resilience4j (Circuit Breaker & Retry) with H2 Database

This project demonstrates a fault-tolerant microservice built with Spring Boot, implementing **Resilience4j Circuit Breaker** and **Retry** patterns. The service communicates with an external Orders API using `RestTemplate` and includes a fallback mechanism to maintain availability when the downstream service fails. An in-memory H2 database is used for lightweight development and testing.

---

## 🚀 Features

- REST API for retrieving orders with optional category filtering  
- External API integration using `RestTemplate`  
- Resilience4j **Circuit Breaker** for fault isolation  
- Resilience4j **Retry** for automatic retry handling  
- Centralized fallback method for downstream failures  
- Structured logging using SLF4J  
- In-memory H2 database with web console access  
- Clean and maintainable Spring Boot architecture

---

## 📁 REST Endpoint

### **GET `/user-service/displayOrders?category={category}`**

- Fetches order data from an external service  
- Retries failed calls automatically  
- Opens the circuit breaker when repeated errors occur  
- Utilizes fallback logic when the main call is unavailable  

---

## 🗄️ H2 Database

The service uses an in-memory H2 database.  
A browser-based console is available at: http://localhost:9191/h2


Default credentials:

- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: *(empty)*

---

## 🧩 Technologies Used

- Java 17  
- Spring Boot  
- Resilience4j (Circuit Breaker & Retry)  
- RestTemplate  
- H2 Database  
- Lombok  
- SLF4J Logging  
- Maven  

---

## ▶️ Running the Application

Build and start the application:

```sh
mvn clean install
mvn spring-boot:run



