# MovieList Architecture Documentation

## Overview

MovieList is a full-stack web application built using a modern hybrid architecture combining Laravel (PHP) on the backend with React (TypeScript) on the frontend, connected via Inertia.js to provide a seamless SPA-like experience without building a separate API.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         Browser                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │            React + TypeScript SPA                   │     │
│  │  ┌──────────────────────────────────────────┐      │     │
│  │  │  Pages (Inertia Components)              │      │     │
│  │  │  - Dashboard, Search, List, Settings     │      │     │
│  │  └──────────────────────────────────────────┘      │     │
│  │  ┌──────────────────────────────────────────┐      │     │
│  │  │  Layouts (App, Auth)                      │      │     │
│  │  └──────────────────────────────────────────┘      │     │
│  │  ┌──────────────────────────────────────────┐      │     │
│  │  │  Components (UI, Custom)                  │      │     │
│  │  └──────────────────────────────────────────┘      │     │
│  └────────────────────────────────────────────────────┘     │
│                           ↕                                  │
│                    Inertia.js Bridge                         │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                    Laravel Backend                           │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Routes (web.php)                       │     │
│  └────────────────────────────────────────────────────┘     │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────┐     │
│  │           Middleware Layer                          │     │
│  │  - Authentication, HandleInertiaRequests           │     │
│  └────────────────────────────────────────────────────┘     │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Controllers                            │     │
│  │  - MovieController, UserController, etc.           │     │
│  └────────────────────────────────────────────────────┘     │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────┐     │
│  │           Models (Eloquent ORM)                     │     │
│  │  - User, Movie                                      │     │
│  └────────────────────────────────────────────────────┘     │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Database (MySQL)                       │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                  External Services                           │
│  ┌────────────────────────────────────────────────────┐     │
│  │            TMDB API (Movie Data)                    │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Backend Layer

#### Laravel Framework (PHP 8.0+)
- **Purpose**: Server-side application logic, routing, authentication, and database management
- **Key Features Used**:
  - Eloquent ORM for database operations
  - Blade templating (minimal, mainly for base layout)
  - Laravel Breeze for authentication scaffolding
  - Middleware for request filtering and authentication
  - Form request validation
  - Service providers for application bootstrapping

#### Database
- **Engine**: MySQL
- **ORM**: Laravel Eloquent
- **Migrations**: Version-controlled database schema
- **Models**:
  - `User`: Application users
  - `Movie`: Movie watchlist entries

### Frontend Layer

#### React 19
- **Purpose**: UI rendering and interactivity
- **Features Used**:
  - Functional components with hooks
  - Component composition
  - Context API (via appearance settings)
  - Server components (via Inertia SSR)

#### TypeScript 5.7
- **Purpose**: Type safety and better developer experience
- **Configuration**: Strict mode enabled
- **Type Definitions**: Custom types in `resources/js/types/`

#### Inertia.js 2.1
- **Purpose**: Glue layer between Laravel and React
- **Features**:
  - Replaces traditional API calls
  - Server-side routing with client-side navigation
  - Automatic CSRF protection
  - Form helper utilities
  - SSR support for improved SEO and performance

#### UI Libraries
- **Radix UI**: Headless, accessible component primitives
- **Tailwind CSS 4.0**: Utility-first CSS framework
- **Lucide React**: Icon library
- **class-variance-authority**: Component variant management
- **tailwind-merge**: Intelligent Tailwind class merging

### Build Tools

#### Vite 7
- **Purpose**: Fast development server and optimized production builds
- **Features**:
  - Hot module replacement (HMR)
  - TypeScript compilation
  - CSS processing
  - Code splitting
  - SSR build support

#### Development Tools
- **ESLint**: JavaScript/TypeScript linting
- **Prettier**: Code formatting
- **TypeScript Compiler**: Type checking

## Application Flow

### Request Lifecycle

1. **User Action** (e.g., navigating to `/dashboard`)
2. **Inertia.js** intercepts the request (client-side)
3. **HTTP Request** sent to Laravel backend with `X-Inertia` header
4. **Laravel Router** matches route in `routes/web.php`
5. **Middleware** processes request (auth, CSRF, etc.)
6. **Controller** handles business logic
7. **Model** interacts with database if needed
8. **Inertia Response** returned with page component name and props
9. **React Renders** the component with received props
10. **UI Updates** without full page reload

### Authentication Flow

```
User Login Request
       ↓
LoginRequest Validation
       ↓
AuthenticatedSessionController
       ↓
Laravel Auth System
       ↓
Session Created
       ↓
Redirect to Dashboard (Inertia)
       ↓
React Dashboard Component Rendered
```

### Data Flow Example: Adding a Movie

```
1. User searches for movie in Search page
   ↓
2. Form submission via Inertia router.post()
   ↓
3. MovieController@store receives request
   ↓
4. Request validated
   ↓
5. Movie model created with TMDB data
   ↓
6. Movie saved to database
   ↓
7. Inertia redirect to List page
   ↓
8. List page rendered with updated movie list
   ↓
9. MovieCard components display movies
```

## Directory Structure Details

### Backend Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/                    # Authentication controllers
│   │   │   ├── AuthenticatedSessionController.php
│   │   │   ├── RegisteredUserController.php
│   │   │   ├── ConfirmablePasswordController.php
│   │   │   └── NewPasswordController.php
│   │   ├── Settings/                # Settings controllers
│   │   │   ├── ProfileController.php
│   │   │   └── PasswordController.php
│   │   ├── MovieController.php      # Movie CRUD operations
│   │   ├── UserController.php       # User management
│   │   └── apiActionsController.php # API actions
│   ├── Middleware/
│   │   ├── HandleInertiaRequests.php  # Share data with frontend
│   │   ├── HandleAppearance.php       # Theme handling
│   │   └── RoleMiddleware.php         # Authorization
│   └── Requests/
│       ├── Auth/
│       │   └── LoginRequest.php
│       └── Settings/
│           └── ProfileUpdateRequest.php
├── Models/
│   ├── User.php                     # User model with authentication
│   └── Movie.php                    # Movie model
└── Providers/
    └── AppServiceProvider.php       # Application services
```

### Frontend Structure

```
resources/js/
├── components/
│   ├── ui/                          # Reusable UI components (Radix UI)
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   ├── sidebar.tsx
│   │   └── ... (other UI primitives)
│   ├── my-components/               # Custom business components
│   │   ├── moviecard.tsx           # Movie display card
│   │   ├── movieform.tsx           # Movie form
│   │   ├── userform.tsx            # User form
│   │   └── modal.tsx               # Modal wrapper
│   ├── app-header.tsx               # Application header
│   ├── app-sidebar.tsx              # Application sidebar
│   ├── app-shell.tsx                # Application shell layout
│   ├── nav-main.tsx                 # Main navigation
│   ├── nav-user.tsx                 # User navigation
│   └── ... (other app components)
├── hooks/
│   ├── use-appearance.tsx           # Theme/appearance hook
│   ├── use-mobile.tsx               # Mobile detection hook
│   ├── use-mobile-navigation.ts     # Mobile nav hook
│   └── use-initials.tsx             # User initials hook
├── layouts/
│   ├── app-layout.tsx               # Main app layout
│   ├── auth-layout.tsx              # Auth pages layout
│   ├── app/
│   │   ├── app-header-layout.tsx
│   │   └── app-sidebar-layout.tsx
│   ├── auth/
│   │   ├── auth-card-layout.tsx
│   │   ├── auth-simple-layout.tsx
│   │   └── auth-split-layout.tsx
│   └── settings/
│       └── layout.tsx               # Settings pages layout
├── pages/
│   ├── dashboard.tsx                # Dashboard page
│   ├── search.tsx                   # Movie search page
│   ├── list.tsx                     # Movie list page
│   ├── auth/
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── confirm-password.tsx
│   └── settings/
│       ├── profile.tsx
│       ├── password.tsx
│       └── appearance.tsx
├── types/
│   ├── index.d.ts                   # Global types
│   ├── movie.d.ts                   # Movie types
│   └── vite-env.d.ts                # Vite environment types
├── lib/
│   └── utils.ts                     # Utility functions (cn, etc.)
├── app.tsx                          # Inertia app setup
└── ssr.tsx                          # SSR entry point
```

## Database Schema

### Users Table
```sql
- id: bigint (primary key)
- name: string
- email: string (unique)
- email_verified_at: timestamp (nullable)
- password: string
- remember_token: string (nullable)
- created_at: timestamp
- updated_at: timestamp
```

### Movies Table
```sql
- id: bigint (primary key)
- user_id: bigint (foreign key → users.id)
- title: string
- release_date: string
- popularity: decimal
- overview: text
- poster_path: string (nullable)
- tmdb_id: integer
- seen: boolean (default: false)
- created_at: timestamp
- updated_at: timestamp
```

## State Management

### Server State (Laravel)
- **Session**: User authentication, flash messages
- **Database**: Persistent data (users, movies)
- **Shared Data**: Passed to frontend via `HandleInertiaRequests` middleware

### Client State (React)
- **Component State**: Local UI state using `useState`
- **Context API**: Theme/appearance settings
- **Inertia Props**: Server data passed to components
- **Form State**: Managed by Inertia form helpers

## Security Considerations

### Authentication & Authorization
- Laravel Sanctum for session-based authentication
- CSRF protection on all state-changing requests
- Password hashing using bcrypt
- Role-based access control via middleware

### Data Validation
- Backend validation using Laravel Form Requests
- Frontend validation using HTML5 and TypeScript
- SQL injection prevention via Eloquent ORM
- XSS prevention via React's automatic escaping

### API Security
- TMDB API key stored in environment variables
- Rate limiting on API requests
- Input sanitization on all user inputs

## Performance Optimization

### Frontend
- **Code Splitting**: Automatic via Vite
- **Lazy Loading**: Route-based splitting via Inertia
- **Image Optimization**: TMDB CDN for movie posters
- **CSS Purging**: Tailwind removes unused styles
- **SSR**: Improved initial page load and SEO

### Backend
- **Query Optimization**: Eager loading to prevent N+1 queries
- **Caching**: Route, config, and view caching in production
- **Database Indexing**: On frequently queried columns

## Deployment Architecture

### Production Build
```
1. npm run build:ssr           → Compile React + SSR bundle
2. composer install --no-dev   → Install production PHP deps
3. php artisan config:cache    → Cache configuration
4. php artisan route:cache     → Cache routes
5. php artisan view:cache      → Cache views
```

### Server Requirements
- PHP 8.0+
- Node.js 16+ (for SSR)
- MySQL 5.7+
- Composer
- Web server (Apache/Nginx)

### Environment Setup
- `.env` configuration for database, app key, TMDB API
- File permissions for `storage/` and `bootstrap/cache/`
- SSL certificate for HTTPS

## Scalability Considerations

### Current Architecture
- Monolithic Laravel application
- Single database server
- Session-based authentication

### Future Improvements
- Redis for session storage and caching
- Queue system for background jobs (email, API calls)
- CDN for static assets
- Database read replicas for scaling reads
- Horizontal scaling with load balancer

## Development vs Production

### Development
- Hot module replacement (HMR)
- Detailed error messages
- Source maps enabled
- Debug mode on
- Local file storage

### Production
- Minified assets
- Generic error messages
- Source maps disabled
- Debug mode off
- Optimized autoloader
- Cached configuration

## API Integrations

### TMDB API
- **Purpose**: Fetch movie data (title, poster, overview, etc.)
- **Endpoints Used**:
  - Search movies
  - Get movie details
- **Authentication**: API key
- **Rate Limiting**: Handled by TMDB
- **Data Caching**: Could be implemented for frequently accessed movies

## Monitoring & Logging

### Logging
- Laravel logs in `storage/logs/laravel.log`
- Error tracking in production
- Query logging in development

### Monitoring
- Application health checks
- Database connection monitoring
- Error rate monitoring

---

**Last Updated**: 2025-11-17
**Version**: 1.0.0
