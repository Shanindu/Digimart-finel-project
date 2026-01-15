# 🛍️ DigiMart - Multi-Platform E-Commerce Ecosystem

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-ISC-green.svg)
![Node.js](https://img.shields.io/badge/node.js-18%2B-brightgreen.svg)
![React Native](https://img.shields.io/badge/react--native-0.81-blue.svg)

A comprehensive, full-stack e-commerce platform with multiple user roles, real-time features, and advanced business capabilities.

---

## 📋 Table of Contents

- [Features](#-features)
- [Project Architecture](#-project-architecture)
- [Tech Stack](#-tech-stack)
- [Installation & Setup](#-installation--setup)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Database Setup](#-database-setup)
- [Project Structure](#-project-structure)
- [User Roles & Capabilities](#-user-roles--capabilities)
- [Key Features Explained](#-key-features-explained)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)

---

## ✨ Features

### 🏪 **Core E-Commerce**
- Product catalog with advanced filtering and search
- Shopping cart and checkout system
- Order management and tracking
- Inventory management with low-stock alerts
- Product reviews and ratings

### 👥 **Multiple User Roles**
- **Admin**: Full system management, user oversight, analytics
- **Seller/Vendor**: Product management, inventory control, sales analytics
- **Customer**: Browse, purchase, favorite products, order tracking
- **Investor**: Investment opportunities and portfolio tracking
- **Affiliate**: Commission-based sales partnership program

### 💼 **Business Features**
- Real-time order tracking with Socket.io
- Affiliate partner management and commission tracking
- Investor connection requests and investment management
- Sales reports and analytics dashboard
- Vendor partnership system

### 🔐 **Security & Authentication**
- JWT-based authentication
- Role-based access control (RBAC)
- Password hashing with bcryptjs
- Secure file uploads
- Email verification support

### 📱 **Responsive Design**
- Mobile-first React Native Expo app
- Web-compatible API
- Real-time notifications via Socket.io
- Progressive asset loading

---

## 🏗️ Project Architecture

```
DigiMart (Monorepo)
├── Backend (Node.js + Express)
│   └── MySQL Database
└── Frontend (React Native + Expo)
    └── Multiple Platform Support (iOS, Android, Web)
```

---

## 🛠️ Tech Stack

### **Backend**
| Technology | Version | Purpose |
|-----------|---------|---------|
| Node.js | 18+ | Runtime environment |
| Express.js | 5.1.0 | Web framework |
| MySQL | 8.0+ | Database |
| JWT | 9.0.2 | Authentication |
| Socket.io | 4.8.1 | Real-time communication |
| Multer | 2.0.2 | File upload handling |
| Nodemailer | 7.0.6 | Email service |
| Bcryptjs | 3.0.2 | Password hashing |

### **Frontend**
| Technology | Version | Purpose |
|-----------|---------|---------|
| React Native | 0.81.4 | Mobile framework |
| Expo | 54.0.12 | Development platform |
| React Hook Form | 7.62.0 | Form management |
| NativeWind | 4.1.23 | Tailwind CSS for React Native |
| Axios | 1.11.0 | HTTP client |
| React Navigation | 7.1.6 | Navigation library |
| Chart.js | 6.12.0 | Data visualization |

---

## 📦 Installation & Setup

### **Prerequisites**
- Node.js v18 or higher
- MySQL 8.0 or higher
- Git
- Expo CLI (for mobile development)

### **Step 1: Clone the Repository**
```bash
git clone <repository-url>
cd group-15-final_project--main
```

### **Step 2: Install Backend Dependencies**
```bash
cd digiMart-backend
npm install
```

### **Step 3: Install Frontend Dependencies**
```bash
cd ../frontend
npm install
```

### **Step 4: Configure Environment Variables**

Create `.env` file in `digiMart-backend/`:
```env
# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=digimart

# JWT Secret
JWT_SECRET=your_secret_key_change_this

# Email Configuration
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password

# Server Port
PORT=5000

# Admin Credentials
ADMIN_EMAIL=admin@digimart.com
ADMIN_PASSWORD=SuperAdmin123!

# Review Settings
ALLOW_REVIEWS_WITHOUT_PURCHASE=true
```

### **Step 5: Create MySQL Database**
```bash
# The application will create tables automatically on first run
# Ensure MySQL is running and credentials are correct
```

---

## 🚀 Running the Application

### **Option 1: Run Both Frontend & Backend (Development)**

#### **Terminal 1 - Start Backend**
```bash
cd digiMart-backend
npm start
```
Expected output:
```
Server running on port 5000
Database initialized successfully
```

#### **Terminal 2 - Start Frontend (Web)**
```bash
cd frontend
npm start
# Press 'w' for web preview
```

#### **Or Start on Mobile**
```bash
# Terminal 2 - Start Frontend (Mobile)
cd frontend
npm start
# Press 'i' for iOS or 'a' for Android
```

### **Option 2: Using Batch Script**
```bash
# Windows only
./restart-backend.bat
```

---

## 📚 API Documentation

### **Authentication Endpoints**
```
POST   /api/users/register          - Register new user
POST   /api/users/login             - Login user
POST   /api/users/forgot-password   - Request password reset
POST   /api/users/reset-password    - Reset password
```

### **Product Endpoints**
```
GET    /api/products                - Get all products
GET    /api/products/:productId     - Get product details
POST   /api/products/add-product    - Add product (seller)
PUT    /api/products/:productId     - Update product (seller)
PATCH  /api/products/:productId/stock     - Update stock
DELETE /api/products/:productId     - Delete product (seller)
POST   /api/products/:productId/favorite  - Add to favorites
GET    /api/products/user/favorites       - Get user favorites
```

### **Order Endpoints**
```
POST   /api/orders                  - Create order
GET    /api/orders                  - Get user orders
GET    /api/orders/:orderId         - Get order details
PUT    /api/orders/:orderId         - Update order status
GET    /api/orders/tracking/:orderId - Track order
```

### **Review Endpoints**
```
POST   /api/reviews                 - Create review
GET    /api/reviews/:productId      - Get product reviews
PUT    /api/reviews/:reviewId       - Update review
DELETE /api/reviews/:reviewId       - Delete review
```

### **Affiliate Endpoints**
```
GET    /api/affiliates              - Get affiliate info
POST   /api/affiliates              - Become affiliate
GET    /api/affiliates/earnings     - Get commission earnings
POST   /api/affiliates/partners     - Manage partners
```

### **Investor Endpoints**
```
GET    /api/investorConnections     - Get connections
POST   /api/investorConnections     - Request connection
GET    /api/investmentRequests      - Get investment requests
POST   /api/investmentRequests      - Create request
```

### **Admin Endpoints**
```
GET    /api/admin/users             - Get all users
GET    /api/admin/analytics         - Get analytics
PUT    /api/admin/users/:userId     - Update user
DELETE /api/admin/users/:userId     - Delete user
```

---

## 🗄️ Database Setup

### **Database Schema Overview**

```sql
-- Core Tables
users               - User accounts and authentication
sellers             - Seller/vendor information
products            - Product catalog
orders              - Customer orders
order_items         - Individual items in orders
reviews             - Product reviews and ratings

-- Business Tables
affiliates          - Affiliate partners
affiliate_commissions - Commission tracking
investors           - Investor profiles
investor_preferences - Investment preferences
investment_requests - Investment opportunities

-- Supporting Tables
favorites           - User favorite products
connections         - User connections
tracking            - Order tracking history
```

### **Auto-Database Creation**
The backend automatically creates all tables on first run. No manual SQL execution needed!

---

## 📁 Project Structure

### **Backend (`digiMart-backend/`)**
```
digiMart-backend/
├── config/
│   └── database.js           - Database connection & initialization
├── controllers/
│   ├── userController.js     - User authentication & management
│   ├── productController.js  - Product CRUD operations
│   ├── orderController.js    - Order management
│   ├── reviewController.js   - Review management
│   ├── affiliateController.js - Affiliate operations
│   ├── investorConnectionController.js
│   ├── adminController.js    - Admin operations
│   └── ...
├── models/
│   ├── User.js
│   ├── Product.js
│   ├── Order.js
│   ├── Review.js
│   └── ...
├── routes/
│   ├── users.js
│   ├── products.js
│   ├── orders.js
│   ├── reviews.js
│   ├── affiliates.js
│   ├── admin.js
│   └── ...
├── middleware/
│   └── auth.js               - JWT authentication middleware
├── utils/
│   └── upload.js             - File upload utilities
├── database/
│   └── *.sql                 - SQL schema files
├── .env                      - Environment variables
├── package.json
└── server.js                 - Main server entry point
```

### **Frontend (`frontend/`)**
```
frontend/
├── app/
│   ├── index.js              - Home/dashboard
│   ├── login.js              - Login screen
│   ├── register.js           - Registration
│   ├── add-product.js        - Add product (seller)
│   ├── inventory.js          - Inventory management
│   ├── orders.js             - Order management
│   ├── admin/
│   │   ├── adminDashboard.js
│   │   ├── ManageUsers.js
│   │   └── ...
│   ├── customer/
│   │   ├── customerDashboard.js
│   │   ├── cart.js
│   │   ├── checkout.js
│   │   ├── ProductDetail.js
│   │   └── ...
│   ├── seller/
│   │   └── sellerCenter.js
│   ├── affiliate/
│   │   └── affiliateDashboard.js
│   └── investor/
│       └── ...
├── components/
│   ├── NetworkStatus.js      - Network status indicator
│   └── ...
├── config/
│   ├── api.js                - API configuration
│   └── urls.js               - URL endpoints
├── context/
│   └── AuthContext.js        - Authentication context
├── utils/
│   └── affiliate.js          - Affiliate utilities
├── api.js                    - API client setup
├── package.json
└── app.json                  - Expo configuration
```

---

## 👥 User Roles & Capabilities

### **Admin**
- 👨‍💼 Manage all users (view, edit, delete)
- 📊 View system analytics and reports
- 🔐 Manage permissions and roles
- 📋 Monitor orders and transactions
- ⚙️ System configuration

### **Seller/Vendor**
- 📦 Add and manage products
- 📊 Inventory management (track stock)
- 💰 View sales reports
- 📈 Analytics dashboard
- 🏪 Shop management

### **Customer**
- 🔍 Browse and search products
- 🛒 Add to cart and checkout
- ❤️ Favorite products
- 📦 Track orders
- ⭐ Leave reviews and ratings
- 💬 Chat with sellers

### **Investor**
- 💼 Browse investment opportunities
- 📨 Send connection requests
- 💵 Manage portfolio
- 📊 View investment analytics
- 🤝 Track partnerships

### **Affiliate**
- 🔗 Generate referral links
- 💰 Track commissions
- 👥 Manage affiliate partners
- 📈 Performance analytics
- 💳 Commission withdrawals

---

## 🎯 Key Features Explained

### **Real-Time Order Tracking**
Uses Socket.io to provide live updates on order status without page refreshes.

```javascript
// Backend
socket.on('order-status-update', (orderId, status) => {
  // Update order and emit to customer
});
```

### **Inventory Management**
Automatic stock tracking with low-stock alerts and restock notifications.

```javascript
// Routes
PATCH /api/products/:productId/stock    - Update stock quantity
PATCH /api/products/:productId/restock  - Restock product
```

### **Affiliate Commission System**
Track referral sales and automatically calculate commissions.

```javascript
GET  /api/affiliates/earnings          - View total commissions
POST /api/affiliates/partners          - Manage partners
```

### **File Upload Handling**
Secure product images and document uploads with Multer.

```javascript
// Use Multer middleware
upload.single('image')  - Single file upload
upload.array('files')   - Multiple file upload
```

### **Email Notifications**
Automated emails for password reset, order confirmation, etc.

```
Password Reset    - Sends reset link
Order Confirmation - Order details and tracking
Review Notification - Notify seller of new review
```

---

## 🔧 Troubleshooting

### **Backend Won't Start**

#### **Error: "Access denied for user 'root'@'localhost'"**
```bash
# Solution 1: Update .env with correct MySQL password
DB_PASSWORD=your_actual_mysql_password

# Solution 2: Create MySQL user without password (development only)
mysql -u root -p
CREATE USER 'root'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON digimart.* TO 'root'@'localhost';
FLUSH PRIVILEGES;
```

#### **Error: "ECONNREFUSED - Connection refused"**
```bash
# Ensure MySQL is running
# Windows: Check Services or restart MySQL
# Mac: brew services start mysql
# Linux: sudo service mysql start
```

### **Frontend Issues**

#### **Expo Won't Start**
```bash
# Clear cache and restart
cd frontend
npm start -- --clear
```

#### **API Connection Fails**
```bash
# Check if backend is running on port 5000
netstat -an | findstr :5000  # Windows
lsof -i :5000                # Mac/Linux
```

### **Database Issues**

#### **Tables Not Created**
```bash
# Delete the database and let it auto-create
mysql -u root -p
DROP DATABASE digimart;
# Restart backend - will auto-create everything
```

---

## 📝 Environment Variables Reference

| Variable | Example | Description |
|----------|---------|-------------|
| DB_HOST | localhost | MySQL host |
| DB_USER | root | MySQL username |
| DB_PASSWORD | password123 | MySQL password |
| DB_NAME | digimart | Database name |
| JWT_SECRET | your-secret-key | JWT signing secret |
| PORT | 5000 | Server port |
| EMAIL_USER | email@gmail.com | SMTP email |
| EMAIL_PASS | app-password | SMTP app password |
| ADMIN_EMAIL | admin@digimart.com | Admin email |
| ADMIN_PASSWORD | SecurePassword123! | Admin password |
| ALLOW_REVIEWS_WITHOUT_PURCHASE | true | Allow reviews without purchase |

---

## 🚢 Deployment Checklist

- [ ] Set strong JWT_SECRET
- [ ] Configure MySQL remote connection
- [ ] Update API endpoints to production
- [ ] Set NODE_ENV=production
- [ ] Enable HTTPS/SSL
- [ ] Configure email service credentials
- [ ] Set up database backups
- [ ] Configure CDN for assets
- [ ] Set up monitoring and logging
- [ ] Test all user roles
- [ ] Load testing
- [ ] Security audit

---

## 📞 Support & Contact

For issues or questions:
1. Check the [Troubleshooting](#-troubleshooting) section
2. Review API documentation
3. Check backend logs: `npm start` output
4. Check frontend console: Expo dev tools

---

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

---

## 🙌 Contributors

**Group 15 - Final Project Team**

---

## 📅 Version History

### v1.0.0 (Current)
- ✅ Full e-commerce platform
- ✅ Multiple user roles
- ✅ Real-time features
- ✅ Affiliate system
- ✅ Investor management
- ✅ Admin dashboard

---

<div align="center">

**Made with ❤️ by Group 15**

[⬆ Back to Top](#-digimart---multi-platform-e-commerce-ecosystem)

</div>
