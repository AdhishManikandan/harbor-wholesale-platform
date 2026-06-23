# Harbor

Harbor is a full-stack wholesale marketplace platform built to simplify the interaction between wholesalers and retailers. The application provides a centralized system for managing products, orders, notifications, and credit-based transactions across web and mobile platforms.

## Overview

The project consists of three parts:

* **Backend** – REST API and business logic
* **Frontend** – Web application for managing products and operations
* **Mobile** – Mobile client for on-the-go access

## Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS
* Axios

### Backend

* Node.js
* Express.js
* Prisma ORM
* PostgreSQL
* JWT Authentication

### Mobile

* React Native
* Expo

## Features

* User authentication and authorization
* Product and category management
* Wholesale and retailer workflows
* Credit-based purchase system
* Notifications and order updates
* Responsive web interface
* Mobile application support

## Project Structure

```
Harbor
│
├── backend
├── frontend
├── mobile
└── README.md
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/AdhishManikandan/Harbor.git
cd Harbor
```

### Backend

```bash
cd backend
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Mobile

```bash
cd mobile
npm install
npx expo start
```

## Environment Variables

Create a `.env` file inside the backend directory and configure the required variables.

Example:

```env
DATABASE_URL=
JWT_SECRET=
```

