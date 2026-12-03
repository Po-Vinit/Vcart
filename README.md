# 🛒 VCart – Online Shopping Website

VCart is a full-stack e-commerce web application developed using Java, Spring Boot, MySQL, HTML, CSS, and JavaScript. It provides a platform where customers can browse products, register, log in, add products to their cart, and place orders. Admins can manage products and their prices.

## 🚀 Features

### 👤 Customer Features

- User Registration and Login
- Secure Authentication using JWT
- Browse and View Products
- Add Products to Cart
- Checkout and Place Orders
- View Orders

### 🔐 Admin Features

- Admin Login
- Add New Products
- Update Product Details
- Delete Products
- Manage Product Prices

## 🛠️ Technologies Used

| Technology            | Purpose                |
| --------------------- | ---------------------- |
| Java 17               | Backend Programming    |
| Spring Boot           | Backend Framework      |
| Spring Data JPA       | Database Operations    |
| Spring Security / JWT | Authentication         |
| MySQL                 | Database               |
| HTML                  | Frontend Structure     |
| CSS                   | Frontend Styling       |
| JavaScript            | Frontend Functionality |
| Maven                 | Dependency Management  |
| Git & GitHub          | Version Control        |

## 📁 Project Structure

```text
VCart/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── products.html
│   ├── product.html
│   ├── cart.html
│   ├── checkout.html
│   ├── orders.html
│   ├── admin.html
│   ├── script.js
│   └── style.css
│
├── src/
│   └── main/
│       ├── java/Vcart/
│       │   ├── controller/
│       │   ├── entity/
│       │   ├── repository/
│       │   ├── service/
│       │   ├── Security/
│       │   └── Exception/
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
├── Dockerfile
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Po-Vinit/VCart.git
```

### 2. Open the Project

```bash
cd VCart
```

### 3. Configure MySQL

- Create a MySQL database named `vcart`.
- Configure your database URL, username, and password in `application.properties`.
- Never upload actual database passwords or secret keys to GitHub.

### 4. Run the Backend

Make sure Java 17 and Maven are installed.

```bash
mvn spring-boot:run
```

### 5. Run the Frontend

Open `frontend/index.html` in your browser.

Make sure the backend is running and the frontend API configuration points to the correct backend URL.

## 🎯 Project Objective

The objective of VCart is to understand and implement full-stack web development concepts, including REST APIs, database connectivity, authentication, CRUD operations, and frontend-backend integration.

## 🔮 Future Improvements

- Online Payment Gateway Integration
- Product Search and Filtering
- Product Reviews and Ratings
- Order Tracking
- Improved UI and User Experience

## 👨‍💻 Developer

**Vinit Patel**

GitHub: [Po-Vinit](https://github.com/Po-Vinit)

---

⭐ If you find this project useful, consider giving it a star!
