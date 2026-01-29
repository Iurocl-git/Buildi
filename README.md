# 🏗️ Buildi - Next-Generation Service Marketplace

**Buildi** is a high-performance mobile platform engineered to seamlessly connect clients with professional service providers (construction, maintenance, repairs). 

Beyond a simple marketplace, Buildi represents a comprehensive architectural effort to solve complex logistical problems: dynamic pricing, real-time geolocation, secure escrow-style transactions, and digital contracting, all wrapped in a fluid, native mobile experience.

---

## 🏛️ Architectural Engineering & Design

This project was built with a strong emphasis on **scalability**, **security**, and **maintainability**. The architecture is designed to support a growing ecosystem of users and complex business logic without accumulating technical debt.

### 1. Frontend Architecture: Feature-Based & Modular
Instead of a flat structure, the application utilizes a **Domain-Driven Design (DDD)** approach within the frontend:
- **Feature Isolation:** The `src/features/` directory isolates business logic. A feature like `job-creation` is self-contained with its own state management, validation schemas, components, and types. This allows multiple developers to work in parallel without conflicts.
- **Strict Separation of Concerns:** 
  - **UI Layer:** Pure presentation components styled with *NativeWind*.
  - **Logic Layer:** Custom hooks and *Zustand* stores handle state transitions.
  - **Data Layer:** A dedicated `src/api` layer abstracts network requests, ensuring the UI never interacts directly with raw endpoints.
- **Type Safety:** The entire codebase is strictly typed with **TypeScript**. Runtime validation is enforced using **Zod** to ensure data integrity before it ever reaches the API.

### 2. Database & Data Modeling (The "Hidden" Complexity)
The backend data model is designed for enterprise-grade reliability (based on the provided SQL schema):

![Database Schema](docs/ERD.png)

- **Polymorphic Pricing Engine:** Unlike simple flat-rate apps, the database supports a complex **Rule Engine**. Providers can define pricing strategies based on:
  - **Hourly Rates** (Time-based)
  - **Volume/Unit Rates** (e.g., price per square meter + debris removal)
  - **Fixed Packages** (Service bundles)
- **Security-First Data Storage:** Sensitive Personal Identifiable Information (PII) like National IDs is stored in a segregated `user_personal_data` table, designed for encryption at rest, distinct from the public `users` table.
- **Escrow-Ready Financials:** The `transactions` and `jobs` tables implement a finite-state machine for payments (`UNPAID` → `PAID_IN_ESCROW` → `RELEASED`), protecting both parties.
- **Digital Contracting:** The schema natively supports the lifecycle of digital contracts (`GENERATED` → `PENDING_SIGNATURE` → `COMPLETED`), linking legal compliance directly to the job workflow.

### 3. Performance Optimization
- **Zero-Runtime Styling:** Utilizes **NativeWind (Tailwind CSS)** which compiles to native StyleSheet objects at build time, eliminating runtime calculation overhead.
- **Fluid Animations:** Complex interactions (bottom sheets, map transitions) are powered by **Reanimated** running on the UI thread, ensuring 60fps performance even on lower-end devices.

---

## 🌟 Core Features

### For Clients (Beneficiaries)
- **Smart Job Posting:** A multi-step wizard that adapts based on the selected service category.
- **Precision Geolocation:** Integration with Google Maps for pin-point location selection and reverse geocoding.
- **Real-Time Monitoring:** Track job status from confirmation to completion.
- **Secure Payments:** Transparent pricing estimates and secure transaction history.

### For Providers (Professionals)
- **Dynamic Service Portfolio:** Ability to granularly configure services, coverage areas, and pricing models.
- **Job Management:** A dashboard to accept/reject offers, view schedules, and manage active contracts.
- **Financial Insights:** clear breakdowns of earnings and platform fees.

---

## 📸 Application Gallery

### 1. Onboarding & Identity
From role selection to granular profile configuration.

| Role Selection | Entity Type | Provider Details | Login |
|:---:|:---:|:---:|:---:|
| <img src="images/RegisterSelectRole.jpg" width="200" /> | <img src="images/RegisterSelectPersonType.jpg" width="200" /> | <img src="images/RegisterFurnizor.jpg" width="200" /> | <img src="images/Login.jpg" width="200" /> |

### 2. Client: Service Request Wizard
A streamlined flow for defining complex job requirements.

| 1. Category | 2. Service Type | 3. Scheduling | 4. Location |
|:---:|:---:|:---:|:---:|
| <img src="images/SelectCategory.jpg" width="200" /> | <img src="images/SelectService.jpg" width="200" /> | <img src="images/SelectDate.jpg" width="200" /> | <img src="images/SelectLocation.jpg" width="200" /> |

### 3. Provider: Configuration & Pricing
Sophisticated tools for providers to define their offerings and pricing rules.

|                    Service Selection                    | Active Services | Coverage Area |                 Coverage Area Select                  |                     Pricing Rules                     |
|:-------------------------------------------------------:|:---:|:---:|:-----------------------------------------------------:|:-----------------------------------------------------:|
| <img src="images/RegisterSelectJobs.jpg" width="200" /> | <img src="images/RegisterSelectedJobs.jpg" width="200" /> | <img src="images/RegisterSelectedLocations.jpg" width="200" /> | <img src="images/RegisterSelectLocation1.png" width="200" />| <img src="images/RegisterSetPrice.png" width="200" /> |

### 4. Dashboard & Job Management
Real-time tracking of offers, active jobs, and notifications.

| Job Offers | Offer Details | Active Jobs | Notifications |
|:---:|:---:|:---:|:---:|
| <img src="images/Offers.jpg" width="200" /> | <img src="images/OfferDetails.jpg" width="200" /> | <img src="images/CurrentJobs.jpg" width="200" /> | <img src="images/Notifications.jpg" width="200" /> |

### 5. Profile & Settings
| User Profile | Company Details |
|:---:|:---:|
| <img src="images/Profile.jpg" width="200" /> | <img src="images/CompanyDetails.jpg" width="200" /> |

---

## 💻 Technology Stack

### Mobile & Frontend
- **Framework:** [React Native](https://reactnative.dev/) (v0.79) via [Expo SDK 53](https://expo.dev/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Routing:** [Expo Router v5](https://docs.expo.dev/router/introduction/) (File-based routing)
- **Styling:** [NativeWind v4](https://www.nativewind.dev/) (Tailwind CSS)
- **State Management:** [Zustand](https://github.com/pmndrs/zustand)
- **Validation:** [Zod](https://zod.dev/)
- **Maps:** `react-native-maps` & Google Maps API
- **Internationalization:** `i18next` (English/Romanian support)

### Backend Concepts (Data Layer)
- **Database:** PostgreSQL (Relation-heavy schema)
- **Security:** RLS (Row Level Security) concepts and View-based access control.

---

## 📂 Project Structure Overview

```
/
├── app/                  # Application Entry & Routing (Expo Router)
│   ├── (auth)/           # Authentication flows (Sign In/Up)
│   ├── (client)/         # Client-specific workflows
│   ├── (provider)/       # Provider-specific workflows
│   └── _layout.tsx       # Root layout configuration
├── src/
│   ├── api/              # API Client & Endpoint definitions
│   ├── features/         # Domain Logic (The Core)
│   │   ├── job-creation/ # Complex wizard logic
│   │   ├── notifications/# Real-time alerts
│   │   └── ...
│   ├── components/       # Reusable UI Library (Atoms/Molecules)
│   ├── hooks/            # Shared Logic (e.g., useUserLocation)
│   ├── navigation/       # Type-safe navigation helpers
│   ├── styles/           # Global theme & design tokens
│   └── utils/            # Helper functions
└── assets/               # Static resources
```

---

## 🚀 Getting Started

To run the project locally and explore the architecture:

1.  **Clone the repository:**
    ```bash
    git clone <repo-url>
    cd Buildi
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Run the Development Server:**
    ```bash
    npx expo start
    ```

4.  **Explore:**
    - Press `a` for Android Emulator.
    - Press `i` for iOS Simulator.
