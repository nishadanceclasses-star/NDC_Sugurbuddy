# 🩸 SugarBuddy

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4.svg)](https://developer.android.com/jetpack/compose)
[![MinSDK](https://img.shields.io/badge/MinSDK-26-orange.svg)](https://developer.android.com/about/versions/oreo)
[![TargetSDK](https://img.shields.io/badge/TargetSDK-35-brightgreen.svg)](https://developer.android.com/about/versions/15)
[![License](https://img.shields.io/badge/Copyright-%C2%A9%202025%20NDC-purple.svg)](#-license)

> **A friendly, privacy-first diabetes diary and care companion app designed for children, parents, caregivers, and healthcare teams.**

SugarBuddy empowers children with Type 1 or Type 2 diabetes to track their daily blood sugar, insulin, food, and play activities through an encouraging, gamified companion experience — while providing parents and doctors with essential clinical trends, PDF medical reports, and safety tools.

---

## 📸 Overview & Features

### 🩸 Blood Sugar Tracking & Smart Alerts
* Quick logging for blood sugar values (mg/dL) with timing context (*Wake up, Before meal, After meal, Bedtime, Night, Other*).
* Color-coded target indicators: **Low** (`<70`), **Target Range** (`70–180`), and **High** (`>180`).
* **🚨 Hypo Helper:** Instant emergency steps for low blood sugar events (15g fast-acting carbs, 15-minute timer, parent call button, and emergency hotline dialer).
* **⏱️ 15-Minute Re-Check Alarms:** Scheduled exact alarms after low sugar readings.

### 💉 Insulin & Injection Site Rotation
* Track insulin units, type (*Rapid, Long, Correction*), and injection spots (*Arms, Tummy, Legs*).
* Visual body map highlights recent injection sites to encourage healthy site rotation.
* **📦 Supply Tracker:** Track remaining test strip stock and insulin pen units.

### 🍎 Carb & Activity Logging
* Log carb grams with quick-select food presets (*Apples, Juice Boxes, Bread, Bananas, Pizza, etc.*).
* Track active play minutes and exercise notes.

### 📈 Trends & Medical PDF Export
* Time-In-Range (TIR %) breakdown (Low, In Range, High) and 7-day glucose trend graph.
* **📄 Clinical PDF Export:** Generate formatted PDF medical reports or text summaries for doctor appointments.

### ⭐ Companion Mascots & Star Rewards
* Earn **+2 Stars ⭐** for every logged entry!
* Choose your child's favorite mascot: **Sugar Pup 🐶**, **Pixel Kitty 🐱**, **Robo Buddy 🤖**, or **Dino Buddy 🦖**.
* Unlock hats, superhero capes, crowns, and toys as rewards for brave logging.

### 🛡️ Safety & Caregiver Tools
* **🔒 Parent PIN Protection:** Prevent accidental modification of target ranges, carb ratios, or doctor settings by young children.
* **🏫 School & Caregiver Card:** One-tap exportable care card for teachers, babysitters, and family members.
* **📖 Built-in Operating Manual:** Interactive first-run guide and 100% offline operating manual accessible at any time.

---

## 🏗️ Architecture & Tech Stack

* **Language:** 100% [Kotlin](https://kotlinlang.org/)
* **UI Framework:** [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3 & Edge-to-Edge support
* **Concurrency:** Kotlin Coroutines & StateFlow
* **Data Persistence:** Local `SharedPreferences` with JSON data models + Android Auto Backup support
* **Testing:** JUnit 4 unit testing suite
* **Minimum Android SDK:** API 26 (Android 8.0 Oreo)
* **Target Android SDK:** API 35 (Android 15)

---

## 📁 Project Structure

```
SugarBuddy/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/nisha/sugarbuddy/
│   │   │   │   ├── MainActivity.kt        # Application Entry Point
│   │   │   │   ├── App.kt                 # Main Compose UI, Screens & Navigation
│   │   │   │   ├── Data.kt                # Data Models, Store & Manual Content
│   │   │   │   ├── Features.kt            # Security & Dialog Utilities
│   │   │   │   ├── AlarmReceiver.kt       # BroadcastReceiver for Alarms
│   │   │   │   └── BootReceiver.kt        # BroadcastReceiver for Device Reboot
│   │   │   ├── res/                       # XML resources & backup rules
│   │   │   └── AndroidManifest.xml        # Manifest & Permissions
│   │   └── test/                          # Unit Test Suite
│   └── build.gradle.kts                   # Module Build Configuration
├── build.gradle.kts                       # Root Build Configuration
└── README.md
```

---

## 🚀 Getting Started & Building

### Prerequisites
* [Android Studio](https://developer.android.com/studio) (Ladybug / 2024.2+ recommended)
* JDK 17
* Android SDK 35

### Clone & Build
```bash
# 1. Clone the repository
git clone https://github.com/nishadanceclasses-star/NDC_Sugurbuddy.git
cd NDC_Sugurbuddy

# 2. Build the Debug APK
./gradlew assembleDebug

# 3. Run Unit Tests
./gradlew testDebugUnitTest
```

The compiled APK will be located at:
`app/build/outputs/apk/debug/app-debug.apk`

---

## 🔒 Data Privacy & Security

* **100% On-Device Local Storage:** All logged health data, profile settings, and reminders stay strictly on your device.
* **No Telemetry / No Ad Trackers:** SugarBuddy does not send your personal medical data to any external server or third-party analytics.
* **Android Auto Backup:** Integrates with native Android system cloud backups linked to your personal Google Account.

---

## 📋 Permissions Overview

| Permission | Purpose |
| :--- | :--- |
| `POST_NOTIFICATIONS` | Delivers reminders for water, meals, medicine, and sugar checks on Android 13+. |
| `SCHEDULE_EXACT_ALARM` | Triggers exact 15-minute re-check alarms after a low sugar event. |
| `INTERNET` | Checks for GitHub software updates (optional; app works 100% offline). |

---

## ⚠️ Important Medical Disclaimer

> **SugarBuddy is a logging diary and care companion, NOT a medical device or doctor.**
> SugarBuddy does NOT calculate or decide insulin doses. Always follow your medical doctor's advice and prescribed diabetes treatment plan. In a medical emergency (unconsciousness, seizure, unable to swallow), immediately call local emergency services (**112** in India / local emergency hotline).

---

## 📄 Copyright & License

© 2025 NDC. All rights reserved.

---

Developed with ❤️ for children & families living with diabetes.
