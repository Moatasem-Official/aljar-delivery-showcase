# Aljar L-Aljar (الجار للجار) — Saudi Food Delivery Ecosystem Case Study

[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6761579224)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.saudidelivery.aljarleljar)
[![Flutter](https://img.shields.io/badge/Flutter-Customer%20%2B%20Partner%20Apps-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Release](https://img.shields.io/badge/Customer%20App-v1.9.22%2B140-E65100?style=for-the-badge)](#multi-app-ecosystem)

> **Public Case Study Repository:** Proprietary client source code and credentials remain private. This repository highlights the live multi-app Flutter architecture, real-time tracking pipeline, and Google Play / App Store delivery milestones for **Aljar L-Aljar**.

---

## Live Store Releases

- **Apple App Store (Customer App):** [Aljar L-Aljar on App Store](https://apps.apple.com/app/id6761579224)
- **Google Play Store (Customer App):** [Aljar L-Aljar on Google Play (`com.saudidelivery.aljarleljar`)](https://play.google.com/store/apps/details?id=com.saudidelivery.aljarleljar)
- **Production Access:** Granted Google Play production access (May 2026) and shipped continuously across both iOS and Android (`v1.9.22+140` Customer · `v1.1.2+13` Partner/Ops).

---

## Showcase Screenshots

| Platform Overview | Splash & Localization | Smart Onboarding |
| :---: | :---: | :---: |
| ![Overview](./screenshots/01-overview.png) | ![Splash](./screenshots/02-splash.png) | ![Onboarding](./screenshots/03-onboarding.png) |

| Restaurants & Cafés | Real-Time Offers & Alerts | Live Map & Address Pinning |
| :---: | :---: | :---: |
| ![Home Restaurants](./screenshots/04-home-restaurants.png) | ![Notifications](./screenshots/05-notifications-offers.png) | ![Live Map Tracking](./screenshots/06-live-map-tracking.png) |

---

## Multi-App Ecosystem

Aljar L-Aljar is engineered as a **two-app Flutter suite** backed by a real-time Node.js + SQL Server platform:

1. **Customer App (`v1.9.22+140`)** — 10 Clean Architecture features (`splash`, `on_boarding`, `auth`, `home`, `cart`, `orders`, `wallet`, `loyalty`, `notifications`, `profile`).
2. **Admin / Restaurant / Driver App (`v1.1.2+13`)** — Multi-module Clean Architecture (`modules/admin`, `modules/restaurant`, `modules/driver`) with role-scoped navigation via `go_router`, kitchen/order printing (`pdf` + `printing`), analytics (`fl_chart`), and live delivery dispatch.

```mermaid
flowchart LR
    subgraph Apps["Flutter Mobile Suite"]
        CUST["Customer App (v1.9.22+140)\nOrdering · Wallet · Loyalty · Map Tracking"]
        REST["Restaurant Module\nMenu · Coupons · Offers · Kitchen Orders"]
        DRV["Driver Module\nActive Deliveries · Navigation · Reports"]
        ADM["Admin Module\nRestaurants · Drivers · Bank Transfers · Delivery Zones"]
    end

    subgraph Realtime["Transport & Services"]
        API["REST API (Dio)"]
        WS["WebSockets (web_socket_channel)"]
        MAPS["Google Maps & Geolocator"]
        PAY["Paymob SDK + In-App Wallet"]
        OPS["FCM + Crashlytics + Shorebird OTA"]
    end

    CUST & REST & DRV & ADM --> API
    CUST & REST & DRV --> WS
    CUST & DRV --> MAPS
    CUST --> PAY
    Apps --> OPS
```

---

## Core Engineering Highlights

- **Real-Time WebSocket Order Tracking & Live Maps:** Combined `web_socket_channel` event streams with `google_maps_flutter` and `geolocator`/`geocoding` so customers track driver progress and pin delivery locations accurately across Saudi neighborhoods.
- **Paymob Checkout, Customer Wallet & Loyalty Engine:** Integrated `flutter_paymob_sdk` alongside an in-app wallet ledger and points-based loyalty system (`features/wallet`, `features/loyalty`).
- **Role-Segmented Partner Super-App:** Designed a single maintainable codebase (`modules/admin`, `modules/restaurant`, `modules/driver`) sharing `core/` networking, theme, and auth while keeping each operational role strictly isolated.
- **Thermal/PDF Receipt Printing & Analytics:** Added `pdf` + `printing` order receipts and `fl_chart` revenue/delivery reporting for merchants and drivers.
- **Continuous Mobile Operations:** Protected production reliability with `firebase_crashlytics`, `firebase_messaging`, forced/optional `upgrader` prompts, and `shorebird` OTA patches.

---

## Tech Stack

| Layer | Customer App | Partner (Admin / Restaurant / Driver) App |
| :--- | :--- | :--- |
| **State & Routing** | `flutter_bloc`, `equatable`, `get_it`, `dartz` | `flutter_bloc`, `go_router`, `freezed`, `get_it`, `dartz` |
| **Networking & Live Sync** | `dio`, `web_socket_channel`, `connectivity_plus` | `dio`, `web_socket_channel`, `internet_connection_checker_plus` |
| **Maps & Location** | `google_maps_flutter`, `geolocator`, `geocoding` | `google_maps_flutter`, `geolocator`, `geocoding` |
| **Payments & Docs** | `flutter_paymob_sdk`, Wallet & Loyalty modules | `pdf`, `printing`, `fl_chart` |
| **Auth & Alerts** | `firebase_auth`, `pinput`, Google/Apple Sign-In, `firebase_messaging` | `firebase_messaging`, `flutter_local_notifications` |
| **Release & Reliability** | `firebase_crashlytics`, `shorebird`, `upgrader` | `shorebird`, `upgrader`, `easy_localization` |

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (Flutter · Dart · iOS & Android)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · `moatasemnagy3@gmail.com`
