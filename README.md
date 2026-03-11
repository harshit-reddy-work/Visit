<div align="center">

# 🏙️ Vi-SiT — Vision for Your Next Site

### Real-Time Urban Livability Intelligence for Hyderabad

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?logo=supabase)](https://supabase.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase)](https://firebase.google.com/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org/)

**Vi-SiT** provides real-time livability scores for neighborhoods and properties across Hyderabad, empowering homebuyers, renters, and real estate professionals with data-driven location insights.

</div>

---

## 🏆 Achievement

<div align="center">

<img src="assets/certificate.png" alt="Certificate of Achievement — Third Prize in Innovation Internship, VJ Startups VNRVJIET" width="600" />

**🥉 Third Prize — Innovation Internship**  
*VJ Startups, VNRVJIET*  
Team **The SiteSeers** — Harshit Reddy

</div>

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Visit Score Algorithm](#-visit-score-algorithm)
- [Screenshots](#-screenshots)
- [API Routes](#-api-routes)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🗺️ **Interactive Map Dashboard** | Google Maps integration with area overlays, property markers, and live data layers |
| 📊 **Visit Score Algorithm** | Proprietary 0–100 livability score combining AQI, noise, water quality, infrastructure & social factors |
| 🌫️ **Real-Time AQI Monitoring** | Live data from 12 Hyderabad air quality monitoring stations (PM2.5, SO₂, NOₓ, and more) |
| 💧 **185 Lakes Tracked** | Water quality data — DO, pH, conductivity, and BOD for all GHMC lakes |
| 🏘️ **Property Listings** | Browse, filter, and evaluate properties with integrated Visit Scores |
| 👥 **Community Insights** | Neighborhood community data and social infrastructure metrics |
| 📱 **Mobile-First Design** | Responsive mobile experience with adaptive routing and bottom-sheet navigation |
| 🌗 **Dark / Light Themes** | Full dark & light mode with custom design system and glassmorphism effects |
| 🔐 **Role-Based Access** | User, Developer, and Admin roles with protected routes via Firebase Auth |
| 📈 **Analytics Charts** | Interactive data visualizations powered by Recharts |
| ⚡ **Framer Motion Animations** | Smooth micro-animations, page transitions, and dynamic UI effects |

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** [Next.js 16](https://nextjs.org/) (App Router)
- **Language:** [TypeScript 5](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS 4](https://tailwindcss.com/) with custom CSS design system
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **Charts:** [Recharts](https://recharts.org/)
- **Icons:** [Lucide React](https://lucide.dev/)
- **Maps:** [Google Maps API](https://developers.google.com/maps) via `@react-google-maps/api`
- **Notifications:** [Sonner](https://sonner.emilkowal.dev/) toast system

### Backend & Data
- **Database:** [Supabase](https://supabase.com/) (PostgreSQL) — areas, properties, scores, and community data
- **Authentication:** [Firebase Auth](https://firebase.google.com/products/auth) with cookie-based session management
- **Admin SDK:** [Firebase Admin](https://firebase.google.com/docs/admin/setup) for server-side verification
- **Data Processing:** Custom dataset ingestion pipeline with XLSX parsing
- **API:** Next.js API Routes for auth, score calculation, and dataset processing

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     CLIENT (Browser)                     │
│  ┌─────────────┐  ┌──────────┐  ┌────────────────────┐  │
│  │  Landing Page│  │Dashboard │  │   Mobile Views     │  │
│  │  (page.tsx)  │  │(Map+Panel│  │(Feed, Map, Search) │  │
│  └──────┬──────┘  └────┬─────┘  └─────────┬──────────┘  │
│         │              │                   │             │
│         └──────────────┼───────────────────┘             │
│                        │                                 │
│              ┌─────────▼──────────┐                      │
│              │   Middleware.ts     │                      │
│              │ (Auth + Mobile Det.)│                      │
│              └─────────┬──────────┘                      │
└────────────────────────┼─────────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
   ┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼──────┐
   │ Firebase    │ │  Supabase │ │ Google Maps│
   │ Auth        │ │ (Postgres)│ │    API     │
   │ + Admin SDK │ │           │ │            │
   └─────────────┘ └───────────┘ └────────────┘
```

---

## 📁 Project Structure

```
visit-app-main/
├── app/
│   ├── (app)/dashboard/       # Main map dashboard (desktop)
│   ├── api/
│   │   ├── auth/              # Authentication endpoints
│   │   ├── calculate-score/   # Visit Score computation API
│   │   └── process-dataset/   # Dataset ingestion pipeline
│   ├── developer/             # Developer admin panel
│   │   ├── areas/             # Area management
│   │   ├── community/         # Community data management
│   │   ├── datasets/          # Dataset upload & processing
│   │   ├── gov-projects/      # Government projects tracker
│   │   ├── infrastructure/    # Infrastructure metrics
│   │   ├── metrics/           # Data metrics dashboard
│   │   ├── properties/        # Property management
│   │   └── visit-score/       # Score configuration
│   ├── login/                 # Login page
│   ├── mobile/                # Mobile-optimized views
│   │   ├── community/         # Mobile community view
│   │   ├── explore/           # Mobile explore/feed
│   │   ├── map/               # Mobile map view
│   │   ├── profile/           # Mobile user profile
│   │   └── saved/             # Saved properties
│   ├── signup/                # Signup page
│   ├── globals.css            # Design system (dark/light tokens)
│   ├── layout.tsx             # Root layout with providers
│   └── page.tsx               # Landing page
├── components/
│   ├── dashboard/
│   │   ├── CommunityPanel.tsx       # Community information panel
│   │   └── PropertyListingsPanel.tsx # Property listing panel
│   ├── mobile/
│   │   ├── MobileBottomSheet.tsx     # Swipeable bottom sheet
│   │   ├── MobileMap.tsx            # Mobile map component
│   │   ├── MobileNavigation.tsx     # Bottom navigation bar
│   │   ├── MobilePropertyFeed.tsx   # Property feed cards
│   │   ├── MobileSearchBar.tsx      # Search with filters
│   │   └── MobileVisitScoreCard.tsx # Score card component
│   ├── score/
│   │   ├── AreaPanel.tsx            # Area detail panel
│   │   └── VisitScoreCard.tsx       # Visit Score display
│   ├── AuthProvider.tsx             # Firebase auth context
│   ├── ErrorSuppressor.tsx          # Error boundary
│   └── ThemeToggle.tsx              # Dark/Light mode toggle
├── lib/
│   ├── firebase.ts            # Firebase client config
│   ├── firebaseAdmin.ts       # Firebase Admin SDK
│   ├── supabase.ts            # Supabase client
│   └── utils.ts               # Utility functions (cn, etc.)
├── services/
│   ├── areaService.ts         # Area CRUD operations
│   ├── areas.ts               # Area data queries
│   ├── communityService.ts    # Community data service
│   ├── properties.ts          # Property service
│   ├── scores.ts              # Score data service
│   ├── userProfileService.ts  # User profile management
│   └── visitScoreService.ts   # Visit Score calculation
├── supabase/
│   ├── functions/             # Supabase Edge Functions
│   └── migrations/            # Database migrations
├── scripts/                   # Database utility scripts
├── types/
│   └── database.ts            # TypeScript type definitions
├── assets/                    # Static assets & certificate
├── middleware.ts              # Auth guard + mobile routing
├── next.config.ts             # Next.js configuration
├── package.json               # Dependencies & scripts
└── tsconfig.json              # TypeScript configuration
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18.x
- **npm** ≥ 9.x
- A [Firebase](https://firebase.google.com/) project (for authentication)
- A [Supabase](https://supabase.com/) project (for database)
- A [Google Maps API Key](https://console.cloud.google.com/)

### Installation

```bash
# Clone the repository
git clone https://github.com/harshit-reddy-work/Visit.git
cd Visit

# Install dependencies
npm install

# Set up environment variables (see below)
cp .env.example .env.local

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

---

## 🔐 Environment Variables

Create a `.env.local` file in the project root with the following:

```env
# Firebase Client
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id

# Firebase Admin
FIREBASE_ADMIN_PROJECT_ID=your_project_id
FIREBASE_ADMIN_CLIENT_EMAIL=your_service_account_email
FIREBASE_ADMIN_PRIVATE_KEY=your_private_key

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your_project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key

# Google Maps
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_key
```

---

## 📐 Visit Score Algorithm

The **Visit Score** is a composite 0–100 index that evaluates the livability of a location based on multiple real-time data sources:

| Factor | Weight | Data Source |
|---|---|---|
| 🌫️ Air Quality (AQI) | High | 12 TSPCB monitoring stations |
| 🔊 Noise Levels | Medium | Decibel monitoring data |
| 💧 Water Quality | Medium | 185 GHMC lake monitoring points |
| 🏗️ Infrastructure | High | Road quality, public transport, utilities |
| 🏥 Social Infrastructure | Medium | Schools, hospitals, parks, markets |
| 🏛️ Government Projects | Low | Planned & ongoing development projects |

### Score Ranges

| Range | Rating | Color |
|---|---|---|
| 80–100 | 🟢 Excellent | Green |
| 60–79 | 🟡 Good | Yellow-Green |
| 40–59 | 🟠 Moderate | Yellow |
| 0–39 | 🔴 Low | Red |

---

## 🖼️ Screenshots

> *Run the app locally with `npm run dev` to explore the full interactive experience:*

- **Landing Page** — Animated gradient background with hero section and feature cards
- **Map Dashboard** — Google Maps with area overlays, property markers, and Visit Scores
- **Mobile Feed** — Swipeable property cards with bottom-sheet navigation
- **Developer Panel** — Admin tools for managing areas, properties, datasets, and scores
- **Dark/Light Themes** — Full design system with glassmorphism effects

---

## 🔌 API Routes

| Route | Method | Description |
|---|---|---|
| `/api/auth` | POST | Firebase authentication & session management |
| `/api/calculate-score` | POST | Compute Visit Score for a given location |
| `/api/process-dataset` | POST | Ingest and process environmental datasets |

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is developed as part of the **Innovation Internship** at VJ Startups, VNRVJIET.

---

<div align="center">

**Built with ❤️ by Team The SiteSeers**

*Harshit Reddy • VNRVJIET*

</div>
