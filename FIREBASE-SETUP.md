# Firebase Authentication Setup Guide

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project" or select an existing project
3. Follow the setup wizard to create your project

## Step 2: Enable Email/Password Authentication

1. In Firebase Console, go to **Authentication** > **Sign-in method**
2. Click on **Email/Password**
3. Enable "Email/Password" authentication
4. Click **Save**

## Step 3: Get Your Firebase Configuration

1. In Firebase Console, click the gear icon ⚙️ next to "Project Overview"
2. Select **Project settings**
3. Scroll down to "Your apps" section
4. Click the **</>** (Web) icon to add a web app
5. Register your app (you can skip app nickname)
6. Copy the Firebase configuration object

## Step 4: Update Your Application

Replace the Firebase configuration in these files:
- `templates/base.html`
- `templates/signin.html`
- `templates/signup.html`

Find this section in each file:
```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

Replace with your actual Firebase config values.

## Step 5: Test the Application

1. Start your Flask app:
   ```powershell
   cd D:\ecommerce-ai-agent-complete\ecommerce-ai-agent
   .\venv\Scripts\python.exe app.py
   ```

2. Open http://127.0.0.1:8000 in your browser

3. Click "Sign Up" to create a new account

4. After signing up, you'll be redirected to the home page

5. Click "Sign Out" to log out

## Features

- ✅ User registration with email/password
- ✅ User sign in
- ✅ Session management
- ✅ Protected routes (can be extended)
- ✅ User info displayed in navbar
- ✅ Secure password storage (handled by Firebase)

## Security Notes

- Firebase handles all password hashing and security
- Never store passwords in your application
- All authentication is handled client-side with Firebase SDK
- Firebase automatically handles password validation and security best practices


