# Movie Ticket Booking App

A native Android movie ticket booking app with separate user and admin experiences. Users can browse movies, book tickets, update or cancel bookings, and view their history. Admins can manage movies, users, and all bookings.

## Features

### Users
- Create an account and sign in
- Browse active movies
- Book tickets and view the total price
- Update or cancel current bookings
- View booking history
- Update profile information

### Admins
- Add, edit, and remove movies
- Manage ticket availability and show times
- View and manage all bookings
- View registered users

## Tech Stack

- **Platform:** Android
- **Language:** Java
- **Minimum SDK:** API 24 (Android 7.0)
- **Target SDK:** API 35
- **Build System:** Gradle with Kotlin DSL
- **UI:** XML layouts, Material Design, View Binding
- **Navigation:** Android Fragments and Bottom Navigation
- **Backend:** Firebase Authentication and Cloud Firestore
- **IDE:** Android Studio

## Firebase Collections

- `users` — account details and role (`user` or `admin`)
- `movies` — movie details, show times, pricing, status, and ticket availability
- `bookings` — ticket reservations and booking history

## Prerequisites

- Android Studio
- JDK 11
- Android SDK 35
- A device or emulator running Android 7.0 (API 24) or newer
- A Firebase project with Email/Password Authentication and Cloud Firestore enabled

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/ThamanGurung01/Movie-Ticket-Booking-App.git
   cd Movie-Ticket-Booking-App
   ```

2. Open the project in Android Studio.

3. Connect the app to Firebase:
   - Add an Android app in Firebase Console with package name `com.app.movieticketbookingapp`.
   - Download `google-services.json`.
   - Place it in the `app/` directory.
   - Enable **Email/Password** in Firebase Authentication.
   - Create a Cloud Firestore database.

4. Use the Gradle sync prompt in Android Studio, then run the app on an emulator or Android device.
