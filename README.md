# 🚨 Emergency Rescue System

## Mobile-Based Real-Time Health Alert System for Emergency Notification and Location-Aware Rescue Coordination

A mobile-based emergency health alert system designed to provide rapid emergency notification, real-time location sharing, and coordinated rescue support during critical situations.

The system enables users to trigger an emergency alert with a single action. The alert is distributed to designated contacts and emergency responders, while the user's current location is shared to support faster rescue coordination.

---
<img width="341" height="711" alt="image" src="https://github.com/user-attachments/assets/6305d025-0b92-4c2d-9713-e7915db1c1dd" />
<img width="341" height="711" alt="image" src="https://github.com/user-attachments/assets/60a5416d-fc5f-4585-93fa-3b16017ce829" />
<img width="336" height="700" alt="image" src="https://github.com/user-attachments/assets/6e4e205c-8726-4bc7-913c-1f113d0fc803" />
<img width="347" height="725" alt="image" src="https://github.com/user-attachments/assets/7b187200-968d-4757-b7c7-4869573f3dc3" />

## 📌 Overview

During medical emergencies, delays in communication and difficulty locating the affected person can significantly increase the risk of serious consequences.

The **Emergency Rescue System** addresses these challenges by integrating:

* One-click emergency SOS activation
* Real-time GPS location tracking
* Multi-role emergency notifications
* Firebase-based cloud synchronization
* Push notification delivery
* SMS fallback communication
* Location-aware rescue coordination

The system was developed and evaluated as part of a master's research project focusing on real-time emergency communication and location-aware rescue support.

---

## ✨ Key Features

### 🚨 One-Click SOS Emergency Alert

Users can activate an emergency alert quickly using a simple SOS function.

The system automatically:

1. Creates an emergency event
2. Captures the user's current location
3. Sends emergency notifications
4. Shares location information with authorized users
5. Tracks the emergency status

---

### 📍 Real-Time Location Tracking

The system uses GPS and geolocation services to determine the user's current location.

Location information can be used to:

* Identify the emergency location
* Support rescue coordination
* Help responders locate the affected user
* Display the emergency position on a map

---

### 🔔 Push Notifications

Emergency alerts are delivered using **Firebase Cloud Messaging (FCM)**.

Notifications can be sent to:

* Relatives
* Emergency responders
* Hospital users
* Other authorized users

---
<img width="1659" height="886" alt="image" src="https://github.com/user-attachments/assets/730b31b0-8670-4ed7-b713-a9852928b9ef" />

### 📱 SMS Fallback Communication

When Internet connectivity is unavailable or unreliable, the system supports SMS-based emergency communication as a backup mechanism.

This improves communication reliability in situations where mobile data connectivity may be limited.

---

### ☁️ Firebase Cloud Integration

The system uses Firebase services for cloud-based communication and data management.

Implemented Firebase services include:

* Firebase Authentication
* Cloud Firestore
* Firebase Cloud Messaging
* Real-time data synchronization

---

### 👥 Multi-Role User Support

The system supports different types of users with role-based functionality:

* **Patient / User**
* **Relative / Family Member**
* **Emergency Responder**
* **Hospital User**
* **Administrator**

Each role can access functions appropriate to its responsibilities.
<img width="1302" height="860" alt="image" src="https://github.com/user-attachments/assets/eaa9ac10-ed2c-4591-bcc7-ae31d44ffe3d" />

---

### 📊 Emergency Event Management

Emergency events can be created and managed through the system.

The system supports:

* Emergency event creation
* Emergency status tracking
* Location sharing
* Notification management
* Emergency response coordination

---

## 🏗️ System Architecture

```text
┌─────────────────────────┐
│       Mobile User       │
│                         │
│   One-Click SOS Alert   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│      GPS / Location     │
│        Services         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│      Firebase Cloud     │
│                         │
│  Authentication         │
│  Cloud Firestore        │
│  Cloud Messaging        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│   Emergency Notification│
│                         │
│  Relatives              │
│  Responders             │
│  Hospital Users         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│     Rescue Coordination │
│                         │
│  Location-Aware Response│
└─────────────────────────┘
```

---

## 🛠️ Technology Stack

### Mobile Application

* **Flutter**
* **Dart**
* **Android**

### Cloud Services

* **Firebase Authentication**
* **Cloud Firestore**
* **Firebase Cloud Messaging (FCM)**

### Location Services

* **GPS**
* **Geolocation Services**
* **Google Maps**

### Communication

* **Push Notifications**
* **SMS Fallback**

### Network Environments

* **Wi-Fi**
* **4G Mobile Network**

---

## 🔐 Security and Privacy

The system is designed to protect emergency-related information through:

* User authentication
* Role-based access control
* Authorized location sharing
* Secure cloud-based data management
* Controlled access to emergency information

Future improvements will further strengthen security and privacy protection.

---

## 🧪 System Evaluation

The system was evaluated using controlled experiments involving:

* **25 Android smartphones**
* **Wi-Fi network conditions**
* **4G mobile network conditions**

The evaluation focused on:

* Notification delivery time
* GPS location accuracy
* Firebase synchronization delay
* Responder awareness time
* Battery consumption
* System communication reliability

---

## 📈 Research Contribution

This research presents a mobile-based emergency alert system that combines:

> **Rapid SOS activation + Real-time location sharing + Multi-role notifications + Cloud synchronization + SMS fallback communication**

The system aims to improve emergency communication and support faster, location-aware rescue coordination.

---

## 🔮 Future Work

Future improvements include:

* Enhanced system security and data privacy
* AI-based emergency prediction and decision support
* AI-based risk detection and personalized health alerts
* Large-scale real-world testing
* Improved system scalability and reliability
* Enhanced location accuracy
* Integration with emergency services
* Improved offline functionality
* Further usability studies
* Research paper publication

---

## 🎓 Research Project

This project was developed as part of a master's research project.

### Research Area

* Mobile Health (mHealth)
* Emergency Communication
* Health Information and Communication Technology
* Location-Aware Systems
* Real-Time Notification Systems
* Rescue Coordination

---

## 👨‍💻 Author

**Mohammad Abdur Rahman**

Master's Student
Graduate School of Science and Engineering
Saga University, Japan

---

## 📄 License

This project is developed for academic and research purposes.

For further information about using or modifying this system, please contact the author (abdrahmancse@gmail.com).
