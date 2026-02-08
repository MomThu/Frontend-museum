# Museum Mobile App

A React Native mobile application for museum management, allowing users to browse artifacts, purchase tickets and souvenirs, and view events.

## Features

- User authentication (Login/Register with Google Sign-in)
- Browse museum artifacts and exhibitions
- View and book museum events
- Purchase tickets and souvenirs
- QR code scanning for tickets
- Order tracking and management
- Admin dashboard for museum management

## Prerequisites

- [Java SDK 15+](https://www.oracle.com/java/technologies/javase-jdk15-downloads.html)
- [Node.js](https://nodejs.org/en/download/)
- [Android Studio](https://developer.android.com/studio)
- React Native CLI: `npm install -g react-native-cli`

## Backend Server

This app requires a backend server. Get it here: [museum.server](https://github.com/theminkantoso/museum.server)

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure Android:**
   - Install Android SDK through Android Studio
   - Set up an emulator (Android Studio AVD or Genymotion)
   - Verify installation:
     ```bash
     java -version
     emulator -list-avds
     adb
     react-native -h
     ```

3. **Update server URL** in `config.js` to point to your backend server

## Running the App

```bash
npx react-native run-android
```

## Tech Stack

- React Native 0.66.3
- React Navigation 6.x
- React Native Paper (UI components)
- Google Sign-in
- QR Code Scanner
- Camera & Image Picker
- MoMo SDK (payment integration)

## License

Private project

