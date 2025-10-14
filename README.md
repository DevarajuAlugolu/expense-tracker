# i Wallet - Expense Tracking Application


## Overview
**i Wallet** is a simple, full-stack expense tracking web application built with **Spring Boot** (backend), **React.js** (frontend), and **MySQL** (database).  
It includes user authentication (JWT), role-based access (user & admin), transaction management, categories, budgets, recurring transactions, and basic statistics.

---

## Features

### User
- Register, verify email, login (JWT)
- Add / edit / delete transactions
- Tag transactions with categories (income / expense)
- View monthly summaries and simple analytics
- Recurring transactions and reminders
- Budget management

### Admin
- Manage users (view, deactivate)
- Manage categories (CRUD)
- View and filter transactions across users
- Search, filter, and pagination for lists

---

## Tech Stack
- **Backend:** Spring Boot (Java)  
- **Frontend:** React.js 
- **Database:** MySQL  
- **Auth:** JWT (JSON Web Tokens)  

---

## How to run?

### Step 1: Fork and Clone the Repository

1. Fork the repository to your GitHub account.

2. Clone the forked repository to your local machine.

```sh
git clone https://github.com/<your-username>/expense-tracker
```

### Step 2: Setting up e-mail and database configurations

- Configure the following credentials in the application.properties file.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/YOUR_DATABASE_NAME
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.mail.username=YOUR_USERNAME
spring.mail.password=YOUR_PASSWORD
```
### Step 3: Run the backend.

- Run the backend application. It will automatically create the required tables.

### Step 4: Run the frontend

1. Navigate to [frontend direcory](https://github.com/DharshiBalasubramaniyam/Fullstack-Expense-Tracker/tree/main/frontend).
```
cd ./frontend
```

2. Install dependencies.
```
npm install
```

3. Run the app.
```
npm start
```

Access the application at [`http://localhost:3000/`](http://localhost:3000/).

