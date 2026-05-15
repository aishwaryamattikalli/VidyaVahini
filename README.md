# Vidya-Vahini 🚍📍

Vidya-Vahini is a crowdsourced Android application designed to help students track transportation status and estimated arrival times (ETA) in real-time. By leveraging community-driven data, the app provides accurate updates to ensure students never miss their ride.

---

# 📱 Features

## 🚍 Crowdsourced Tracking
Real-time location pings from users provide live transportation updates.

## 🤖 Intelligent Advisories
Integrated Google Gemini API delivers smart delay notifications and transit advice.

## 🛣️ Route Visualization
Custom horizontal Route Line UI helps students easily track route progress.

## ⏱️ ETA Prediction
Custom ETA algorithm based on historical transit data and real-time location pings.

## 📩 Guardian Notifications
Integrated SMS gateway sends alerts and important notifications to guardians.

## ⚡ Lightweight Design
Optimized for broad Android compatibility with Minimum SDK 21.

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Kotlin | Programming Language |
| Jetpack Compose | Modern Android UI Toolkit |
| MVVM Architecture | Application Architecture Pattern |
| Firebase Realtime Database | Live location pings |
| Cloud Firestore | Route topology and static route data |
| Firebase Cloud Messaging (FCM) | Emergency and breakdown notifications |
| Google Gemini API | Intelligent transit advisories |

---

# ⚙️ How It Works

### 1️⃣ Ping
Users traveling in the vehicle send location pings.

### 2️⃣ Process
The backend processes live location data and compares it with route topology stored in Firestore.

### 3️⃣ Notify
Waiting students receive real-time transit status updates and estimated arrival times through the Compose dashboard.

---

# 📂 Project Structure

```text
Vidya-Vahini/
│
├── app/
│   ├── src/
│   ├── google-services.json
│   └── build.gradle
│
├── gradle/
├── build.gradle
├── settings.gradle
└── README.md
