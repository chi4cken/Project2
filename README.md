# Task 2 – Spring Boot REST API (Product Management)

## 📌 Project Overview

This project is the second task of the Spring Framework assignment.  
It is a **RESTful API** built with **Java and Spring Boot**, focused entirely on the backend layer.

The application provides CRUD operations for managing products and demonstrates:
- REST API design
- Layered architecture (Controller, Service, Repository)
- Exception handling
- Swagger (OpenAPI) documentation
- In-memory and H2 database usage
- JSON-based communication tested with Postman and Swagger UI
---

## 🛠 Technologies Used

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database
- Swagger / OpenAPI
- Maven

---

## 📂 Project Structure


---

## ▶️ How to Run the Application

1. Open the project in IntelliJ IDEA
2. Make sure Maven dependencies are loaded
3. Run the application using:
   ```bash
   ./mvnw spring-boot:run

http://localhost:8080

http://localhost:8080/swagger-ui/index.html

http://localhost:8080/v3/api-docs

Endpoint: 1
POST `/api/v1/products`

Each string (`string1`, `string2`, `string3`) was sent as a separate POST request in JSON format.

Example request body:
json
{
  "name": "string1"
}

> Screenshot *![screenshot1.png](screenshots/screenshot1.png)

Endpoint: 2
POST `/api/v1/products`

Each string (`string1`, `string2`, `string3`) was sent as a separate POST request in JSON format.

Example request body:
json
{
  "name": "string1"
}

4️⃣ Deleting a Product > Screenshot *![screenshot2.png](screenshots/screenshot2.png)


Endpoint: 3
DELETE /api/v1/products/3

The product with id = 3 was deleted from the system.

Response status:

> Screenshot *![screenshot3.png](screenshots/screenshot3.png)

5️⃣ Updating a Product

Endpoint: 4
PUT /api/v1/products/4

The product with id = 4 was updated using the PUT method.

Example request body:

{
  "name": "updated-string"
}

> Screenshot *![screenshot4.png](screenshots/screenshot4.png)


Response status: 5

200 OK

📸 Screenshot 5 – PUT request for product with ID = 4

6️⃣ Retrieving All Products After Modifications

> Screenshot *![screenshot5.png](screenshots/screenshot5.png)


Endpoint: 6
GET /api/v1/products

After deleting and updating products, the GET ALL endpoint was executed to verify the final state of the data.
All remaining string values were correctly returned in the response.

Response status: 

200 OK

📸 Screenshot 6 – GET ALL products after changes

7️⃣ Database View (H2 Console)

The database state after all operations was presented using the H2 Console.
The stored records reflect the performed POST, PUT and DELETE operations.

> Screenshot *![screenshot6.png](screenshots/screenshot6.png)


H2 Console:
http://localhost:8080/console

📸 Screenshot 7 – H2 database content

> Screenshot *![screenshot7.png](screenshots/screenshot7.png)


8️⃣ JSON Response Representation

A raw JSON response returned by the API was shown to present the structure of the data exchanged between the client and the server.

📸 Screenshot 8 – JSON response format

> Screenshot *![screenshot8.png](screenshots/screenshot8.png)


http://localhost:8080/console

jdbc:h2:mem:testdb

✅ Summary

The full REST API workflow was demonstrated using Swagger UI:

creating resources,

retrieving all and single resources,

updating existing data,

deleting data,

verifying results in the database and JSON responses.

All endpoints work correctly and follow REST principles and proper HTTP status codes.