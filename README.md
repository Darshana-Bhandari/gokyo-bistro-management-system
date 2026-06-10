# 🍽️ Gokyo Bistro Restaurant Management System

## 📖 Overview

The Gokyo Bistro Restaurant Management System (RMS) is a web-based platform designed to improve restaurant operations and customer experience. The system allows customers to reserve tables, order food, make payments, provide feedback, and manage reservations online. It also provides administrators with tools for menu management, sales reporting, promotions, and revenue forecasting.

This project was developed as part of the **CS5002NT Software Engineering** coursework and demonstrates the application of software engineering principles, UML modeling, system analysis, and system design.

---

## ✨ Features

### Customer Features
- User Registration and Login
- Table Reservation
- Real-Time Availability Checking
- Food Ordering System
- Dine-In and Delivery Options
- Beverage Package Selection
- Online Payment Processing
- Reservation Cancellation
- Customer Feedback and Ratings
- Invoice Generation

### Admin Features
- Menu Management
- Reservation Monitoring
- Sales Report Generation
- Revenue Forecasting
- Promotions and Voucher Management
- Customer Feedback Management
- Financial Reporting Dashboard

---

## 👥 User Roles

### Visitor
- Browse menu
- Check table availability
- Make basic reservations

### Member
- Place food orders
- Reserve tables
- Make payments
- Cancel reservations
- Submit feedback and ratings

### Admin
- Manage menu items
- Generate reports
- Create promotions and offers
- Monitor reservations and payments

---

## 🏗️ System Architecture

The system follows a **Three-Tier Architecture** based on the **MVC (Model-View-Controller)** design pattern.

### Presentation Layer
- React.js
- React Native

### Business Logic Layer
- Node.js
- Express.js

### Data Layer
- PostgreSQL
- Redis

---

## 🛠️ Technology Stack

### Frontend
- React.js
- React Native
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- PostgreSQL
- Redis

### Payment Integration
- eSewa API
- Khalti API

### Development Tools
- Git
- GitHub
- VS Code
- Docker
- Postman

---

## 📊 UML Diagrams

The project includes the following UML diagrams:

- Use Case Diagram
- Sequence Diagram
- Activity Diagram
- Class Diagram

---

## 🎯 Design Patterns Used

### Model-View-Controller (MVC)
Separates application logic, user interface, and data handling for better maintainability.

### Observer Pattern
Used for notifications such as reservation confirmations and status updates.

### Strategy Pattern
Used for handling multiple payment methods including eSewa, Khalti, and Cash payments.

---

## 🧪 Testing Strategy

The system follows a comprehensive testing approach:

### Unit Testing
Testing individual modules such as Login, Booking, Payment, and Rating.

### Integration Testing
Testing communication between multiple modules.

### System Testing
Testing the complete system functionality.

### User Acceptance Testing (UAT)
Testing by restaurant staff and administrators.

### Testing Tools
- Jest
- Cypress
- Postman
- Apache JMeter

---

## 📂 Proposed Project Structure

```text
gokyo-bistro-rms/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── package.json
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
├── docs/
│   ├── UML_Diagrams/
│   ├── Reports/
│   └── Prototypes/
│
├── README.md
└── .gitignore
```

---

## 🚀 Future Enhancements

- Loyalty Reward Program
- AI-Based Food Recommendations
- Mobile Application Support
- Real-Time Notifications
- Advanced Analytics Dashboard
- Multi-Branch Restaurant Management

---

## 📚 Academic Information

**Module:** CS5002NT Software Engineering

**Project Title:** Gokyo Bistro Restaurant Management System

**Student Name:** Darshana Bhandari

**Student ID:** 24045861

---

## 📄 License

This project was developed for academic and educational purposes only.

---

### ⭐ If you like this project, please consider giving it a star on GitHub.
