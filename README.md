<div align="center">
  <img src="./assets/banner.svg" alt="Aljar L-Aljar — Saudi Multi-App Food Delivery Ecosystem" width="100%" />
</div>

<br />

<div align="center">

[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/aljar-l-aljar/id6761579224)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.saudidelivery.aljarleljar)
[![Flutter](https://img.shields.io/badge/Flutter-Customer%20%2B%20Partner%20Apps-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Customer App](https://img.shields.io/badge/Customer%20App-v1.9.22%2B140-E65100?style=for-the-badge)](#multi-app-ecosystem)
[![Partner App](https://img.shields.io/badge/Partner%20App-v1.1.2%2B13-0F766E?style=for-the-badge)](#multi-app-ecosystem)

</div>

> **Commercial NDA Notice:** Proprietary client source code, database schemas, and production credentials remain private under NDA. This public case study documents the multi-app Flutter ecosystem, real-time WebSocket tracking pipeline, and live App Store &amp; Google Play releases for **Aljar L-Aljar**.

---

## Live Store Releases

- **Apple App Store (Customer App):** [Aljar L-Aljar on App Store](https://apps.apple.com/app/aljar-l-aljar/id6761579224)
- **Google Play Store (Customer App):** [Aljar L-Aljar on Google Play (`com.saudidelivery.aljarleljar`)](https://play.google.com/store/apps/details?id=com.saudidelivery.aljarleljar)
- **Production API &amp; Real-Time Infrastructure:**
  - **API Base:** `https://api.aljarleljar.com` (REST: `https://api.aljarleljar.com/api/v1/`)
  - **WebSocket Gateway:** `wss://api.aljarleljar.com/ws`
  - **Customer Service Portal:** `https://cs.aljarleljar.com`
- **Production Delivery:** Granted Google Play production access (May 2026) with ongoing multi-platform releases (`v1.9.22+140` Customer App · `v1.1.2+13` Admin/Restaurant/Driver Partner App).

---

## Featured Store &amp; App Screens

<div align="center">
  <img src="./screenshots/app-store/00-banner.png" alt="Aljar L-Aljar Store Feature Banner" width="88%" />
</div>

<br />

| Splash &amp; Localization | Restaurants &amp; Cafes | Menu &amp; Categories |
| :---: | :---: | :---: |
| <img src="./screenshots/app-store/01-screen.png" alt="Splash Screen" width="220" /> | <img src="./screenshots/app-store/02-screen.png" alt="Restaurants Feed" width="220" /> | <img src="./screenshots/app-store/03-screen.png" alt="Menu Categories" width="220" /> |

| Cart &amp; Promo Checkout | Google Maps Address Pinning | Live Order Status Timeline |
| :---: | :---: | :---: |
| <img src="./screenshots/app-store/05-screen.png" alt="Cart and Checkout" width="220" /> | <img src="./screenshots/app-store/07-screen.png" alt="Google Maps Pinning" width="220" /> | <img src="./screenshots/app-store/08-screen.png" alt="Live Order Timeline" width="220" /> |

<details>
<summary>View All 10 High-Resolution Store Captures</summary>

| 00 · Store Feature Banner |
| :---: |
| <img src="./screenshots/app-store/00-banner.png" alt="Store Feature Banner" width="520" /> |

| 01 · Splash Launch | 02 · Restaurants Feed | 03 · Menu &amp; Items | 04 · Item Add-Ons | 05 · Cart &amp; Checkout |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./screenshots/app-store/01-screen.png" alt="Screen 01" width="160" /> | <img src="./screenshots/app-store/02-screen.png" alt="Screen 02" width="160" /> | <img src="./screenshots/app-store/03-screen.png" alt="Screen 03" width="160" /> | <img src="./screenshots/app-store/04-screen.png" alt="Screen 04" width="160" /> | <img src="./screenshots/app-store/05-screen.png" alt="Screen 05" width="160" /> |

| 06 · Active Orders | 07 · Google Maps Pin | 08 · Order Timeline | 09 · Live Alerts |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/app-store/06-screen.png" alt="Screen 06" width="160" /> | <img src="./screenshots/app-store/07-screen.png" alt="Screen 07" width="160" /> | <img src="./screenshots/app-store/08-screen.png" alt="Screen 08" width="160" /> | <img src="./screenshots/app-store/09-screen.png" alt="Screen 09" width="160" /> |

</details>

<details>
<summary>View All 6 Storefront Marketing &amp; Onboarding Mockups</summary>

| 01 · App Overview | 02 · Smart Onboarding | 03 · Dining Discovery |
| :---: | :---: | :---: |
| <img src="./screenshots/promo/01-splash.png" alt="Promo 01" width="210" /> | <img src="./screenshots/promo/02-onboarding.png" alt="Promo 02" width="210" /> | <img src="./screenshots/promo/03-restaurants.png" alt="Promo 03" width="210" /> |

| 04 · Offers &amp; Push Alerts | 05 · Delivery Coverage | 06 · Live Dispatch Tracking |
| :---: | :---: | :---: |
| <img src="./screenshots/promo/04-notifications.png" alt="Promo 04" width="210" /> | <img src="./screenshots/promo/05-delivery-map.png" alt="Promo 05" width="210" /> | <img src="./screenshots/promo/06-live-tracking.png" alt="Promo 06" width="210" /> |

</details>

---

## Multi-App Ecosystem

<div align="center">
  <img src="./assets/ecosystem.svg" alt="Aljar L-Aljar Two-App Ecosystem Flow" width="100%" />
</div>

Aljar L-Aljar is engineered as a **two-app Flutter suite** backed by a real-time Node.js + SQL Server platform:

1. **Customer App (`v1.9.22+140`)** — 10 Clean Architecture features (`splash`, `on_boarding`, `auth`, `home`, `cart`, `orders`, `wallet`, `loyalty`, `notifications`, `profile`).
2. **Admin / Restaurant / Driver Partner App (`v1.1.2+13`)** — Multi-module Clean Architecture (`modules/admin`, `modules/restaurant`, `modules/driver`) with role-scoped `go_router` navigation, thermal/PDF kitchen receipts (`pdf` + `printing`), analytics (`fl_chart`), and live delivery dispatch.

```mermaid
flowchart LR
    subgraph Apps["Flutter Mobile Suite"]
        CUST["Customer App (v1.9.22+140)\nOrdering · Wallet · Loyalty · Map Tracking"]
        REST["Restaurant Module\nMenu · Coupons · Offers · Kitchen Orders"]
        DRV["Driver Module\nActive Deliveries · Navigation · Reports"]
        ADM["Admin Module\nRestaurants · Drivers · Bank Transfers · Delivery Zones"]
    end

    subgraph Realtime["Transport & Services (api.aljarleljar.com)"]
        API["REST API (Dio)\napi.aljarleljar.com/api/v1/"]
        WS["WebSockets (web_socket_channel)\nwss://api.aljarleljar.com/ws"]
        CS["Customer Service Portal\ncs.aljarleljar.com"]
        MAPS["Google Maps & Geolocator"]
        PAY["Paymob SDK + In-App Wallet"]
        OPS["FCM + Crashlytics + Shorebird OTA"]
    end

    CUST & REST & DRV & ADM --> API
    CUST & REST & DRV --> WS
    ADM --> CS
    CUST & DRV --> MAPS
    CUST --> PAY
    Apps --> OPS
```

---

## Core Engineering Highlights

- **Real-Time WebSocket Order Tracking &amp; Live Maps:** Combined `web_socket_channel` event streams (`wss://api.aljarleljar.com/ws`) and `dio` REST calls (`https://api.aljarleljar.com/api/v1/`) with `google_maps_flutter` and `geolocator`/`geocoding` so customers track driver progress and pin delivery locations accurately across Saudi neighborhoods.
- **Paymob Checkout, Customer Wallet &amp; Loyalty Engine:** Integrated `flutter_paymob_sdk` alongside an in-app wallet ledger and points-based loyalty system (`features/wallet`, `features/loyalty`).
- **Role-Segmented Partner Super-App:** Designed a single maintainable codebase (`modules/admin`, `modules/restaurant`, `modules/driver`) sharing `core/` networking, theme, and auth while keeping each operational role strictly isolated.
- **Thermal/PDF Receipt Printing &amp; Analytics:** Added `pdf` + `printing` order receipts and `fl_chart` revenue/delivery reporting for merchants and drivers.
- **Continuous Mobile Operations:** Protected production reliability with `firebase_crashlytics`, `firebase_messaging`, forced/optional `upgrader` prompts, and `shorebird` OTA patches.

---

## Tech Stack

| Layer | Customer App | Partner (Admin / Restaurant / Driver) App |
| :--- | :--- | :--- |
| **State &amp; Routing** | `flutter_bloc`, `equatable`, `get_it`, `dartz` | `flutter_bloc`, `go_router`, `freezed`, `get_it`, `dartz` |
| **Networking &amp; Live Sync** | `dio`, `web_socket_channel`, `connectivity_plus` | `dio`, `web_socket_channel`, `internet_connection_checker_plus` |
| **Maps &amp; Location** | `google_maps_flutter`, `geolocator`, `geocoding` | `google_maps_flutter`, `geolocator`, `geocoding` |
| **Payments &amp; Docs** | `flutter_paymob_sdk`, Wallet &amp; Loyalty modules | `pdf`, `printing`, `fl_chart` |
| **Auth &amp; Alerts** | `firebase_auth`, `pinput`, Google/Apple Sign-In, `firebase_messaging` | `firebase_messaging`, `flutter_local_notifications` |
| **Release &amp; Reliability** | `firebase_crashlytics`, `shorebird`, `upgrader` | `shorebird`, `upgrader`, `easy_localization` |

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (Flutter · Dart · iOS &amp; Android)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · moatasemnagy3@gmail.com
