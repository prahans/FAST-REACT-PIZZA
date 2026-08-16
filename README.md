# 🍕 Fast React Pizza

A modern pizza ordering web application built with **React**, **Redux Toolkit**, **React Router**, and **Tailwind CSS**.

The application provides a complete pizza-ordering experience where users can browse the menu, customize their cart, place orders, and track existing orders.

## 🚀 Live Demo

[**Visit Fast React Pizza**](https://fast-react-pizza-x5su.vercel.app/)

## 📸 Overview

Fast React Pizza is a frontend-focused food ordering application designed to demonstrate how a modern React application can be structured around reusable components, feature-based organization, global state management, routing, and API integration.

## ✨ Features

- 🍕 Browse the available pizza menu
- 🛒 Add pizzas to the shopping cart
- ➕ Increase or decrease item quantities
- 🗑️ Remove items from the cart
- 💰 Calculate order totals dynamically
- 📦 Place pizza orders
- 🔎 Search and track orders
- 👤 User information and profile handling
- 📍 Location/geocoding support
- ⚡ Fast client-side navigation
- 📱 Responsive user interface
- ❌ Loading and error states
- 🧩 Feature-based application structure

## 🛠️ Tech Stack

### Frontend

- **React** — UI development
- **React Router** — Client-side routing
- **Redux Toolkit** — Global state management
- **Tailwind CSS** — Styling and responsive UI
- **Vite** — Development server and build tooling

### APIs & Services

- Restaurant/menu API integration
- Geocoding/location API integration

### Development Tools

- ESLint
- Prettier
- PostCSS
- Autoprefixer

## 📁 Project Structure

```text
src/
├── features/
│   ├── cart/
│   ├── menu/
│   ├── order/
│   └── user/
│
├── services/
│   ├── apiGeocoding.js
│   └── apiRestaurant.js
│
├── ui/
│   ├── AppLayout.jsx
│   ├── Button.jsx
│   ├── Error.jsx
│   ├── Header.jsx
│   ├── Home.jsx
│   ├── LinkButton.jsx
│   ├── Loader.jsx
│   └── SearchOrder.jsx
│
├── utils/
│
├── App.jsx
├── index.css
├── main.jsx
└── store.js
```

The application follows a feature-oriented structure, separating business features such as the cart, menu, orders, and users from shared UI components and service logic.

## 🧠 Key Concepts Demonstrated

This project focuses on practical React development patterns, including:

- Component-based architecture
- Reusable UI components
- Feature-based folder organization
- Global state management with Redux Toolkit
- React Router navigation
- Asynchronous API requests
- Form handling
- Derived state
- Loading and error states
- Client-side application state
- Responsive design with Tailwind CSS
- Separation of UI, state, and service logic

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prahans/FAST-REACT-PIZZA.git
```

### 2. Navigate into the project

```bash
cd FAST-REACT-PIZZA
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

The application will be available at the local development URL provided by Vite.

## 📦 Available Scripts

| Command           | Description                  |
| ----------------- | ---------------------------- |
| `npm run dev`     | Start the development server |
| `npm run build`   | Create a production build    |
| `npm run preview` | Preview the production build |
| `npm run lint`    | Run ESLint                   |

## 🏗️ Production Build

To create a production-ready build:

```bash
npm run build
```

You can then preview the production build locally:

```bash
npm run preview
```

## 🎯 Project Goals

The main goal of this project was to build a realistic React application while practicing modern frontend development patterns.

Rather than keeping the application as a collection of components, the project separates functionality into dedicated features and services to make the codebase easier to understand, maintain, and extend.

## 🔮 Possible Future Improvements

- User authentication
- Persistent shopping cart
- Online payment integration
- Order history
- Restaurant administration dashboard
- Order status updates
- Improved accessibility
- Automated testing
- Backend API and database integration

## 👨‍💻 Author

**Prahans**

GitHub: [@prahans](https://github.com/prahans)

---

⭐ If you find this project useful or interesting, feel free to star the repository!
