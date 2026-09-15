# 🍔Foodie Express - Food Ordering App

A modern and aesthetically pleasing Flutter food ordering workflow application built using the **BLoC Architecture** and **Clean Architecture principles**.

This project was developed as part of an internship to simulate a realistic food delivery workflow similar to platforms like Uber Eats, Glovo, and Jumia Food.

---

# ✨ Features

✅ Browse local restaurants  
✅ View restaurant details and menu items  
✅ Add/remove food items from cart  
✅ Dynamic cart calculations  
✅ Checkout workflow  
✅ Order placement flow  
✅ Real-time order tracking simulation  
✅ Empty states and error handling  
✅ Beautiful modern UI/UX  
✅ Responsive layout  
✅ BLoC state management  
✅ Unit testing support  
✅ Clean Architecture structure  

---

# 🏗️ Architecture

This project follows:

- **BLoC Architecture**
- **SOLID Principles**
- **Clean Architecture**
- **Feature-based folder structure**

---

# 📁 Project Structure

```plaintext
lib/
├── core/
│   ├── constants/
│   ├── errors/
│   ├── utils/
│   └── themes/
│
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
│
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
│
├── presentation/
│   ├── blocs/
│   ├── pages/
│   └── widgets/
│
├── injection_container.dart
└── main.dart
```

---

# 🧰 Tech Stack

| Technology | Usage |
|------------|-------|
| Flutter | Frontend framework |
| Dart | Programming language |
| flutter_bloc | State management |
| Equatable | Value equality |
| Mock Data | Simulated backend |
| Clean Architecture | Scalable project structure |

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/Eazykiel-Hub/foodie-express.git
```

---

## 2️⃣ Navigate Into the Project

```bash
cd foodie-express
```

---

## 3️⃣ Install Dependencies

```bash
flutter pub get
```

---

## 4️⃣ Run the Application

### Android / iOS

```bash
flutter run
```

### Web

```bash
flutter run -d chrome
```

---

# ⚙️ Build Release APK

To generate a release APK:

```bash
flutter build apk --release
```

Generated APK location:

```plaintext
build/app/outputs/flutter-apk/app-release.apk
```

---

# 🧪 Running Tests

Run all unit tests:

```bash
flutter test
```

Run tests with expanded output:

```bash
flutter test --reporter expanded
```

---
# 🖼️ App Screenshots

## 🏠 Home Screens

| Home Screen 1 | Home Screen 2 | Home Screen 3 |
|---|---|---|
| ![](assets/screenshots/home_screen1.png) | ![](assets/screenshots/home_screen2.png) | ![](assets/screenshots/home_screen3.png) |

---

## 🍽️ Restaurant Detail Screens

| Restaurant Detail 1 | Restaurant Detail 2 |
|---|---|
| ![](assets/screenshots/restaurant_detail1.png) | ![](assets/screenshots/restaurant_detail2.png) |

---

## 🛒 Cart & Add To Cart Flow

| Add To Cart | Cart Screen | Cart Screen 2 |
|---|---|---|
| ![](assets/screenshots/add_to_cart.png) | ![](assets/screenshots/cart.png) | ![](assets/screenshots/cart2.png) |

---

## 🧺 Empty & Delete States

| Empty Cart | Empty Checkout | Cart Delete |
|---|---|---|
| ![](assets/screenshots/empty_cart.png) | ![](assets/screenshots/empty_checkout.png) | ![](assets/screenshots/cart_delete.png) |

---

## 📦 Order Details & Placement

| Order Details 1 | Order Details 2 | Order Details 3 |
|---|---|---|
| ![](assets/screenshots/order_details1.png) | ![](assets/screenshots/order_details2.png) | ![](assets/screenshots/order_details3.png) |

| Order Details 4 | Order Loading | Order Placed |
|---|---|---|
| ![](assets/screenshots/order_details4.png) | ![](assets/screenshots/order_loading.png) | ![](assets/screenshots/order_placed.png) |

---

## 🚚 Order Tracking Screens

| Track Order 1 | Track Order 2 | Track Order 3 |
|---|---|---|
| ![](assets/screenshots/track_order1.png) | ![](assets/screenshots/track_order2.png) | ![](assets/screenshots/track_order3.png) |

---

## ⏳ Loading Screen

| Loading Screen |
|---|
| ![](assets/screenshots/loading_screen.png) |

---

# 🎯 Key Highlights

- Fully modular codebase
- Realistic food ordering workflow
- Scalable architecture
- Proper state management
- Unit-tested business logic
- Beautiful and responsive design
- Production-ready folder structure

---

# 💡 Design Decisions

The application was intentionally designed to focus on:

- User experience
- Smooth interactions
- Clear state transitions
- Separation of concerns
- Reusable components
- Testable architecture

---

# 🔥 State Management

This project uses **flutter_bloc** for predictable and scalable state management.

Examples include:

- Restaurant loading states
- Cart updates
- Checkout process
- Order tracking updates
- Error states

---

# 🧠 Clean Architecture Layers

## Presentation Layer
Handles:
- UI
- Pages
- Widgets
- BLoCs

## Domain Layer
Handles:
- Business logic
- Use cases
- Entities
- Repository contracts

## Data Layer
Handles:
- Mock data
- Repository implementations
- Data sources

---

# 📱 Supported Platforms

✅ Android  
✅ iOS  
✅ Web  

---

# 👨‍💻 Author

## Daramola Ezekiel

Flutter Developer | Computer Engineering Graduate | Mobile App Developer

GitHub:  
https://github.com/Eazykiel-Hub


