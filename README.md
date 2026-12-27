<div align="center">
  <img src="./assets/banner.svg" alt="Aljar L-Aljar — Saudi Multi-App Food Delivery Ecosystem" width="100%" />
  <br /><br />
  <img src="./assets/logo.png" alt="Aljar L-Aljar Official App Logo" width="140" />
</div>

<br />

<div align="center">

[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/aljar-l-aljar/id6761579224)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.saudidelivery.aljarleljar)
[![Flutter](https://img.shields.io/badge/Flutter-Customer%20%2B%20Partner%20Apps-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Customer App](https://img.shields.io/badge/Customer%20App-v1.9.22%2B140-E65100?style=for-the-badge)](#multi-app-ecosystem)
[![Partner App](https://img.shields.io/badge/Partner%20App-v1.1.2%2B13-0F766E?style=for-the-badge)](#multi-app-ecosystem)

</div>

> **Why This Is a `-showcase` Repository (Source Code Private):** To protect client IP, NDA commitments, proprietary backend endpoints, database schemas, and live commercial payment keys, the production **Aljar L-Aljar** Customer, Partner, and Backend repositories remain **Private**. This public showcase documents the multi-app Flutter ecosystem, real-time WebSocket tracking pipeline, and 9 verified store screens backed by live **Apple App Store** and **Google Play** releases.  
> **Explore More:** [GitHub Portfolio](https://github.com/Moatasem-Official) · [West Story Showcase](https://github.com/Moatasem-Official/west-story-showcase) · [EduEye Showcase](https://github.com/Moatasem-Official/edueye-smart-school-showcase) · [Open-Source Clean BLoC Blueprint (Full Code)](https://github.com/Moatasem-Official/flutter-clean-bloc-blueprint)

---

## Live Store Releases

- **Apple App Store (Customer App):** [Aljar L-Aljar on App Store](https://apps.apple.com/app/aljar-l-aljar/id6761579224)
- **Google Play Store (Customer App):** [Aljar L-Aljar on Google Play](https://play.google.com/store/apps/details?id=com.saudidelivery.aljarleljar)
- **Production Backend &amp; Real-Time Architecture:** **Private REST API &amp; Real-Time WebSockets** (`Dio` REST client + `web_socket_channel` live order/dispatch sync + dedicated Customer Service Portal)
- **Production Delivery:** Granted Google Play production access (May 2026) with ongoing multi-platform releases (`v1.9.22+140` Customer App · `v1.1.2+13` Admin/Restaurant/Driver Partner App).

---

## App Screenshots

<details>
<summary>View All 9 Store Screens</summary>

<table>
  <tr>
    <td align="center"><strong>01 · Splash</strong><br /><img src="./screenshots/app-store/01-screen.png" alt="Screen 01 — Splash" width="220" /></td>
    <td align="center"><strong>02 · Home</strong><br /><img src="./screenshots/app-store/02-screen.png" alt="Screen 02 — Home" width="220" /></td>
    <td align="center"><strong>03 · Menu</strong><br /><img src="./screenshots/app-store/03-screen.png" alt="Screen 03 — Menu" width="220" /></td>
  </tr>
  <tr>
    <td align="center"><strong>04 · Item Add-Ons</strong><br /><img src="./screenshots/app-store/04-screen.png" alt="Screen 04 — Item Add-Ons" width="220" /></td>
    <td align="center"><strong>05 · Map Picker</strong><br /><img src="./screenshots/app-store/07-screen.png" alt="Screen 05 — Map Picker" width="220" /></td>
    <td align="center"><strong>06 · Cart &amp; Checkout</strong><br /><img src="./screenshots/app-store/05-screen.png" alt="Screen 06 — Cart &amp; Checkout" width="220" /></td>
  </tr>
  <tr>
    <td align="center"><strong>07 · Active Orders</strong><br /><img src="./screenshots/app-store/06-screen.png" alt="Screen 07 — Active Orders" width="220" /></td>
    <td align="center"><strong>08 · Order Timeline</strong><br /><img src="./screenshots/app-store/08-screen.png" alt="Screen 08 — Order Timeline" width="220" /></td>
    <td align="center"><strong>09 · Live Alerts</strong><br /><img src="./screenshots/app-store/09-screen.png" alt="Screen 09 — Live Alerts" width="220" /></td>
  </tr>
</table>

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

    subgraph Realtime["Private REST API & Real-Time WebSockets"]
        API["Private REST API (Dio)\nOrder, Menu & Dispatch Endpoints"]
        WS["Real-Time WebSockets\n(web_socket_channel)"]
        CS["Customer Service Portal\nSupport & Dispute Workflows"]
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

- **Real-Time WebSocket Order Tracking &amp; Live Maps:** Combined **Private REST API &amp; Real-Time WebSockets** (`web_socket_channel` event streams and `dio` REST calls) with `google_maps_flutter` and `geolocator`/`geocoding` so customers track driver progress and pin delivery locations accurately across Saudi neighborhoods.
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
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · [moatasemnagy3@gmail.com](mailto:moatasemnagy3@gmail.com)
