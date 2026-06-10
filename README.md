# India Post

An Android application built to control and manage data for an ESP32-based display/device over Wi‑Fi.

## Overview

This project includes:

- A **login screen** with a simple admin check
- A **main screen** with 15 input fields for sending data
- A **Wi‑Fi device finder/status** check
- Buttons to **Send**, **Clear**, **Test Pattern**, and open **Wi‑Fi settings**
- **Wi‑Fi credential update** support through a dialog
- **Local data saving/loading** using `SharedPreferences`

The app communicates with an ESP32 device at `192.168.4.1` using HTTP requests.

## Features

- Login with preset credentials
- Send data from multiple fields to the ESP32
- Clear the display on the device
- Send a test pattern to verify device output
- Save entered values locally and reload them later
- Update SSID and password remotely through the app
- Show connection status for the device

## Tech Stack

- **Language:** Java
- **UI:** XML layouts
- **Networking:** OkHttp
- **Storage:** SharedPreferences
- **Platform:** Android

## Project Structure

```text
app/
├── src/main/
│   ├── AndroidManifest.xml
│   ├── java/com/example/indiapost/
│   │   ├── LoginActivity.java
│   │   └── MainActivity.java
│   └── res/
│       ├── layout/
│       │   ├── activity_login.xml
│       │   └── activity_main.xml
│       ├── drawable/
│       └── values/
│           ├── strings.xml
│           ├── colors.xml
│           └── themes.xml
```

## Main Screens

### 1. Login Screen
- Username and password form
- Successful login opens the main screen

### 2. Main Screen
- Header with India Post styling
- Input fields for sending values
- Wi‑Fi connection/status controls
- Save / clear / test / send actions

## Default Login Credentials

- **Username:** `admin`
- **Password:** `1234`

## API / Device Endpoints

The app uses HTTP requests to the ESP32 device:

- `/test` — send test pattern
- `/clear` — clear display
- `/setwifi` — update Wi‑Fi credentials
- Base device IP: `192.168.4.1`

## Prerequisites

- Android Studio
- Android SDK
- ESP32 device or compatible Wi‑Fi endpoint
- Device/app running on the same network or ESP32 access point mode

## How to Run

1. Open the project in Android Studio.
2. Sync Gradle.
3. Check the ESP32 IP in `MainActivity.java` if your device uses a different address.
4. Connect a device or emulator.
5. Run the app.

## GitHub Upload Steps

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
