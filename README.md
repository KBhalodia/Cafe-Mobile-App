# RU Donuts – Android Ordering App

An Android point-of-sale (POS) ordering app for managing donut shop orders.  
Users can create and customize donut, coffee, and sandwich items, add them to an order, review totals, place orders, browse placed orders, and cancel orders — all through a multi-screen mobile UI.

This project is the Android adaptation of a multi-phase academic project and implements the functional requirements from the JavaFX version (excluding order export).

---

## Features

- 🍩 Donut ordering with a scrollable list of options (RecyclerView + images)
- ☕ Coffee customization (size + add-ins) with dynamic pricing
- 🥪 Sandwich builder (protein + bread + add-ons) with dynamic pricing
- 🧾 Order management: add/remove items, view current order totals (subtotal + tax + total)
- 🗂 Browse placed orders and cancel orders
- ✅ Uses Android UI patterns: Toast, AlertDialog, Spinner, ListView, ImageView

---

## Tech & Architecture

- **Platform:** Android (tested with Pixel 3a XL API 34)
- **Language:** Java
- **UI:** Multiple Activities (or Fragments) with XML layouts
- **Patterns:** Singleton for shared app data across screens

---

## Running the App

1. Open the project in **Android Studio**
2. Sync Gradle
3. Run on an emulator (recommended): **Pixel 3a XL API 34**
4. Launch the app from the emulator

---

## Author

**Kavya Bhalodia**  
Computer Science @ Rutgers University


