# 🛒 ShopEasy - E-Commerce Web Application with Razorpay Payment Gateway

## 📌 Project Overview

ShopEasy is a full-stack E-Commerce Web Application developed using Django MVT Architecture. The application allows users to browse products, register and login, add products to a shopping cart, make secure online payments using Razorpay, and view order history.

This project demonstrates real-world e-commerce functionalities including authentication, cart management, payment gateway integration, order processing, and database management.

---

## 🚀 Features

### User Features

* User Registration
* User Login & Logout
* Product Listing
* Product Details Page
* Add to Cart
* Remove from Cart
* Cart Count Display
* Razorpay Payment Gateway Integration
* Payment Success Page
* My Orders Page
* Responsive User Interface

### Admin Features

* Admin Dashboard
* Add Products
* Update Products
* Delete Products
* Manage Orders
* User Management

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* Bootstrap 5
* JavaScript

### Backend

* Python
* Django (MVT Architecture)

### Database

* SQLite3

### Payment Gateway

* Razorpay API

### Version Control

* Git
* GitHub

---

## 📂 Project Structure

```text
ecommerce_project/
│
├── ecommerce_project/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│
├── store/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── product_detail.html
│   ├── cart.html
│   ├── checkout.html
│   ├── login.html
│   ├── register.html
│   ├── success.html
│   └── orders.html
│
├── static/
│   └── css/
│       └── style.css
│
├── media/
│
├── db.sqlite3
├── manage.py
└── requirements.txt
```

---

## 🔐 Authentication Module

* User Registration
* Secure Login
* Logout Functionality
* Session Management

---

## 🛒 Shopping Cart Module

* Add Products to Cart
* Remove Products from Cart
* View Cart Items
* Cart Count Display
* Session-Based Cart Storage

---

## 💳 Razorpay Payment Integration

* Razorpay Test Mode
* Secure Payment Processing
* Order Creation
* Payment Success Handling

---

## 📦 Order Management

* Save Orders After Successful Payment
* View Order History
* Order Status Tracking
* Purchase Date Recording

---

# ▶️ Installation & Setup Guide

## Step 1: Clone Repository

```bash
git clone https://github.com/your-username/shopeasy-django-ecommerce.git

cd shopeasy-django-ecommerce
```

---

## Step 2: Create Virtual Environment

```bash
python -m venv venv
```

---

## Step 3: Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Step 4: Install Dependencies

```bash
pip install django

pip install pillow

pip install razorpay
```

Or:

```bash
pip install -r requirements.txt
```

---

## Step 5: Apply Database Migrations

```bash
python manage.py makemigrations

python manage.py migrate
```

---

## Step 6: Create Superuser

```bash
python manage.py createsuperuser
```

Example:

```text
Username : admin
Email    : admin@gmail.com
Password : ********
```

---

## Step 7: Configure Razorpay API Keys

Open:

```python
store/views.py
```

Update:

```python
RAZORPAY_KEY_ID = "YOUR_RAZORPAY_KEY_ID"

RAZORPAY_KEY_SECRET = "YOUR_RAZORPAY_SECRET_KEY"
```

Replace with your Razorpay Test Keys.

---

## Step 8: Run Server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

## Step 9: Open Admin Panel

```text
http://127.0.0.1:8000/admin
```

Login using superuser credentials.

---

## Step 10: Add Sample Data

### Categories

```text
Electronics
Fashion
Books
```

### Products

```text
Laptop
Mobile
Headphones
```

Upload product images through the admin panel.

---

# 🧪 Testing Payment

## Test Card

```text
Card Number : 4111 1111 1111 1111
Expiry Date : Any Future Date
CVV         : 123
Name        : Test User
```

## Test UPI

```text
success@razorpay
```

---

# 📸 Application Workflow

```text
Home Page
   ↓
Product Details
   ↓
Add To Cart
   ↓
Cart
   ↓
Checkout
   ↓
Razorpay Payment
   ↓
Payment Success
   ↓
My Orders
```

---

# 🎯 Learning Outcomes

* Django MVT Architecture
* CRUD Operations
* SQLite Database Management
* Authentication System
* Session Management
* Shopping Cart Development
* Payment Gateway Integration
* Order Management System
* Bootstrap Responsive Design
* Real-World E-Commerce Workflow

---

# 📈 Future Enhancements

* Product Search
* Category Filtering
* Wishlist Feature
* Product Reviews & Ratings
* Email Notifications
* Invoice Generation
* Cloud Deployment
* Admin Analytics Dashboard

---

# 🚀 GitHub Commands

```bash
git init

git add .

git commit -m "Initial Django E-Commerce Project"

git branch -M main

git remote add origin YOUR_GITHUB_REPOSITORY_URL

git push -u origin main
```

---

# 👨‍💻 Developer

Praveen Kumar

Python Full Stack Developer & Trainer

---

# 📄 License

This project is developed for educational, internship, and learning purposes.
