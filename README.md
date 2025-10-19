# Cruise Ship Management Web Application

A comprehensive web application designed to modernize and streamline guest services on a cruise ship. This project replaces traditional ordering methods with a digital platform, allowing voyagers to order items and book services from their personal devices. The system features a multi-role architecture to manage all operations, from guest requests to staff fulfillment.

![Professional Cruise Ship Login Page](assets/images/background.jpg)

---

## ✨ Features

This application is divided into several key modules, each tailored to a specific user role:

### 👤 **Admin**
* **User Management:** Register new voyagers and staff members.
* **Inventory Control:** Add, view, edit, and delete catering and stationery items available for purchase.
* **Dashboard View:** A central hub to manage both users and inventory items.

### 🚢 **Voyager (Passenger)**
* **Secure Login:** Unique credentials for each voyager.
* **Online Ordering:** Browse a categorized menu with images to order catering (food, drinks) and stationery (gifts, books).
* **Service Booking:**
    * Book appointments at the **Beauty Salon**.
    * Reserve time slots at the **Fitness Center**.
    * Book tickets for **Resort-Movies**.
    * Reserve a **Party Hall** for various event types.

### ሠራ **Staff (Head-Cook & Supervisor)**
* **Role-Based Dashboards:** The interface automatically shows relevant orders based on the staff member's role.
* **Order Fulfillment:**
    * The **Head-Cook** can view all pending catering orders.
    * The **Supervisor** can view all pending stationery orders.

### 👔 **Manager**
* **Centralized Oversight:** View a comprehensive list of all service bookings made by voyagers (Salon, Fitness, Movies, etc.).
* **Operational Awareness:** Monitor guest activity and service demand across the ship.

---

## 🛠️ Technologies Used

* **Frontend:** HTML5, CSS3, JavaScript (ES6+)
* **Backend & Database:** Google Firebase (Authentication, Firestore Database)
* **Version Control:** Git & GitHub

---

## 🚀 Getting Started

To run this project locally, you will need to set up your own Firebase project and link it to the code.

### Prerequisites
* A modern web browser (e.g., Google Chrome, Firefox).
* A code editor (e.g., VS Code).
* A Google account to create a Firebase project.

### 1. Clone the Repository
First, clone this repository to your local machine.
```bash
git clone [https://github.com/YourUsername/YourRepositoryName.git](https://github.com/Uday-Kumarr/cruise-ship-management.git)
cd cruise-ship-management