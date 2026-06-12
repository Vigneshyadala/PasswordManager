<div align="center">

<img src="https://img.shields.io/badge/Password%20Manager-v1.0-blueviolet?style=for-the-badge&logo=firebase&logoColor=white" alt="Version"/>
<img src="https://img.shields.io/badge/Firebase-Powered-orange?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase"/>
<img src="https://img.shields.io/badge/Status-Live-success?style=for-the-badge" alt="Status"/>
<img src="https://img.shields.io/badge/Platform-Web%20%7C%20Mobile-blue?style=for-the-badge" alt="Platform"/>

# 🔐 Password Manager
### *Secure. Private. Always with you.*

> A cloud-encrypted password vault built with Firebase — private, cross-device, always safe.

**Developed & Designed by [Vignesh Yadala](https://github.com/Vigneshyadala) & Noshitha Yadala — © 2026**

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-passwordmanager--79525.web.app-blueviolet?style=for-the-badge)](https://passwordmanager-79525.web.app)
[![GitHub](https://img.shields.io/badge/GitHub-Vigneshyadala-black?style=for-the-badge&logo=github)](https://github.com/Vigneshyadala/PasswordManager)

</div>

---

## 📌 About

A fully functional, cloud-synced **Password Manager** web app built from scratch using **Firebase Authentication** and **Firestore Database**. Every password is locked to your account — no one else can access it.

Built for both **desktop and mobile** with a sleek dark UI, animated starfield background, and zero installation required.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔐 **Secure Authentication** | Email/password login with email verification |
| ☁️ **Cloud Sync** | Passwords stored securely in Firebase Firestore |
| 🗂️ **Categories** | Organize by Social, Work, Finance, Email, Shopping, Other |
| ⚡ **Password Generator** | Generate strong random passwords instantly |
| 📋 **One-Click Copy** | Copy usernames & passwords with one tap |
| 🛡️ **Security Tips** | Built-in best practices & security advice page |
| 📱 **Fully Responsive** | Works perfectly on mobile & desktop |
| 🌌 **Animated UI** | Beautiful dark theme with starfield background |
| 🔑 **Forgot Password** | Firebase-powered password reset via email |

---

## 🛠️ Tech Stack

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

</div>

- **Frontend** — HTML5, CSS3, Vanilla JavaScript
- **Authentication** — Firebase Auth (Email/Password)
- **Database** — Firebase Firestore
- **Hosting** — Firebase Hosting
- **Fonts** — Space Grotesk, Inter (Google Fonts)

---

## 🚀 Setup Instructions

### 1️⃣ Create a Firebase Project
1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add Project** → enter a name → Continue
3. Enable **Google Analytics** (optional) → Create Project

### 2️⃣ Enable Authentication
1. Firebase Console → **Authentication** → **Get Started**
2. **Sign-in method** → Enable **Email/Password**

### 3️⃣ Enable Firestore Database
1. Firebase Console → **Firestore Database** → **Create Database**
2. Choose **Start in test mode** → Select your region → Enable

### 4️⃣ Set Firestore Security Rules
Go to **Firestore → Rules** and paste:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### 5️⃣ Get Your Firebase Config
1. Firebase Console → **Project Settings** ⚙️
2. Under **Your apps** → Click **</>** (Web app)
3. Copy the `firebaseConfig` object

### 6️⃣ Add Config to index.html
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 7️⃣ Deploy to Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

---

## 📁 Project Structure

```
PasswordManager/
├── 📄 index.html        ← Main app (all-in-one HTML, CSS, JS)
├── 📄 404.html          ← Custom 404 page
├── 📄 firebase.json     ← Firebase Hosting config
├── 📄 .firebaserc       ← Firebase project config
├── 📄 README.md         ← This file
└── 📄 .gitignore        ← Git ignore rules
```

---

## 🔒 Security

- ✅ All passwords stored in **Firebase Firestore** under your authenticated UID
- ✅ **Security rules** ensure only you can access your own data
- ✅ Email verification required on signup
- ✅ No one — not even the developers — can read your passwords
- ✅ Firebase handles all authentication securely

---

## 📸 Screenshots

> 🌐 Try it live → [passwordmanager-79525.web.app](https://passwordmanager-79525.web.app)

---

## 👨‍💻 Developers

<div align="center">

| Name | Role | GitHub |
|------|------|--------|
| **Vignesh Yadala** | Developer & Designer | [![GitHub](https://img.shields.io/badge/GitHub-Vigneshyadala-black?style=flat&logo=github)](https://github.com/Vigneshyadala) |
| **Noshitha Yadala** | Developer & Designer | — |

</div>

---

<div align="center">

**🔐 Password Manager — All Rights Reserved © Noshitha & Vignesh 2026**

*Built with using Firebase & JavaScript*

</div>