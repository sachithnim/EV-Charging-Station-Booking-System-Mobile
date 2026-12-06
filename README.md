# EV Charging Station Booking System – Mobile App

Android app for the EV Charging Station Booking System. **EV owners** find charging stations on a map, book a slot and show a QR code at the station; **station operators** scan that QR code to verify the booking and mark it complete.

The web portal and the ASP.NET Core API it talks to are in **[EV-Charging-Station-Booking-System](https://github.com/sachithnim/EV-Charging-Station-Booking-System)**.

🌐 Project page: **[sachithwasala.me/project/ev-charging-station-booking](https://sachithwasala.me/project/ev-charging-station-booking/)**

---

## Features

**EV owners**
- Register and sign in with their NIC (the sign-in token is stored and sent with each API call)
- See charging stations on Google Maps and book a slot with a date and time picker
- View, update and cancel bookings; each booking has a QR code to show at the station
- Edit the profile, change the password or deactivate the account

**Station operators**
- Sign in with a username to their own dashboard
- Scan a booking's QR code with the camera
- See the booking details and mark the charging session complete

## Tech stack

| Part | Stack |
|---|---|
| Language | Java 11, Android SDK 34 (min SDK 24) |
| UI | Material Components, fragments with bottom navigation, view binding |
| Maps and location | Google Maps SDK, Play Services Location |
| QR codes | ZXing (generate), CameraX + ML Kit barcode scanning (scan) |
| Local storage | SQLite (owner profile) |
| Backend | REST API in ASP.NET Core 8 with MongoDB ([web repo](https://github.com/sachithnim/EV-Charging-Station-Booking-System)) |

## Running it

1. **Start the API** from the web repo, and note your computer's local IP address (the phone or emulator must reach it).
2. **Point the app at the API:** the base URL is set in `BASE_URL` in the files under `app/src/main/java/com/example/ev_mobile/services/` (currently `http://192.168.1.8:5263/api`). Change it to your API's address.
3. **Add a Google Maps key:** create an API key with the *Maps SDK for Android* enabled, then add it to `local.properties` in the project root (this file is never committed):
   ```properties
   MAPS_API_KEY=your_key_here
   ```
4. **Open the project in Android Studio**, let Gradle sync, and run the `app` configuration on a device or emulator. The camera is needed for QR scanning.

## Project structure

```
app/src/main/java/com/example/ev_mobile/
├── activities/   splash, sign in, register, owner and operator dashboards, QR scanner, booking details
├── fragments/    home (map and booking), bookings, profile
├── services/     REST calls: bookings, charging stations, EV owners, profile
├── db/           SQLite helper
├── Models/       EVOwner
└── util/         token storage
```

## Team

A team project by [@inupaUdara](https://github.com/inupaUdara), [@Thilini-P](https://github.com/Thilini-P), [@Yasindu07](https://github.com/Yasindu07) and [@sachithnim](https://github.com/sachithnim).

[@sachithnim](https://github.com/sachithnim) built the home screen (station map and booking) and the charging station service.
