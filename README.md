# 🔐 Password Manager
### Developed & Designed by **Noshitha Yadala** & **Vignesh Yadala** — © 2026

---

## 📌 About
A cloud-encrypted password vault built with Firebase Authentication + Firestore.  
Store, manage, and generate strong passwords — private, cross-device, always safe.

---

## ✨ Features
- 🔐 Secure login with email verification
- ☁️ Cloud-synced vault (Firebase Firestore)
- 🗂 Categorized entries (Social, Work, Finance, Email, Shopping, Other)
- ⚡ Strong password generator with custom options
- 📋 One-click copy for usernames & passwords
- 🛡 Security tips & best practices page
- 📱 Fully responsive — mobile & desktop
- 🌌 Animated starfield background

---

## 🚀 Setup Instructions

### 1. Create a Firebase Project
1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add Project** → enter a name → Continue
3. Enable **Google Analytics** (optional) → Create Project

### 2. Enable Authentication
1. In Firebase Console → **Authentication** → **Get Started**
2. Under **Sign-in method** → Enable **Email/Password**

### 3. Enable Firestore Database
1. In Firebase Console → **Firestore Database** → **Create Database**
2. Choose **Start in test mode** → Select your region → Enable

### 4. Get Your Firebase Config
1. In Firebase Console → **Project Settings** (gear icon)
2. Under **Your apps** → Click **</>** (Web app)
3. Register the app → Copy the `firebaseConfig` object

### 5. Add Config to index.html
Open `index.html` and replace the placeholder config:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",               // ← Replace
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 6. Open the App
Simply open `index.html` in your browser — no build step needed!

---

## 📁 Project Structure

```
PasswordManager/
├── index.html        ← Main app (all-in-one HTML)
├── README.md         ← This file
└── COMMANDS.md       ← Command Prompt setup commands
```

---

## 🔒 Security Note
Your vault is stored in Firestore and is only accessible by your authenticated account.  
No one — not even the developers — can read your passwords.

---

## 👨‍💻 Developers

| Name | Role |
|------|------|
| **Noshitha Yadala** | Developer & Designer |
| **Vignesh Yadala** | Developer & Designer |

---

*Password Manager — All Rights Reserved © 2026*
