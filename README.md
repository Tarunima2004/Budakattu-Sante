# 🌿 Budakattu-Sante  
### Forest-to-Home Tribal Marketplace Android Application

Budakattu-Sante is a modern full-stack Android marketplace application designed to empower tribal and forest-based communities by connecting them directly with customers through a digital commerce platform.

The application enables users to explore and purchase authentic tribal products such as Wild Honey, Herbal Oils, Wild Amla, and other forest-based products while promoting sustainable trade, tribal empowerment, and indigenous product visibility.

---

# 📱 Project Vision

The primary objective of Budakattu-Sante is to eliminate middlemen and provide tribal communities with a direct digital marketplace where they can showcase and sell their products efficiently.

The platform creates a seamless “Forest-to-Home” ecosystem that supports:

- Tribal empowerment
- Sustainable commerce
- Indigenous product promotion
- Fair trade opportunities
- Digital inclusion for forest communities

---

# 🚀 Key Features

## 🔐 Authentication System
- User Login
- User Signup
- JWT Authentication
- Firebase Authentication Integration

## 🛒 Marketplace Features
- Dynamic Product Listing
- Tribal Product Marketplace
- Product Details View
- Product Tracking Interface
- Product Source Information

## 👤 User Experience
- Modern Jetpack Compose UI
- Multi-Screen Navigation
- Bottom Navigation Architecture
- Responsive Android Design
- Real Device Testing Support

## 🌱 Community Features
- Tribal Profile Viewing
- Forest Source Tracking
- Farmer Role Support
- Sustainable Product Promotion

---

# 🧑‍💻 Tech Stack

## 📱 Android Frontend
- Kotlin
- Jetpack Compose
- Navigation Compose
- Material 3

## 🌐 Backend
- Node.js
- Express.js
- PostgreSQL
- JWT Authentication
- bcrypt

## ☁️ Cloud & API Integration
- Firebase
- Firebase Firestore
- Retrofit
- REST APIs

## 🛠️ Development Tools
- Android Studio
- VS Code
- Postman
- GitHub

---

# 📂 Project Architecture

```bash
Budakattu-Sante
│
├── app
│
├── components
│   ├── ProductCard
│   └── UI Components
│
├── model
│   ├── Product
│   ├── LoginRequest
│   ├── SignupRequest
│   └── LoginResponse
│
├── navigation
│
├── network
│   ├── ApiService
│   └── RetrofitInstance
│
├── screens
│   ├── SplashScreen
│   ├── RoleSelectionScreen
│   ├── LoginScreen
│   ├── SignupScreen
│   ├── HomeScreen
│   ├── DetailsScreen
│   ├── TrackingScreen
│   └── ProfileScreen
│
└── backend
    ├── controllers
    ├── middleware
    ├── routes
    ├── config
    └── PostgreSQL APIs
