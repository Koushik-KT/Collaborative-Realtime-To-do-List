# Collaborative Real-Time To-Do List

This project is a **full-stack, single-file web application** demonstrating real-time collaboration, front-end engineering, and cloud-based data persistence using Firestore and Firebase Auth.

It is designed to showcase **production-grade, real-time application design** using minimal code and no backend servers.

---

## 🚀 Technology Stack

| Layer | Technology | Purpose |
|------|------------|---------|
| **Frontend** | HTML5, Vanilla JavaScript (ES Modules), Tailwind CSS (CDN) | Lightweight, responsive UI |
| **Database** | Google Cloud Firestore | Real-time storage & sync |
| **Authentication** | Firebase Auth (Anonymous / Custom Token) | Identifies users and secures data |

---

## ✨ Features

### 🔄 Real-Time Collaboration  
Changes such as adding, completing, or removing tasks sync instantly across all connected clients via Firestore listeners.

### 🧩 Persistent Cloud Storage  
All tasks are stored in Firestore, ensuring permanent availability across sessions and devices.

### ⚡ Mass Actions with Firestore Write Batches  
Efficiently perform actions like:

- Mark all tasks as complete  
- Clear all completed tasks  

### 🆔 User Ownership Logic  
Each user sees a truncated user ID, and the UI hides the delete button for tasks not owned by the current user.

### 📱 Responsive UI  
Styled using Tailwind CSS for a clean, modern, mobile-friendly interface.

---

## ⚠️ Important Setup & Deployment Notes

This application relies on three global variables that must be defined before the script executes:

- `__app_id`
- `__firebase_config`
- `__initial_auth_token`

These are normally injected by a hosting environment, but for local hosting, **you must set them yourself**.

---

## 🏗️ 1. Firebase Project Setup

1. Create a Firebase Project in **Google Cloud Console** or **Firebase Console**.
2. Enable **Firestore (Native mode)**.
3. Enable **Authentication → Anonymous Sign-In**.
4. Go to **Project Settings → General → Web App** and copy your Firebase config.
5. Use this config as the value for `__firebase_config`.

---

## ⚙️ 2. Environment Configuration

Define these variables in your hosting environment or directly modify your `index.html` file.

| Variable | Description | Example |
|---------|-------------|---------|
| `__firebase_config` | Firebase Web App Config JSON | `{ apiKey: "AIza...", projectId: "my-todo-app" }` |
| `__app_id` | Unique app identifier used in Firestore paths | `"todo-app-v1"` |
| `__initial_auth_token` | Custom token (optional) | `null` |

---

## 🔐 3. Firestore Security Rules

```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data/todos/{document=**} {
      allow read, write: if request.auth.uid != null;
    }
  }
}
```

---

## 🎯 Why This Project Is Resume-Worthy

This application demonstrates:

- Real-time frontend engineering  
- Firebase Auth integration  
- Firestore data modeling  
- Collaborative UX patterns  
- BaaS-driven full-stack development  
- Production-ready security rules  

It is an excellent showcase of **modern web application development** without maintaining backend servers.
