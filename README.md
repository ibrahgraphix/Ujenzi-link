 <div align="center">

# Ujenzi Link

**A zero-commission construction marketplace connecting buyers directly with suppliers, contractors, and skilled tradespeople across Tanzania.**

[Live Website](https://ujenzi-link.com/) · [GitHub Repository](https://github.com/ibrahgraphix/Ujenzi-link)

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)](https://react.dev/) [![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/) [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) [![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/) [![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)](https://expressjs.com/) [![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/) [![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com/)

</div>

---

## 1. Overview

Finding reliable construction materials, suppliers, contractors, and skilled workers can be challenging. Information is often scattered, and intermediaries can increase costs.

**Ujenzi Link** addresses this problem through a centralized construction marketplace and business directory that connects buyers directly with construction industry providers.

The platform enables users to discover products and services, explore provider profiles, and submit inquiries directly to suppliers and service providers.

Unlike traditional commission-based marketplaces, Ujenzi Link follows a **zero-commission model**, allowing buyers and providers to negotiate and transact directly.

### Platform Information

| Attribute | Details |
|---|---|
| Project | Ujenzi Link |
| Category | Construction Marketplace |
| Architecture | Full-stack client-server architecture |
| Frontend | React SPA |
| Backend | REST API |
| Database | PostgreSQL (Supabase) |
| Authentication | Supabase Auth + JWT verification |
| Hosting | Vercel |
| Live URL | https://ujenzi-link.com/ |

## 2. Core Features

### Buyer Platform
- Search construction materials and services.
- Filter providers by region, district, ward, and street.
- Explore supplier and contractor profiles.
- Submit inquiries directly to providers.
- Track inquiry status through a personal dashboard.

### Provider Management
- Create and manage business listings.
- Upload and manage product and service images.
- Maintain public provider profiles.
- Receive and manage customer inquiries.
- Update inquiry statuses.

### Administration
- Centralized user and provider management.
- Listing moderation and status management.
- Category and homepage advertisement management.
- Traffic analytics and visitor monitoring.
- Dashboard reporting with charts and performance metrics.

### Platform Capabilities
- Role-based access control (RBAC).
- JWT-based API authentication.
- Dynamic SEO metadata and sitemap generation.
- Structured data using JSON-LD.
- Image compression and optimized media delivery.
- Lazy-loaded frontend routes.
- Geographic search and filtering.

## 3. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Routing | React Router 7 |
| Styling | Tailwind CSS 4 |
| Data Visualization | Recharts |
| Icons | Lucide React |
| Backend | Node.js, Express.js, TypeScript |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth, JOSE, JWT |
| Password Security | bcryptjs |
| File Uploads | Multer |
| Media Storage | ImageKit |
| Hosting | Vercel |

## 4. System Architecture

Ujenzi Link follows a client-server architecture with a separately organized frontend and backend.

### High-Level Architecture

```mermaid
flowchart TB
    U[Users / Admins]
    FE[React 19 + Vite Frontend]
    API[Express REST API]
    AUTH[Supabase Authentication]
    DB[(Supabase PostgreSQL)]
    MEDIA[ImageKit Media Storage]
    HOST[Vercel Deployment]

    U --> FE
    FE --> API
    API --> AUTH
    API --> DB
    API --> MEDIA
    FE --> HOST
    API --> HOST
```

### Architectural Responsibilities

| Component | Responsibility |
|---|---|
| Frontend | User interface, navigation, client-side state and API communication |
| REST API | Request processing, business rules and resource management |
| Authentication | Identity verification and access control |
| PostgreSQL | Persistent application data |
| ImageKit | Image storage and optimized media delivery |
| Vercel | Frontend hosting and serverless backend deployment |

### Backend Design

The backend follows a layered architecture:

```text
Incoming HTTP Request
        |
        v
     Routes
        |
        v
   Middleware
        |
        v
   Controllers
        |
        v
     Services
        |
        v
 Supabase / ImageKit
        |
        v
    HTTP Response
```

This separation improves maintainability by keeping routing, authentication, request handling, and business logic independent.

## 5. Authentication & Authorization

The platform implements role-based access control for three account types:

| Role | Access |
|---|---|
| Buyer | Search, browse providers, submit and track inquiries |
| Provider | Manage listings, profiles and incoming inquiries |
| Admin | Manage users, providers, listings, categories, adverts and analytics |

Authentication uses Supabase Auth, with JWT verification on protected backend routes.

Authorization checks ensure that users can access resources and operations permitted by their assigned roles.

## 6. Database Architecture

The application uses Supabase PostgreSQL for persistent data management.

### Core Data Domains

| Domain | Purpose |
|---|---|
| Users | Account and identity information |
| Buyer Profiles | Buyer-specific information |
| Provider Profiles | Business and provider information |
| Locations | Geographic hierarchy |
| Categories | Construction product and service classification |
| Listings | Products and service listings |
| Listing Images | Listing media references |
| Inquiries | Buyer-provider communication requests |
| Adverts | Homepage promotional content |
| Traffic Analytics | Visitor and page-view information |

### Entity Relationship Overview

```mermaid
erDiagram
    USERS ||--o| BUYER_PROFILES : has
    USERS ||--o| PROVIDER_PROFILES : has
    USERS ||--o{ LISTINGS : creates
    USERS ||--o{ INQUIRIES : submits
    PROVIDER_PROFILES ||--o{ LISTINGS : manages
    LISTINGS ||--o{ LISTING_IMAGES : contains
    CATEGORIES ||--o{ LISTINGS : classifies
    LISTINGS ||--o{ INQUIRIES : receives
```

*Logical relationship overview; actual database constraints and cardinalities are defined by the database schema.*

## 7. REST API Architecture

The backend exposes RESTful endpoints organized by business domain.

**Base URL (production):** `https://ujenzi-link.com/api`

**Local development:** `http://localhost:3001/api`

### API Endpoint Overview

| Module | Base Path | Access |
|---|---|---|
| Authentication | `/auth` | Public / Authenticated |
| Categories | `/categories` | Public read / Admin write |
| Listings | `/listings` | Public read / Provider / Admin |
| Search & Locations | `/search` | Public |
| Inquiries | `/inquiries` | Buyer / Provider |
| Advertisements | `/adverts` | Public read / Admin write |
| Analytics | `/analytics` | Admin |
| Traffic Tracking | `/traffic` | Public tracking / Admin reports |
| Uploads | `/uploads` | Authenticated |
| Admin Users | `/admin/users` | Admin |
| Admin Providers | `/admin/providers` | Admin |
| Admin Listings | `/admin/listings` | Admin |
| Admin Dashboard | `/admin/dashboard` | Admin |

### API Design Principles

- Resource-oriented endpoint organization.
- HTTP methods for resource operations.
- Middleware-based authentication.
- Role-based authorization.
- Centralized error handling.
- Separation of controllers and business services.

For detailed route definitions, request parameters, and response structures, see the backend route implementations.

## 8. Project Structure

```text
Ujenzi-link/
│
├── Backend/
│   ├── api/                  # Vercel serverless entry
│   ├── scripts/              # Database and administration scripts
│   └── src/
│       ├── config/           # Environment and service configuration
│       ├── middleware/       # Authentication and error handling
│       ├── routes/           # REST API routes
│       ├── controllers/      # HTTP request handlers
│       ├── services/         # Business logic and data operations
│       └── index.ts          # Backend entry point
│
├── Frontend/
│   ├── public/               # Static assets
│   └── src/
│       ├── components/       # Reusable UI components
│       ├── context/          # Application contexts
│       ├── pages/            # Application pages
│       ├── services/         # API communication
│       └── utils/            # Shared utilities
│
└── README.md
```

## 9. Deployment Architecture

Ujenzi Link is deployed using Vercel for frontend hosting and backend serverless execution.

### Production Components

| Component | Deployment |
|---|---|
| Frontend | Vercel |
| Backend API | Vercel Serverless Functions |
| Database | Supabase |
| Authentication | Supabase Auth |
| Media Storage | ImageKit |
| Public Website | https://ujenzi-link.com/ |

### Deployment Flow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Vercel Deployment
    |
    +----------------------+
    |                      |
    v                      v
Frontend Build        Backend API Build
    |                      |
    v                      v
Static Hosting         Serverless API
    |                      |
    +----------+-----------+
               |
               v
       External Services
       - Supabase
       - ImageKit
```

The frontend and backend have separate Vercel configuration files. Frontend rewrites support SPA routing and SEO-related page handling.

## 10. Local Development Setup

### Prerequisites

- Node.js 18+
- npm
- Supabase project
- ImageKit account
- Git

### Clone Repository

```bash
git clone https://github.com/ibrahgraphix/Ujenzi-link.git
cd Ujenzi-link
```

### Backend Setup

```bash
cd Backend
npm install
cp .env.example .env
```

Configure the following environment variables:

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SECRET_KEY` | Backend database/service access |
| `SUPABASE_JWKS_URL` | JWT verification keys |
| `SUPABASE_PUBLISHABLE_KEY` | Supabase public key |
| `IMAGEKIT_PUBLIC_KEY` | ImageKit public key |
| `IMAGEKIT_PRIVATE_KEY` | ImageKit private key |
| `IMAGEKIT_URL_ENDPOINT` | ImageKit media endpoint |
| `PORT` | Backend port (default 3001) |
| `FRONTEND_URL` | Additional allowed frontend origin |

Start the backend:

```bash
npm run dev
```

Health check:

```text
http://localhost:3001/health
```

### Frontend Setup

Open a second terminal:

```bash
cd Frontend
npm install
cp .env.example .env
```

Configure:

```env
VITE_API_BASE_URL=http://localhost:3001
VITE_IMAGEKIT_URL_ENDPOINT=(https://ik.imagekit.io/ujenzilink123)
```

Start the frontend:

```bash
npm run dev
```

Application:

```text
http://localhost:3000
```

### Production Build

Backend:

```bash
cd Backend
npm run build
npm run start
```

Frontend:

```bash
cd Frontend
npm run build
npm run preview
```

## 11. Engineering Considerations

The project demonstrates several important software engineering concepts:

- **Separation of concerns:** Independent frontend, backend, and service layers.
- **Access control:** Role-based permissions and protected API operations.
- **Data management:** Relational data modeling using PostgreSQL.
- **Media optimization:** Client-side compression and external image delivery.
- **Performance:** Lazy loading and optimized frontend delivery.
- **SEO:** Dynamic metadata, structured data and sitemap generation.
- **Deployment:** Serverless API architecture and independently configured frontend hosting.

## 12. Future Improvements

- Advanced search and recommendation capabilities.
- Provider ratings and customer reviews.
- Improved inquiry and messaging workflows.
- Expanded analytics and reporting.
- Additional marketplace integrations.


## 13. Author

**Ibrahim Suphian Shelukindo**

Full-Stack Developer | Founder & CEO, Tanzania Apps Solutions

- GitHub: [@ibrahgraphix](https://github.com/ibrahgraphix)
- LinkedIn: [Your LinkedIn Profile]([https://www.linkedin.com/](https://www.linkedin.com/in/ibrahim-shelukindo-a8a496225/))

---

*Designed and developed to improve access, transparency, and connectivity within Tanzania's construction industry.*
