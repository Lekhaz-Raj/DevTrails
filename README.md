# 🛵 GigShield — AI-Powered Parametric Income Insurance for Gig Delivery Workers

<div align="center">

![Status](https://img.shields.io/badge/Status-Phase%201%20Prototype-orange?style=for-the-badge)
![Market](https://img.shields.io/badge/Market-India-blue?style=for-the-badge)
![Model](https://img.shields.io/badge/Model-Parametric%20Insurance-green?style=for-the-badge)

**Protecting gig workers from income loss — automatically, instantly, and fairly.**

</div>

---

## 🚧 Current Prototype (Phase 1)

This project is in **Phase 1 (Ideation & Foundation)**.

### ✅ Implemented (Working Demo)

* Prototype (Phase 1): HTML, CSS, JavaScript (for rapid demo)
* Simulated onboarding flow (persona-based inputs)
* Mock disruption trigger (e.g., heavy rain simulation)
* Automated claim trigger logic (demo)
* Dummy payout flow (simulated UPI transfer)

### 🔄 Next (Planned)

* Real-time APIs (IMD, CPCB)
* AI-based premium engine
* Fraud detection system
* Razorpay sandbox integration

> ⚠️ This is a **minimal functional prototype** demonstrating the core idea (event → trigger → payout), as required for Phase 1.

---

## 🎯 Phase 1 Scope (MVP)

### Included

* Delivery worker persona modeling
* Weekly premium pricing design
* Parametric trigger definitions
* End-to-end workflow simulation
* Basic UI prototype

### Not Included Yet

* Production AI models
* Full backend deployment
* Real-time fraud detection
* Live payment systems

---

## 📱 Platform Choice — Mobile First

We chose a mobile-first (Android-focused) approach because:

- Gig workers rely entirely on mobile apps for work
- Most use low-cost Android devices
- Need real-time alerts and instant payouts
- Limited access to desktops/laptops

Why not Web?
- Delivery workers are always on the move
- Web platforms are less accessible during active delivery hours
- Notifications and real-time interaction are weaker compared to mobile apps

✅ Therefore, a mobile-first platform ensures better accessibility, usability, and adoption.

> For Phase 1, we use a web-based prototype for rapid demonstration, while the final product is designed as a mobile-first application for real-world deployment.

---

## 🚨 Problem Statement

Gig delivery workers in India lose **20–30% income** due to:

* 🌧️ Heavy rain / floods
* 🌡️ Extreme heat
* 💨 Pollution
* 🚫 Curfews / strikes

They currently have:

* ❌ No income protection
* ❌ No safety net
* ❌ No coverage for lost working hours

---

## 💡 Solution Overview

**GigShield** is an AI-powered **parametric insurance platform**.

### Key Idea

Instead of manual claims:
➡️ External data triggers payouts automatically

### Core Benefits

* ⚡ Zero paperwork
* 🤖 AI-based risk pricing
* 💸 Instant payouts
* 📱 Mobile-first experience

> ⚠️ Covers **income loss only** (strictly no health/vehicle insurance)

---

## 👤 Target Persona

* Food delivery (Zomato, Swiggy)
* E-commerce (Amazon, Flipkart)
* Quick commerce (Zepto, Blinkit)

---

### 🎯 Example User Scenario

Ravi is a Swiggy delivery partner in Hyderabad earning ₹12,000 per week. During heavy rain, he is unable to complete deliveries and loses income. With GigShield, Ravi pays a small weekly premium and receives automatic compensation when disruptions like rain or high AQI affect his work.

---

## ⚙️ System Workflow

1. User registers
2. Pays weekly premium
3. System monitors disruptions
4. Trigger condition met
5. Claim auto-approved
6. Instant payout processed

---

## 💸 Weekly Premium Model

| Plan     | Price     | Coverage      |
| -------- | --------- | ------------- |
| Basic    | ₹49/week  | Weather only  |
| Standard | ₹99/week  | Weather + AQI |
| Premium  | ₹179/week | All triggers  |

### AI Dynamic Pricing

* Based on city risk
* Weather forecast
* Claim history

---

## ⚡ Parametric Triggers

| Category  | Example          |
| --------- | ---------------- |
| Weather   | Heavy rain, heat |
| Pollution | AQI > 300        |
| Social    | Curfew           |
| Platform  | App outage       |

---

## 🤖 AI/ML Components

### 1. Risk Prediction

* Predict disruption probability

### 2. Dynamic Pricing

* Adjust weekly premiums

### 3. Fraud Detection

* GPS mismatch detection
* Duplicate claims
* Activity validation

---

### 🧠 How AI Works (Simplified)

GigShield uses a rule-based and data-driven approach in Phase 1:

- Inputs:
  - City risk level
  - Weather forecasts
  - Historical disruption data
  - User earnings patterns

- Processing:
  - Risk score is calculated using weighted factors
  - Fraud signals are analyzed using behavioral patterns

- Output:
  - Weekly premium is dynamically assigned
  - Claims are automatically triggered when thresholds are met

---

## 🛡️ Adversarial Defense & Anti-Spoofing Strategy

### 1. Differentiation: Real vs Spoofed Worker

GigShield does not rely solely on GPS data. Instead, it uses multi-signal validation to distinguish genuine delivery workers from malicious actors:
📍 Location consistency over time
Real users show natural movement patterns, while spoofed locations often appear static or jump unrealistically.
📱 Device motion analysis (accelerometer/gyroscope)
Active delivery involves continuous movement; spoofed users typically remain stationary.
🛵 Platform activity correlation
Cross-verification with delivery app usage (order acceptance, activity logs) ensures the worker is genuinely active.
🌧️ Environmental consistency check
Claims are validated against nearby users and regional disruption patterns. Isolated or inconsistent claims are flagged.

### 2. Data Signals Beyond GPS
To detect coordinated fraud (e.g., GPS spoofing syndicates), GigShield analyzes multiple data layers:
- Device sensor data (accelerometer, gyroscope)
- Network signals (cell tower triangulation, IP consistency)
- App usage patterns
- Historical behavior
- Crowd intelligence
- Weather + traffic correlation
- Device fingerprinting
👉 These inputs are combined into a behavioral trust score for each claim.

### 3. UX Balance: Protecting Honest Workers
GigShield ensures fraud prevention does not harm genuine users:
✅ Soft flagging instead of instant rejection
⏳ Delayed verification for suspicious claims
📩 Users are notified: “Verification in progress due to unusual activity”
🤖 AI confidence scoring determines payout decisions

If uncertainty remains:
-Partial payout is released immediately
-Remaining amount is processed after validation

👉 This multi-layered defense ensures resilience against large-scale coordinated fraud attacks and protects system integrity.

---

## 🏗️ System Architecture (Simplified)

```
External APIs → Event Processing → AI Engine → Backend → Payout System → User App
```

---

### ⚙️ How the System Works Internally

1. External APIs provide real-time data (weather, AQI)
2. Event processing engine evaluates disruption conditions
3. AI module calculates risk and validates claims
4. Backend system processes payouts
5. User receives instant notification and compensation

---

## 🛠️ Tech Stack

### Frontend

* React Native

### Backend

* Node.js + Express
* Python (ML)

### Database

* PostgreSQL

### Integrations

* Weather APIs
* AQI APIs
* Razorpay (payments)

---

## ✨ Key Features

* 🤖 Automated claims
* ⚡ Instant payouts
* 📊 AI pricing
* 📱 Mobile-first UX
* 🛡️ Fraud detection

---

## 🔮 Future Enhancements

* Multi-language support
* Platform integrations (Swiggy/Zomato APIs)
* Advanced ML models
* Real-time dashboards

---

## 🗓️ Roadmap

**Phase 1:** Idea + Prototype ✅
**Phase 2:** AI + Automation
**Phase 3:** Scale + Optimization

---

## 👥 Team

* AI/ML Engineer
* Backend Developer
* Frontend Developer

---

## 📜 License

MIT License

---

<div align="center">

**GigShield — When disruptions stop work, we protect income.**

</div>
