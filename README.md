# Odoo Mobile Sales App 📱⚡

An enterprise-grade, offline-first Android application designed for field sales representatives and account managers to seamlessly interact with **Odoo ERP**. Built with modern Android development best practices, **Jetpack Compose**, **Clean Architecture**, **Room Single Source of Truth (SSOT)**, **Hilt**, and **Google Tink Encryption**.

---

## 🚀 Key Features

* **🔐 Enterprise Authentication & Role-Based Access Control**
  * **Dual Authentication Strategy:** Primary REST API authentication with automatic XML-RPC fallback.
  * **Role Gating:** Dynamically verifies `base.group_user` internal user status to control access to sensitive features (e.g., Sales Orders).
  * **Encrypted Sessions:** Session tokens and credentials stored securely using Jetpack DataStore encrypted with Google Tink (AEAD).

* **👥 Customer Management (`res.partner`)**
  * **Offline-First Storage:** Local Room database serves as the Single Source of Truth.
  * **Instant Search & Filter:** Instant local filtering by name, phone, or city.
  * **Offline Editing:** Update customer phone numbers offline; mutations are flagged (`isDirty = true`) and automatically synced when back online.
  * **Sync Status Indicators:** Visual badges (Synced / Pending Sync) on customer cards and detail screens.

* **📊 Sales Order Management (`sale.order`)**
  * **Order Overview:** View list of draft and confirmed sales orders.
  * **Order Details Sheet:** Inspect order lines, quantities, unit prices, tax info, and total amounts.
  * **Order Confirmation:** Confirm quotations (`action_confirm`) directly from the field.

* **🔄 Offline Synchronization & Resiliency**
  * **Background Workers:** Scheduled WorkManager jobs to push pending local mutations to Odoo ERP.
  * **Error Handling:** Dynamic error banner system and manual pull-to-refresh/sync support.

---

## 🛠️ Tech Stack & Architecture

### Tech Stack
| Component | Technology / Library | Description |
| :--- | :--- | :--- |
| **Language** | Kotlin 2.2 | 100% Modern Kotlin with Coroutines & Flow |
| **UI Framework** | Jetpack Compose (Material 3) | Declarative UI with Material Design 3 components |
| **Architecture** | Clean Architecture + MVVM + UDF | Layered separation (Presentation, Domain, Data) |
| **Dependency Injection** | Hilt (Dagger Hilt) | Compile-time dependency injection |
| **Local Database** | Room DB + KSP | Local storage & Single Source of Truth (SSOT) |
| **Networking** | Retrofit 3 & XML-RPC | Dual-client network pipeline with OkHttp interceptors |
| **Secure Data Storage** | DataStore + Google Tink | Hardware-backed AEAD encryption for session data |
| **Background Jobs** | WorkManager | Reliable background sync for dirty entities |
| **Navigation** | Jetpack Navigation Compose | Type-safe Compose navigation |

### Architecture Diagram

```
                              ┌───────────────────────────────────┐
                              │     Jetpack Compose Screens       │
                              └─────────────────┬─────────────────┘
                                                │ (Events & UI States)
                              ┌─────────────────▼─────────────────┐
                              │            ViewModels             │
                              └─────────────────┬─────────────────┘
                                                │
                              ┌─────────────────▼─────────────────┐
                              │       Domain Layer / Models       │
                              └─────────────────┬─────────────────┘
                                                │
                              ┌─────────────────▼─────────────────┐
                              │   Repositories (SSOT Orchestrator) │
                              └───────┬───────────────────┬───────┘
                                      │                   │
                  ┌───────────────────▼──┐             ┌──▼──────────────────┐
                  │    Room Database     │             │    Network Layer    │
                  │   (Offline-First)    │             │  Retrofit / XMLRPC  │
                  └──────────────────────┘             └─────────────────────┘
```

---

## 📦 Project Structure

```text
com.abdallamusa.salesapp/
├── core/
│   ├── database/          # Room database definition & migrations
│   ├── datastore/         # Encrypted DataStore (Google Tink AEAD)
│   ├── di/                # Hilt DI modules (Database, Network, Repository)
│   ├── network/           # Retrofit services, Odoo XML-RPC client & interceptors
│   ├── theme/             # Material 3 colors, typography, shapes, dimensions
│   ├── ui/                # Reusable UI components & Error Banner system
│   └── utils/             # Credential validators & error constants
├── features/
│   ├── auth/              # Login screen, ViewModel, Auth repository & data sources
│   ├── customers/         # Customer list/details screens, DAO, Entity, Repositories
│   └── sales/             # Sales orders list/details bottom sheet, DAO, Entity
└── navigation/            # AppNavHost, bottom navigation bar, and screen routes
```

---

## ⚡ Odoo ERP Integration Matrix

| Feature | Odoo Model | Primary Method / Endpoint | Fallback (XML-RPC) |
| :--- | :--- | :--- | :--- |
| **Authentication** | `res.users` / `common` | `/web/session/authenticate` | `common.authenticate(...)` |
| **Customers** | `res.partner` | `/web/dataset/call_kw/res.partner/search_read` | `execute_kw('res.partner', 'search_read')` |
| **Update Customer** | `res.partner` | `/web/dataset/call_kw/res.partner/write` | `execute_kw('res.partner', 'write')` |
| **Sales Orders** | `sale.order` | `/web/dataset/call_kw/sale.order/search_read` | `execute_kw('sale.order', 'search_read')` |
| **Confirm Order** | `sale.order` | `/web/dataset/call_kw/sale.order/action_confirm` | `execute_kw('sale.order', 'action_confirm')` |

---

## ⚙️ Getting Started

### Prerequisites
* **Android Studio:** Ladybug (2024.2.1) or newer
* **JDK:** Version 11 or higher
* **Android SDK:** Min SDK 29 (Android 10), Target SDK 37
* **Odoo ERP Server:** An accessible Odoo v14+ instance (with `base` and `sale` modules installed)

### Configuration
1. Clone the repository:
   ```bash
   git clone https://github.com/abdallamusa/SalesApp.git
   cd SalesApp
   ```

2. Configure Odoo credentials in `local.properties` (or use default configuration):
   ```properties
   ODOO_BASE_URL=https://your-odoo-instance.com
   ODOO_DB=your_database_name
   ```

3. Open the project in **Android Studio** and perform a Gradle Sync.

4. Run the app on an Android Emulator or connected device.

---

## 🔒 Security & Data Encryption

* **DataStore Encryption:** Confidential data such as `session_id`, `password`, and `uid` are encrypted at rest using **Google Tink (AEAD - Authenticated Encryption with Associated Data)**.
* **ProGuard / R8 Rules:** Code shrinking and resource obfuscation are configured for production release builds.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/abdallamusa/SalesApp/issues).

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
