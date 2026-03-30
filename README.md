# Remainder_ap
This is a simple and clean Reminder App built using Flutter. It demonstrates core app development concepts such as navigation, form validation, state management, and CRUD operations using a mock in-memory database.
# Reminder App (Flutter)

A simple Flutter-based Reminder App that allows users to create, view, and delete reminders with date and time support.

---

## 🚀 Features

* 🔐 Login screen with validation
* ⏳ Splash screen with loading animation
* 📋 View list of reminders
* ➕ Add new reminders with date & time picker
* 🗑️ Delete reminders with confirmation dialog
* 🔄 Pull-to-refresh functionality
* 📅 Formatted date and time display
* ⚡ Smooth navigation between screens

---

## 🏗️ Project Structure

```
lib/
│
├── main.dart                # Entry point of the application
│
├── MockDatabaseHelper      # Simulated database class
├── SplashScreen            # Initial loading screen
├── LoginScreen             # User login UI
├── ReminderScreen          # Main screen showing reminders
└── AddReminderScreen       # Screen to add new reminders
```

---

## 🧠 How It Works

### 1. Mock Database

* Uses an in-memory list to store reminders
* Supports:

  * Insert
  * Fetch
  * Delete
* Simulates delay using `Future.delayed`

### 2. Navigation Flow

```
SplashScreen → LoginScreen → ReminderScreen → AddReminderScreen
```

---

## 📝 Reminder Data Structure

Each reminder contains:

* `id` (int)
* `title` (String)
* `description` (String, optional)
* `dateTime` (int - timestamp)
* `createdAt` (int - timestamp)

---

## 🛠️ Dependencies

Add this in your `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  intl: ^0.18.0
```

---

## ▶️ Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd reminder_app
```

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Run the app

```bash
flutter run
```

---

## 📸 Screens

* Splash Screen
* Login Screen
* Reminder List Screen
* Add Reminder Screen

---

## ⚠️ Limitations

* No real authentication (mock login)
* Data is not persistent (clears on app restart)
* No notifications or alerts
* No backend integration

---

## 🔮 Future Improvements

* ✅ Add local database (SQLite)
* 🔔 Push notifications for reminders
* ☁️ Cloud sync (Firebase)
* 🔐 Real authentication system
* ✏️ Edit reminder feature

---

## 👨‍💻 Author

Developed as a Flutter learning project.

---

## 📄 License

This project is open-source and free to use.
