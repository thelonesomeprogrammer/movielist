# Claude AI Agent Guide

This document provides comprehensive guidance for AI agents (like Claude) working on the MovieList codebase. It covers architecture, conventions, common tasks, and best practices to ensure consistent and effective contributions.

## Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Common Tasks](#common-tasks)
- [Code Conventions](#code-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [AI Agent Best Practices](#ai-agent-best-practices)
  - [Documentation Guidelines for AI Agents](#documentation-guidelines-for-ai-agents)

## Project Overview

MovieList is a self-hosted web application that allows users to maintain a shared watchlist for movies. Users can add movies from TMDB (The Movie Database), mark them as watched, and collaborate on a common watchlist.

### Key Features
- User authentication and authorization
- Movie search via TMDB API
- Shared watchlist management
- Mark movies as watched/unwatched
- Responsive design (mobile and desktop)
- Dark/light theme support
- Server-side rendering (SSR) support

## Tech Stack

### Backend
- **Framework**: Laravel 11 (PHP)
- **Database**: MySQL
- **Authentication**: Laravel Breeze
- **API**: RESTful endpoints

### Frontend
- **Framework**: React 19
- **Language**: TypeScript 5.7
- **Routing**: Inertia.js 2.1 (SPA-like experience with server-side routing)
- **UI Components**: Radix UI (headless components)
- **Styling**: Tailwind CSS 4.0
- **Icons**: Lucide React
- **Build Tool**: Vite 7

### Development Tools
- **Linting**: ESLint 9 with TypeScript support
- **Formatting**: Prettier with Tailwind CSS plugin
- **Type Checking**: TypeScript strict mode

## Project Structure

```
movielist/
├── app/                          # Laravel backend code
│   ├── Http/
│   │   ├── Controllers/          # HTTP controllers
│   │   │   ├── Auth/            # Authentication controllers
│   │   │   ├── Settings/        # Settings controllers
│   │   │   ├── MovieController.php
│   │   │   └── UserController.php
│   │   ├── Middleware/          # HTTP middleware
│   │   └── Requests/            # Form request validation
│   ├── Models/                  # Eloquent models
│   │   ├── User.php
│   │   └── Movie.php
│   └── Providers/               # Service providers
├── database/
│   ├── migrations/              # Database migrations
│   └── seeders/                 # Database seeders
├── resources/
│   ├── js/                      # Frontend React/TypeScript code
│   │   ├── components/          # React components
│   │   │   ├── ui/             # Reusable UI components (Radix UI)
│   │   │   └── my-components/  # Custom components
│   │   ├── hooks/              # Custom React hooks
│   │   ├── layouts/            # Page layouts
│   │   ├── pages/              # Inertia pages
│   │   ├── types/              # TypeScript type definitions
│   │   └── lib/                # Utility functions
│   └── css/                     # CSS files
├── routes/                      # Laravel routes
│   ├── web.php                 # Web routes
│   └── api.php                 # API routes
├── public/                      # Public assets
├── storage/                     # Storage for logs, cache, uploads
├── tests/                       # PHPUnit tests
├── docs/                        # Documentation
└── config/                      # Configuration files
```

## Development Workflow

### Setting Up Development Environment

1. **Install Dependencies**
   ```bash
   composer install
   npm install
   ```

2. **Environment Configuration**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

3. **Database Setup**
   ```bash
   php artisan migrate
   ```

4. **Start Development Servers**
   ```bash
   # Terminal 1: Laravel development server
   php artisan serve

   # Terminal 2: Vite development server
   npm run dev
   ```

### Code Quality Commands

- **Lint TypeScript/React**: `npm run lint`
- **Format Code**: `npm run format`
- **Check Formatting**: `npm run format:check`
- **Type Check**: `npm run types`
- **Build**: `npm run build`
- **Build with SSR**: `npm run build:ssr`

### Git Workflow

1. **Always work on feature branches** starting with `claude/`
2. **Commit frequently** with clear, descriptive messages
3. **Push to remote** after completing tasks
4. **Follow commit message conventions** (see Style Guide)

## Common Tasks

### Adding a New Page

1. Create a new component in `resources/js/pages/`
2. Add route in `routes/web.php`
3. Create controller method that returns Inertia response:
   ```php
   use Inertia\Inertia;

   public function index()
   {
       return Inertia::render('PageName', [
           'data' => $data
       ]);
   }
   ```

### Creating a New Component

1. For reusable UI components: `resources/js/components/ui/`
2. For feature-specific components: `resources/js/components/my-components/`
3. Follow naming conventions: `kebab-case.tsx` for files, `PascalCase` for components
4. Use TypeScript for all components
5. Define prop types using TypeScript interfaces

Example:
```tsx
import { ReactElement } from "react";

interface MyComponentProps {
    title: string;
    count?: number;
}

export default function MyComponent({ title, count = 0 }: MyComponentProps) {
    return (
        <div>
            <h2>{title}</h2>
            <p>Count: {count}</p>
        </div>
    );
}
```

### Adding a New Model

1. Create migration: `php artisan make:migration create_table_name`
2. Create model: `php artisan make:model ModelName`
3. Define fillable fields and relationships in the model
4. Run migration: `php artisan migrate`

### Working with the Movie Model

The Movie model has the following structure:
```php
protected $fillable = [
    'title',
    'release_date',
    'popularity',
    'overview',
    'poster_path',
    'tmdb_id',
    'seen'
];
```

### Adding TypeScript Types

Create type definitions in `resources/js/types/` with `.d.ts` extension:

```typescript
// resources/js/types/movie.d.ts
export interface Movie {
    id: number;
    title: string;
    release_date: string;
    popularity: number;
    overview: string;
    poster_path: string | null;
    tmdb_id: number;
    seen: boolean;
}
```

### Using Inertia.js

Inertia.js provides SPA-like navigation without a separate API:

**In Controller:**
```php
return Inertia::render('PageName', [
    'movies' => Movie::all(),
    'user' => auth()->user()
]);
```

**In React Component:**
```tsx
import { router } from '@inertiajs/react';

// Navigate
router.visit('/movies');

// Submit form
router.post('/movies', formData);
```

### Working with Tailwind CSS

- Use Tailwind utility classes for styling
- Follow responsive design patterns: `class="text-sm md:text-base lg:text-lg"`
- Use dark mode classes when needed: `class="bg-white dark:bg-gray-800"`
- Leverage the `cn()` utility for conditional classes

## Code Conventions

### TypeScript/React

1. **File Naming**
   - Components: `kebab-case.tsx`
   - Hooks: `use-hook-name.tsx` or `use-hook-name.ts`
   - Types: `name.d.ts`
   - Utilities: `kebab-case.ts`

2. **Component Structure**
   - Export default for page components
   - Use named exports for utility components (optional)
   - Define interfaces before component
   - Destructure props in function signature

3. **Import Order** (automatically handled by Prettier)
   - React imports
   - Third-party libraries
   - Inertia imports
   - Components (@ aliased imports)
   - Types
   - Utilities

4. **State Management**
   - Use React hooks (useState, useEffect, etc.)
   - Create custom hooks for complex logic
   - Share state via Inertia props

### PHP/Laravel

1. **File Naming**
   - Controllers: `PascalCase` with `Controller` suffix
   - Models: `PascalCase` (singular)
   - Migrations: Snake_case with timestamp prefix

2. **Code Style**
   - Follow PSR-12 coding standard
   - Use type hints for parameters and return types
   - Use Eloquent ORM for database operations

3. **Routes**
   - Use route names for all routes
   - Group related routes with middleware
   - Use resource controllers when appropriate

### CSS/Styling

1. **Prefer Tailwind utility classes** over custom CSS
2. **Use component variants** with `class-variance-authority` for complex components
3. **Mobile-first approach**: Design for mobile, then add responsive breakpoints

## Testing Guidelines

### Frontend Testing
- Add tests for complex components and hooks
- Test user interactions and edge cases
- Use React Testing Library patterns

### Backend Testing
- Write PHPUnit tests for controllers and models
- Test API endpoints
- Test authentication and authorization
- Run tests: `php artisan test`

## Deployment

### Build for Production
```bash
npm run build:ssr
composer install --optimize-autoloader --no-dev
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Environment Variables
Ensure all required environment variables are set in production:
- `APP_ENV=production`
- `APP_DEBUG=false`
- Database credentials
- TMDB API key (if applicable)

## Troubleshooting

### Common Issues

1. **Inertia version mismatch**
   - Clear cache: `php artisan cache:clear`
   - Rebuild assets: `npm run build`

2. **TypeScript errors**
   - Run type check: `npm run types`
   - Check `tsconfig.json` for correct paths

3. **Vite build errors**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Check for conflicting dependencies

4. **Database errors**
   - Run migrations: `php artisan migrate:fresh`
   - Check database connection in `.env`

5. **CSS not updating**
   - Restart Vite dev server
   - Clear browser cache
   - Check Tailwind configuration

### Debugging Tips

1. **Frontend**: Use React DevTools and browser console
2. **Backend**: Check Laravel logs in `storage/logs/`
3. **Network**: Use browser Network tab to inspect Inertia requests
4. **Database**: Use `php artisan tinker` for quick queries

## AI Agent Best Practices

When working on this codebase as an AI agent:

1. **Always read existing code** before making changes to understand patterns
2. **Maintain consistency** with existing code style and structure
3. **Update TypeScript types** when changing data structures
4. **Test changes** by running linters and type checks
5. **Consider mobile responsiveness** for all UI changes
6. **Follow the style guide** documented in `docs/STYLE_GUIDE.md`
7. **Update documentation** when adding significant features
8. **Use the TodoWrite tool** to track multi-step tasks
9. **Commit and push changes** when tasks are complete
10. **Ask for clarification** when requirements are ambiguous

### Documentation Guidelines for AI Agents

When creating or updating documentation:

1. **Always write documentation in the `docs/` directory** (except for root-level core docs like `CLAUDE.md`, `README.md`)
2. **Use lifecycle suffixes** for all documentation files:
   - `_S.md` - Short-lived docs (temporary, task-specific)
   - `_L.md` - Long-lived docs (permanent reference material)
   - `_A.md` - Archived docs (historical, no longer active)
3. **Follow the documentation style guide** in `docs/DOC_STYLE_GUIDE.md`
4. **Include proper structure**: Title, description, table of contents, metadata footer
5. **Archive completed short-lived docs**: Rename `*_S.md` → `*_A.md` when task is complete

**Examples**:
- Creating task plan: `docs/feature-x-implementation_S.md`
- Creating API reference: `docs/api/endpoints_L.md`
- Archiving completed task: Rename to `feature-x-implementation_A.md`, add archival notice

See `docs/README.md` and `docs/DOC_STYLE_GUIDE.md` for complete documentation standards.

## Additional Resources

- [Laravel Documentation](https://laravel.com/docs)
- [Inertia.js Documentation](https://inertiajs.com/)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Radix UI Documentation](https://www.radix-ui.com/)

## Project-Specific Notes

### TMDB Integration
- Movie data comes from The Movie Database (TMDB) API
- Posters are loaded from: `https://image.tmdb.org/t/p/w200${movie.poster_path}`
- Search functionality queries TMDB for movie information

### Authentication
- Uses Laravel Breeze for authentication scaffolding
- Inertia-based auth views in `resources/js/pages/auth/`
- User roles and permissions handled via middleware

### Settings Pages
- Profile settings: `resources/js/pages/settings/profile.tsx`
- Password settings: `resources/js/pages/settings/password.tsx`
- Appearance settings: `resources/js/pages/settings/appearance.tsx`

---

**Last Updated**: 2025-11-17
**Version**: 1.0.0
