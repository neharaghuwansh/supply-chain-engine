# Automated Supply Chain & Expiry Risk Management Engine

A full-stack inventory and supply chain management application designed to minimize product wastage, monitor expiry risks, optimize inventory handling, and improve sales operations through automated workflows and AI integration.

## 🚀 Live Application

**Frontend:** https://supply-chain-frontend-mmly.onrender.com

**Backend API:** https://supply-chain-engine.onrender.com

The frontend is the application interface. The backend provides REST APIs consumed by the frontend.

---

## 📌 Project Overview

Traditional inventory management systems primarily focus on tracking product quantities. However, businesses handling perishable and expiry-sensitive products also need to monitor expiry dates, manage individual inventory batches, and reduce losses caused by expired stock.

The Automated Supply Chain & Expiry Risk Management Engine addresses these challenges through batch-level inventory tracking, First Expiry First Out (FEFO) management, expiry risk monitoring, dynamic clearance pricing, and point-of-sale functionality.

The application provides separate Manager and Cashier roles to support controlled access to inventory and sales operations.

---

## ✨ Key Features

### 1. Batch-Level Inventory Management
- Maintain inventory at the individual batch level.
- Track batch quantities and expiry dates.
- Monitor stock availability across batches.

### 2. Expiry Risk Management
- Identify products approaching their expiry dates.
- Categorize inventory according to expiry risk.
- Monitor expired batches.
- Prevent expired stock from being sold.

### 3. FEFO Inventory Management
- Implements First Expiry First Out (FEFO).
- Prioritizes batches with the earliest expiry dates.
- Helps reduce inventory wastage.

### 4. Dynamic Clearance Pricing
- Apply discounts based on expiry risk levels.
- Support configurable clearance pricing rules.
- Help recover value from products approaching expiry.

### 5. Point of Sale (POS)
- Process customer purchases.
- Manage sales transactions.
- Integrate sales operations with inventory management.

### 6. Role-Based Authentication
- Secure authentication using Spring Security and JWT.
- Separate Manager and Cashier roles.
- Restrict access to protected operations.

### 7. AI-Powered Invoice Processing
- AI integration for invoice scanning.
- Extract relevant information from invoices.
- Reduce manual data-entry effort.

### 8. Dashboard and Analytics
- Centralized inventory dashboard.
- View important inventory statistics.
- Monitor expiry-related metrics.
- Access business and inventory insights.

### 9. Low Stock Monitoring
- Identify products with low stock levels.
- Highlight inventory requiring replenishment.
- Monitor stock availability.

### 10. Sales History
- Maintain records of sales transactions.
- View previous sales information.
- Track completed transactions.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Security | Spring Security, JWT |
| AI Integration | Spring AI |
| Scheduling | Spring Scheduler |
| Containerization | Docker |
| Build Tool | Maven |
| Testing | JUnit, Mockito |
| API Testing | Postman |
| Deployment | Render |
| Database Hosting | Neon PostgreSQL |

---

## 🏗️ System Architecture

The application follows a full-stack client-server architecture.

```text
          USER
           |
           v
    REACT FRONTEND
           |
       REST APIs
           |
           v
    SPRING BOOT BACKEND
           |
     -----------------
     |       |       |
     v       v       v
  SECURITY  BUSINESS  AI
            LOGIC    SERVICES
     |
     v
  POSTGRESQL DATABASE
       (NEON)
```

### Application Components

**Frontend:** React provides the user interface for inventory management, sales operations, dashboards, and other application modules.

**Backend:** Spring Boot handles REST API requests, business logic, authentication, inventory processing, and sales operations.

**Database:** PostgreSQL stores application data, including products, batches, users, and sales records.

**Deployment:** Docker is used to containerize the Spring Boot backend, which is deployed on Render. The React frontend is hosted separately as a Render Static Site.

---

## 🔐 Security

- JWT-based authentication.
- Password encryption using BCrypt.
- Role-based access control.
- Protected backend endpoints.
- Environment variables for sensitive configuration.

---

## 🗄️ Database

The application uses PostgreSQL for persistent data storage.

Spring Data JPA and Hibernate are used for object-relational mapping and database interactions.

The database stores information related to inventory, product batches, user accounts, and sales operations.

---

## ☁️ Deployment

The application is deployed using Render and Neon PostgreSQL.

| Component | Deployment |
|---|---|
| React Frontend | Render Static Site |
| Spring Boot Backend | Render Web Service |
| Backend Containerization | Docker |
| PostgreSQL Database | Neon |

---

## 💻 Local Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK)
- Node.js and npm
- Maven
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/neharaghuwansh/supply-chain-engine.git
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd supply-chain-engine/supply-chain-engine
```

Configure the required environment variables for database connectivity, authentication, and AI integration.

Run the backend:

```bash
mvn spring-boot:run
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd supply-chain-frontend
```

Install dependencies:

```bash
npm install
```

Configure the frontend API base URL to point to the running backend.

Start the development server:

```bash
npm run dev
```

---

## 🎯 Project Objective

The primary objective of this project is to improve inventory efficiency and minimize losses caused by product expiry.

By combining batch-level inventory tracking, FEFO-based stock handling, expiry risk monitoring, dynamic clearance pricing, and AI-powered invoice processing, the system aims to provide a more intelligent approach to supply chain and inventory management.

---

## 📸 Application Screenshots

### 1. Dashboard
<img src="screenshots/Screenshot%202026-11-30%20171924.png" width="100%">
<img src="screenshots/Screenshot%202026-11-30%20172137.png" width="100%">

### 2. Product Management
<img src="screenshots/Screenshot%202026-11-30%20172233.png" width="100%">
<img src="screenshots/Screenshot%202026-11-30%20172310.png" width="100%">

### 3. Batch Management
<img src="screenshots/Screenshot%202026-11-30%20172506.png" width="100%">
<img src="screenshots/Screenshot%202026-11-30%20172550.png" width="100%">

### 4. Low Stock Monitoring
<img src="screenshots/Screenshot%202026-11-30%20172617.png" width="100%">

### 5. AI Invoice Scanner
<img src="screenshots/Screenshot%202026-11-30%20172645.png" width="100%">
<img src="screenshots/Screenshot%202026-11-30%20172711.png" width="100%">

### 6. Analytics & Reports
<img src="screenshots/Screenshot%202026-11-30%20172757.png" width="100%">
<img src="screenshots/Screenshot%202026-11-30%20172817.png" width="100%">

### 7. Point of Sale (POS)
<img src="screenshots/Screenshot%202026-11-30%20173003.png" width="100%">
<img src="screenshots/Screenshot%202026-11-30%20172847.png" width="100%">

### 8. Sales History
<img src="screenshots/Screenshot%202026-11-30%20172913.png" width="100%">

---

## 👩‍💻 Developed With

**Java | Spring Boot | React | PostgreSQL | Docker | Spring Security | JWT | Spring AI**

**Project:** Automated Supply Chain & Expiry Risk Management Engine
