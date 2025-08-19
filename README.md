# REST API for an E-Commerce Application

This project is a **RESTful API for an E-Commerce platform**, designed and implemented using Java and Spring Boot.  
It provides all the fundamental **CRUD operations** required for an online marketplace, with **secure user authentication and validation** at every step.  

---

## E-R Diagram for the Application

![E-R Diagram](./ER%20Diagram/E-Commerce%20API%20ER%20Diagram.jpeg?raw=true)

---

## Tech Stack

* Java  
* Spring Framework  
* Spring Boot  
* Spring Data JPA  
* Hibernate  
* MySQL  

---

## Modules

* **Login & Logout Module**  
* **Seller Module**  
* **Customer Module**  
* **Product Module**  
* **Cart Module**  
* **Order Module**  

---

## Features

* **Authentication & Validation** with session tokens (valid for 1 hour).  
* **Seller Features**:  
  * Add, update, and delete products (only for authenticated sellers).  
  * Access customer and order details.  
* **Customer Features**:  
  * Register and log in to obtain a session token.  
  * Browse products, add them to the cart, and place orders.  
  * Access personal orders, cart, and account details.  

---

## Installation & Run

1. Clone the repository.  
2. Update database configuration in `application.properties`:  

```properties
server.port=8009
spring.datasource.url=jdbc:mysql://localhost:3306/ecommercedb
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=root
```

3. Run the application using:  

```bash
mvn spring-boot:run
```

---

## API Root Endpoint

`https://localhost:8009/`  

Swagger UI:  
`http://localhost:8009/swagger-ui/index.html#/`  

---

## API Module Endpoints

### Login & Logout Module
* `POST /register/customer` : Register a new customer  
* `POST /login/customer` : Log in customer with mobile & password  
* `POST /logout/customer` : Log out customer using session token  
* `POST /register/seller` : Register a new seller  
* `POST /login/seller` : Log in seller  
* `POST /logout/seller` : Log out seller using session token  

---

### Customer Module
* `GET /customer/current` : Get current logged-in customer  
* `GET /customer/orders` : Get customer order history  
* `GET /customers` : Get all customers  
* `PUT /customer` : Update logged-in customer  
* `PUT /customer/update/password` : Update customer password  
* `PUT /customer/update/card` : Update credit card details  
* `PUT /customer/update/address?type=home` : Update home address  
* `PUT /customer/update/credentials` : Update email & mobile number  
* `DELETE /customer` : Delete logged-in customer  
* `DELETE /customer/delete/address?type=home` : Delete home address  

---

### Seller Module
* `GET /seller/{sellerid}` : Get seller by ID  
* `GET /seller/current` : Get current logged-in seller  
* `GET /sellers` : Get all sellers  
* `POST /addseller` : Add new seller  
* `PUT /seller` : Update seller details  
* `PUT /seller/update/password` : Update seller password  
* `PUT /seller/update/mobile` : Update seller mobile number  
* `DELETE /seller/{sellerid}` : Delete seller by ID  

---

### Product Module
* `GET /product/{id}` : Get product by ID  
* `GET /products` : Get all products  
* `GET /products/{category}` : Get products by category  
* `GET /products/seller/{id}` : Get products of a seller  
* `POST /products` : Add new product  
* `PUT /products` : Update product details  
* `PUT /products/{id}` : Update product quantity  
* `DELETE /product/{id}` : Delete product by ID  

---

### Cart Module
* `GET /cart` : Get all items in cart  
* `POST /cart/add` : Add item to cart  
* `DELETE /cart` : Remove item from cart  
* `DELETE /cart/clear` : Clear entire cart  

---

### Order Module
* `GET /orders/{id}` : Get order by ID  
* `GET /orders` : Get all orders  
* `GET /orders/by/date` : Get orders by date (DD-MM-YYYY)  
* `POST /order/place` : Place order based on cart items  
* `PUT /orders/{id}` : Update a pending order  
* `DELETE /orders/{id}` : Cancel an order  

---

## Sample API Response (Customer Login)

**Endpoint:**  
`POST   localhost:8009/login/customer`  

**Request Body:**  

```json
{
  "mobileId": "9999999999",
  "password": "shyam123456"
}
```

**Response:**  

```json
{
  "sessionId": 23,
  "token": "customer_0ad57094",
  "userId": 19,
  "userType": "customer",
  "sessionStartTime": "2022-06-10T10:48:20.0109626",
  "sessionEndTime": "2022-06-10T11:48:20.0109626"
}
```
