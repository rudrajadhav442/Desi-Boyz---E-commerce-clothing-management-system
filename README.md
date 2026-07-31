👕 Desi Boyz – E-Commerce Clothing Store Management System

Desi Boyz is a desktop-based e-commerce and clothing store management application developed using Python, CustomTkinter, and SQLite. The system provides a complete solution for managing products, customers, shopping carts, orders, inventory, payments, business information, and sales reports.

The application includes separate interfaces for Customers and Administrators, making it suitable for managing the complete workflow of an online clothing store.

🚀 Features
👤 Customer Module
Customer Registration and Login
Browse available products
Search products by name, category, and description
Filter products by category
View product details
Add products to cart
Increase/decrease cart quantity
Automatic stock availability checking
Remove products from cart
Clear shopping cart
Checkout and place orders
Select payment method
Automatic subtotal calculation
Automatic delivery charge calculation
Order confirmation
View personal order history
View individual order details
👨‍💼 Admin Module
Secure Admin Dashboard
View total revenue
View total products
View total orders
View total customers
Add new products
Update existing products
Delete products
Manage product stock
Add multiple product images
Search products
Manage customer records
Search customers
Delete customer records
View all customer orders
Search orders
View order details
Update order status
Track low-stock products
View best-selling products
Generate sales summary
Manage business details
📦 Inventory Management

The system provides inventory management functionality that automatically handles product stock.

When a customer places an order:

Product stock is checked.
The system verifies product availability.
The order is created.
Order items are stored.
Product stock is automatically reduced.
The customer's cart is cleared.

The system also prevents customers from adding more products to the cart than the available stock.

🛒 Shopping Cart

The cart system supports:

Add to cart
Remove from cart
Increase quantity
Decrease quantity
Stock validation
Automatic quantity management
Empty cart handling
📋 Order Management

Each order stores:

Customer name
Phone number
Address
Payment method
Order items
Product price
Product quantity
Item subtotal
Order subtotal
Delivery charge
Final order total
Order status
Order date and time
Order Status

Orders can be managed using different statuses:

Pending
Confirmed
Processing
Shipped
Delivered
Cancelled
📊 Admin Dashboard

The Admin Dashboard provides an overview of the store's performance.

It displays:

💰 Total Revenue
📦 Total Products
🛒 Total Orders
👥 Total Customers
⚠️ Low Stock Alerts
🛍️ Recent Orders
📈 Sales Information

The dashboard allows the administrator to quickly access different modules of the application.

🗄️ Database

The project uses SQLite as its database.

The database contains the following major tables:

Table	Purpose
users	Stores customer and admin accounts
products	Stores product information
product_images	Stores multiple product images
cart	Stores shopping cart items
orders	Stores customer orders
order_items	Stores individual items in each order
business_details	Stores store and business information

The application also includes database initialization and migration functionality to support changes in the database structure.

🏗️ Project Architecture

The project follows a modular structure that separates the user interface, database operations, and application services.

DesiBoyz/
│
├── database/
│   └── desiboyz.db
│
├── gui/
│   ├── admin_dashboard.py
│   ├── product_management.py
│   ├── admin_orders.py
│   ├── customer_management.py
│   ├── sales_reports.py
│   └── order_history.py
│
├── services/
│   └── database.py
│
├── assets/
│   └── images/
│
├── main.py
│
├── requirements.txt
│
└── README.md

The exact structure may differ depending on your final project organization.

🛠️ Technologies Used
Programming Language
Python
GUI Framework
CustomTkinter
Tkinter
Database
SQLite
Libraries
sqlite3
os
datetime
customtkinter
tkinter
⚙️ Installation
1. Clone the Repository
git clone https://github.com/your-username/desi-boyz.git
2. Open the Project
cd desi-boyz
3. Install Dependencies
pip install -r requirements.txt

If you do not have a requirements.txt file, install CustomTkinter:

pip install customtkinter
4. Run the Application
python main.py

The SQLite database will be automatically created and initialized when the application starts.

🔐 Security Note

For a production deployment, the following security improvements are recommended:

Password hashing using bcrypt or werkzeug.security
Role-based access control
Secure session management
Input validation
Protection against SQL injection using parameterized queries
Secure payment gateway integration
Environment variables for sensitive configuration

The current project is designed primarily as an academic/demo application.

📸 Screenshots

Add screenshots of your project here.

Customer Login
[ Add Screenshot Here ]
Customer Product Page
[ Add Screenshot Here ]
Shopping Cart
[ Add Screenshot Here ]
Order History
[ Add Screenshot Here ]
Admin Dashboard
[ Add Screenshot Here ]
Product Management
[ Add Screenshot Here ]
Order Management
[ Add Screenshot Here ]
Sales Reports
[ Add Screenshot Here ]
🔄 Application Workflow
Customer
   │
   ▼
Register / Login
   │
   ▼
Browse Products
   │
   ▼
Search / Filter
   │
   ▼
Add to Cart
   │
   ▼
Check Stock
   │
   ▼
Checkout
   │
   ▼
Select Payment Method
   │
   ▼
Create Order
   │
   ├──► Store Order Details
   │
   ├──► Store Order Items
   │
   ├──► Reduce Product Stock
   │
   └──► Clear Cart
   │
   ▼
Order History
🎯 Future Improvements

The following features can be added in future versions:

Online payment gateway integration
Razorpay / Stripe integration
Product reviews and ratings
Wishlist functionality
Customer profile management
Product variants with individual stock
Size and color-wise inventory
Email order notifications
SMS notifications
PDF invoice generation
Product recommendations using AI
Cloud database integration
Web-based version using Django or Flask
REST API integration
Docker deployment
Automated testing
📈 Future Scope

The project can be extended from a desktop-based application into a complete production-ready e-commerce platform.

The system can be migrated to a web architecture using Django/Flask for the backend and a modern frontend framework. A cloud-hosted database and online payment gateway can also be integrated to support real-world e-commerce operations.

👨‍💻 Author

Rudra Jadhav

Computer Science / Computer Engineering Student

Skills Demonstrated
Python Development
GUI Development
Object-Oriented Programming
SQLite Database Management
CRUD Operations
Database Design
Inventory Management
E-Commerce Workflow
Order Management
Software Architecture
⭐ Project Highlights

Desi Boyz demonstrates the development of a complete clothing store management ecosystem with customer shopping functionality and an administrative management system. The project integrates GUI development, database management, inventory control, cart operations, order processing, and sales analytics into a single application.

💡 My recommendation for your GitHub

Don't upload only this README. For a strong GitHub project, add:

Professional project logo/banner
Screenshots or GIF of the application
requirements.txt
.gitignore
Clean project folder structure
Database schema/ER diagram
Installation instructions
Demo credentials (if applicable)
Features list
Future improvements

Also, don't upload desiboyz.db if it contains real customer data. Add the database file to .gitignore and let the application create a fresh database automatically.
