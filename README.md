# Travlr Getaways – Full Stack Application

A full-stack web application developed as part of **CS-465 Full Stack Development**.  
The project demonstrates building and deploying a **travel booking platform** with both a customer-facing website and an administrative portal.

---

## 🌐 Project Overview

The **Travlr Getaways** app allows customers to browse vacation trips, while administrators can log in to manage available trips. The project includes:

- **Customer Website** (`localhost:3000`)  
  A public-facing site where visitors can explore destinations, accommodations, and packages.

- **Admin Portal** (`localhost:4200`)  
  A secured Angular application for managing trips (add, edit, delete).

- **REST API** (Node.js + Express)  
  Provides endpoints for authentication, trip management, and integration between the Angular frontend and MongoDB backend.

- **Database** (MongoDB)  
  Stores trip details, user credentials, and associated content.

---

## ✨ Features

### Customer Website
- View curated vacation trips with descriptions, images, and pricing.
- Browse rooms, meals, news, and travel details.
- Responsive design for easy navigation.

### Admin Portal
- **Authentication:** Secure login with email and password.
- **Trip Management:** Add new trips, edit existing ones, or remove outdated packages.
- **Form Validation:** Ensures required fields are completed before saving.

### API
- **Authentication Endpoint:** Validates admin credentials.  
- **CRUD Endpoints:** Manage trip data (Create, Read, Update, Delete).  
- Integrated with Postman for testing.

---

## 🛠️ Tech Stack

- **Frontend:** Angular, HTML5, CSS3, Bootstrap  
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB (NoSQL)  
- **Testing & API Tools:** Postman  
- **Other Tools:** VS Code, GitHub

---

## 📸 Screenshots

### Customer Website
![Customer Website](./screenshots/cs465mod1_Screenshot(NiiAmateyTagoe).png)

### Admin Portal – Edit Trip
![Admin Portal Edit Trip](./screenshots/Screenshot%202025-04-19%20174236.png)

### Admin Portal – Trip Listings
![Admin Portal Trips](./screenshots/Screenshot%202025-04-19%20174341.png)

### API Testing in Postman
![Postman API](./screenshots/Screenshot%202025-04-21%20224351.png)

### Admin Login
![Admin Login](./screenshots/Screenshot%202025-04-26%20212434.png)

### Trip Management
![Trip Management](./screenshots/Screenshot%202025-04-26%20212635.png)

### Edit Trip Example
![Edit Trip Example](./screenshots/Screenshot%202025-04-26%20212842.png)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB (local or Atlas cluster)
- Angular CLI (`npm install -g @angular/cli`)
- Postman (for API testing)

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/mrNiiAmatey/cs465_FULLSTACK.git
   cd cs465_FULLSTACK
