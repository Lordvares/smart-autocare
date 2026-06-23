# 🚗 Smart AutoCare

Smart AutoCare is an AI-powered mobile application designed to assist car owners by providing intelligent vehicle maintenance support, service center recommendations, roadside assistance, and vehicle issue diagnosis using image analysis.

## 📌 Features

### 🔍 AI Vehicle Diagnosis
- Upload a car image.
- Detect common vehicle issues.
- Receive AI-generated explanations and recommendations.

### 📍 Location-Based Services
- Find nearby:
  - Maintenance Centers
  - Gas Stations
  - Roadside Assistance Services
- Real-time location tracking using GPS.

### 🗺 Google Maps Integration
- Interactive map view.
- Navigation to selected service locations.
- Distance calculation.

### 💰 Repair Cost Estimation
- Predict maintenance costs based on detected issues.
- Provide estimated repair ranges.

### ⭐ Service Center Recommendations
- Recommend service centers based on:
  - Distance
  - Ratings
  - Availability

### 👤 User Authentication
- Secure login and registration.
- User profile management.

---

## 🏗 System Architecture

The application follows a layered architecture:

```text
Presentation Layer
       ↓
Provider State Management
       ↓
Services Layer
       ↓
Supabase Backend
       ↓
AI Services & External APIs
```

---

## 🛠 Technologies Used

### Frontend
- Flutter
- Dart

### State Management
- Provider

### Backend
- Supabase

### APIs & Services
- Google Maps API
- Geolocator
- AI Model (LLM)

### Database
- PostgreSQL (Supabase)

---

## 📂 Project Structure

```text
lib/
│
├── main.dart
├── app.dart
│
├── screens/
├── widgets/
├── services/
├── providers/
├── models/
├── utils/
└── themes/
```

### Folder Description

| Folder | Description |
|----------|-------------|
| screens | UI screens |
| widgets | Reusable UI components |
| services | API and backend operations |
| providers | State management |
| models | Data models |
| utils | Helper functions |
| themes | App styling |

---

## 🤖 AI Functionality

The AI module analyzes vehicle images and user queries to:

- Identify visible car issues.
- Generate maintenance suggestions.
- Provide troubleshooting guidance.
- Estimate repair requirements.

---

## 🗄 Database

Supabase is used for:

- User Authentication
- Data Storage
- Real-Time Database Operations

Main tables include:

- users
- service_centers
- roadside_services
- vehicle_reports
- feedback

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/Lordvares/smart-autocare.git
```

### Navigate to Project

```bash
cd smart-autocare
```

### Install Dependencies

```bash
flutter pub get
```

### Run Application

```bash
flutter run
```

---

## 📸 Screenshots

Add application screenshots here.

---

## 🔮 Future Enhancements

- Vehicle maintenance reminders.
- OBD-II integration.
- AI predictive maintenance.
- Emergency SOS support.
- Vehicle service history tracking.

---

## 👨‍💻 Development Team

Graduation Project – Computer Engineering

**Project Name:** Smart AutoCare

---

## 📄 License

This project is developed for academic and educational purposes.
https://github.com/Lordvares/smart-autocare
