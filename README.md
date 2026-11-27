<div align="center">
  <img src="./assets/logo.jpg" alt="B'Smart Admin Logo" width="110" />
  <h1>B'Smart Admin — Store Operations Mobile App (<code>bsmart-admin-app</code>)</h1>
  <p>
    <strong>Cross-platform Expo / React Native mobile application for managing school uniform inventory, live customer orders, dynamic school/class/category masters, analytics, and real-time website delivery closures.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Expo-SDK_57-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 57" />
    <img src="https://img.shields.io/badge/React_Native-0.86-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native 0.86" />
    <img src="https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/Supabase-REST_Sync-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
    <img src="https://img.shields.io/badge/EAS-OTA_Updates-4630EB?style=for-the-badge&logo=expo&logoColor=white" alt="EAS Updates" />
  </p>
</div>

---

## Table of Contents

- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [System Design & Architecture](#system-design--architecture)
- [Real-Time Store Closure & Toggle Sync](#real-time-store-closure--toggle-sync)
- [Project Structure](#project-structure)
- [Screens Overview](#screens-overview)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Scripts & OTA Updates](#scripts--ota-updates)
- [Security & Privacy Notes](#security--privacy-notes)

---

## About the Project

`bsmart-admin-app` is the mobile administrative control plane for **B'Smart Dresses**, built with **Expo** and **React Native** for Android, iOS, and Web. It enables store owners and staff to run daily operations from a mobile device while keeping the Next.js customer storefront (`b-smart-website`) and Express backend (`admin-app-backend`) synchronized in real time:

1. **Mobile Admin App (`bsmart-admin-app`)** — Manages products, size-level pricing/stock, orders, masters, analytics, and store delivery closures.
2. **Express API & SSE Backend (`admin-app-backend`)** — Processes image uploads (Cloudinary AI background removal), generates PDF order invoices, manages cascading master updates, and broadcasts SSE events.
3. **Customer Web Storefront (`b-smart-website`)** — Consumes live inventory, orders, notifications, and store closure state directly from Supabase and Express SSE.

---

## Key Features

- **Operational Overview & Quick Store Toggle (`OverviewScreen`)**
  - Live product count, low-stock alerts, pending order badge, and one-tap **Delivery Orders ON/OFF** toggle.
  - Race-condition-safe toggle handling (`isTogglingRef` + monotonic `updatedAt` timestamp checks) so background 4-second polling never reverts active toggle actions.
- **Delivery Closure & Reopening Scheduler (`StoreClosureScreen`)**
  - Toggle full-site lock vs. *Allow Online Orders with Delay Notice* mode.
  - Adjust closure duration via steppers (`-1`, `+1`, `+2`), direct numeric input, or presets (`1 Day` to `2 Weeks`) with automatic past-`startDate` reset and expiration detection.
  - Customize banner headlines, popup notices, sticky bar visibility, and live preview of customer storefront behavior.
- **Live Order Management (`OrdersScreen`)**
  - Filter orders (`All`, `Pending`, `Accepted`, `Completed`, `Declined`, `Cancelled`), search by customer/school/order ID, accept with scheduled delivery windows, decline with reasons, download PDF invoices, and receive live SSE incoming-order alerts.
- **Inventory & Multi-Size Catalog (`InventoryScreen`, `AddProductScreen`, `EditProductScreen`)**
  - Upload product photos via `expo-image-picker` with optional Cloudinary AI background removal.
  - Manage size-wise pricing and per-size inventory quantities (`sizeParser`).
- **Dynamic Master Registry (`ManageMastersScreen`)**
  - Create, rename, and delete **Schools**, **Classes**, and **Categories** with cascading product updates synced to Supabase.
- **Analytics & OTA Updates (`AnalyticsScreen`, `updateService`)**
  - Operational revenue/order insights and in-app **Expo Updates (EAS)** manual/automatic update checks.

---

## Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Expo-SDK_57-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/React_Native-0.86-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React Native" />
  <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/React_Navigation-v7-6B52AE?style=flat-square&logo=react&logoColor=white" alt="React Navigation" />
  <img src="https://img.shields.io/badge/Supabase-REST_API-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Express_Backend-Integration-000000?style=flat-square&logo=express&logoColor=white" alt="Express Backend" />
  <img src="https://img.shields.io/badge/EAS_Updates-OTA-4630EB?style=flat-square&logo=expo&logoColor=white" alt="EAS Updates" />
  <img src="https://img.shields.io/badge/JavaScript-ES2024-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

| Layer | Icon & Technology | Purpose |
| --- | --- | --- |
| **Mobile Runtime** | ![Expo](https://img.shields.io/badge/-Expo_SDK_57-000020?style=flat-square&logo=expo&logoColor=white) ![React Native](https://img.shields.io/badge/-React_Native_0.86-61DAFB?style=flat-square&logo=react&logoColor=black) | Cross-platform Android, iOS, and Web UI with native device capabilities |
| **Navigation & UI** | ![React Navigation](https://img.shields.io/badge/-React_Navigation_v7-6B52AE?style=flat-square&logo=react&logoColor=white) | Focus-aware screen refreshes (`useFocusEffect`), `CustomTabBar`, `@expo/vector-icons` |
| **Data & Sync** | ![Supabase](https://img.shields.io/badge/-Supabase_REST-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Express](https://img.shields.io/badge/-Express_API-000000?style=flat-square&logo=express&logoColor=white) | Primary direct Supabase REST reads/upserts with multi-candidate backend & SSE sync |
| **Media & OTA** | ![Expo](https://img.shields.io/badge/-expo--image--picker-000020?style=flat-square&logo=expo&logoColor=white) ![EAS](https://img.shields.io/badge/-expo--updates-4630EB?style=flat-square&logo=expo&logoColor=white) | Camera/gallery product uploads and over-the-air EAS updates |

---

## System Design & Architecture

```mermaid
flowchart TB
    subgraph MobileApp["bsmart-admin-app (Expo / React Native)"]
        Nav["AppNavigator + CustomTabBar"]
        Screens["Screens<br/>(Overview, Orders, StoreClosure, Inventory, Masters, Analytics)"]
        ApiLayer["src/services/api.js<br/>(Direct Supabase REST + Multi-Candidate Backend Router)"]
        OTA["src/services/updateService.js<br/>(expo-updates OTA)"]
    end

    subgraph Cloud["Cloud & Backend Infrastructure"]
        SB[("Supabase PostgreSQL<br/>(products, orders, notifications)")]
        Backend["admin-app-backend<br/>(Express API, Cloudinary Upload, PDFKit, SSE)"]
        Website["b-smart-website<br/>(Next.js Storefront)"]
        EAS["Expo EAS Update CDN"]
    end

    Nav --> Screens --> ApiLayer
    Screens --> OTA <--> EAS
    ApiLayer <-->|"Primary REST + ?on_conflict=id"| SB
    ApiLayer -->|"Parallel Mirror & Upload/PDF"| Backend
    ApiLayer -.->|"Non-blocking Cache Sync"| Website
    Backend <--> SB
    SB -->|"Realtime CDC"| Website
    Backend -->|"SSE Stream"| Website
```

### Multi-Candidate Network Resilience

`src/services/api.js` resolves endpoints dynamically across emulators, physical devices on local Wi-Fi, web previews, and production builds:
- For **Store Status (`sys_shop_status`)**, Supabase REST (`cache: 'no-store'`, `?on_conflict=id`) is queried first as the authoritative shared source of truth, eliminating multi-second local backend timeout delays.
- For **Uploads, Order PDFs, and Backend Mutations**, candidate URLs (environment override → detected LAN IP → localhost → production Render URL) are probed with abort timeouts and Supabase fallbacks.

---

## Real-Time Store Closure & Toggle Sync

```mermaid
sequenceDiagram
    participant Admin as Admin Toggle (Overview / Orders / StoreClosure)
    participant API as api.js (updateShopStatus)
    participant DB as Supabase (notifications: sys_shop_status)
    participant Mirrors as Express Backend & Website API

    Admin->>Admin: Lock isTogglingRef & record lastLocalToggleAtRef
    Admin->>API: updateShopStatus(payload + fresh startDate/reopenDate)
    API->>DB: POST /rest/v1/notifications?on_conflict=id (updatedAt = T1)
    par Non-blocking Fan-Out
        API-->>Mirrors: POST /api/shop-status (updatedAt = T1)
        Mirrors->>Mirrors: Ignore if DB updatedAt > T1; else broadcast SSE
    end
    API-->>Admin: Return synced shopStatus (T1)
    Admin->>Admin: Release lock; polling ignores responses older than T1
```

---

## Project Structure

```text
bsmart-admin-app/
├── App.js                              # Root entry with SafeAreaProvider & OTA check
├── app.json                            # Expo configuration, icons, splash & EAS updates policy
├── eas.json                            # EAS Build & Update channel profiles
├── package.json                        # Dependencies & EAS update scripts
├── assets/                             # App icon, adaptive icon, splash & logo.jpg
└── src/
    ├── navigation/AppNavigator.jsx     # Screen router & bottom tab integration
    ├── screens/
    │   ├── OverviewScreen.jsx          # Metrics dashboard & quick Delivery ON/OFF toggle
    │   ├── StoreClosureScreen.jsx      # Closure scheduler, date presets, banner & popup editor
    │   ├── OrdersScreen.jsx            # Live order queue, SSE alerts, PDF & closure bar
    │   ├── InventoryScreen.jsx         # Catalog management & stock overview
    │   ├── AddProductScreen.jsx        # Create product with size pricing & image upload
    │   ├── EditProductScreen.jsx       # Edit product details, sizes & stock
    │   ├── ManageMastersScreen.jsx     # Schools, Classes & Categories CRUD
    │   └── AnalyticsScreen.jsx         # Operational analytics view
    ├── components/
    │   ├── AdminHeader.jsx             # Top bar with live notification badge
    │   ├── CustomTabBar.jsx            # Bottom navigation bar
    │   ├── StatusBadge.jsx             # Order & stock status pills
    │   └── Skeleton.jsx                # Loading skeleton placeholders
    ├── services/
    │   ├── api.js                      # Backend & Supabase REST client + date helpers
    │   └── updateService.js            # Expo Updates OTA check helper
    ├── theme/colors.js                 # Design tokens (colors, radii, spacing, typography)
    └── utils/sizeParser.js             # Size & stock parsing helpers
```

---

## Screens Overview

| Screen | Role |
| --- | --- |
| **Overview** | Operational summary cards, low-stock/pending badges, and instant Delivery Orders ON/OFF switch |
| **Orders** | Real-time order pipeline, accept/decline/delete workflows, PDF invoice viewer, and delivery closure bar |
| **StoreClosure** | Full closure & delay-notice configurator, day steppers/presets, auto-reopen date calculator, live preview |
| **Inventory** | Searchable product list with quick edit/delete and stock status indicators |
| **Add / Edit Product** | Multi-size pricing & inventory matrix, school/class/category assignment, Cloudinary image upload |
| **ManageMasters** | Dynamic CRUD for Schools, Classes, and Categories |
| **Analytics** | Order volume and store performance summary |

---

## Environment Variables

Create a `.env` file in `bsmart-admin-app/frontend/bsmart-admin-app/` using placeholder values (never commit real secrets or private LAN IPs):

```env
# Optional Backend API Overrides
EXPO_PUBLIC_API_URL=https://<your-backend-domain>
EXPO_PUBLIC_BACKEND_URL=https://<your-backend-domain>
EXPO_PUBLIC_LOCAL_IP=<your-local-dev-ip>
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 20.x`
- **Expo CLI** / **Expo Go** (or Android Studio / Xcode for native builds)

### Installation & Local Development

```bash
# 1. Navigate to the Expo frontend directory
cd bsmart-admin-app/frontend/bsmart-admin-app

# 2. Install dependencies
npm install

# 3. Start the Metro bundler
npx expo start
```

---

## Scripts & OTA Updates

| Command | Description |
| --- | --- |
| `npm start` | Starts Expo Metro bundler |
| `npm run android` | Builds and runs on Android emulator/device |
| `npm run ios` | Builds and runs on iOS simulator/device |
| `npm run web` | Starts Expo Web target |
| `npm run update` | Publishes automatic EAS OTA update |
| `npm run update:production` | Publishes Android OTA update to `production` channel |
| `npm run update:preview` | Publishes Android OTA update to `preview` channel |

---

## Security & Privacy Notes

- Never commit `.env` files, Supabase service-role keys, signing keystores, or personal access tokens.
- Keep `EXPO_PUBLIC_*` variables strictly limited to public client configuration.
