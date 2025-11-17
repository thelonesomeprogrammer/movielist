# MovieList Style Guide

This style guide defines coding conventions, naming patterns, and best practices for the MovieList project. Following these guidelines ensures consistency and maintainability across the codebase.

## Table of Contents

- [General Principles](#general-principles)
- [TypeScript/React Style](#typescriptreact-style)
- [PHP/Laravel Style](#phplarave-style)
- [CSS/Tailwind Style](#csstailwind-style)
- [File Organization](#file-organization)
- [Naming Conventions](#naming-conventions)
- [Code Formatting](#code-formatting)
- [Comments and Documentation](#comments-and-documentation)
- [Git Conventions](#git-conventions)

## General Principles

### Code Quality Standards

1. **Readability First**: Write code that is easy to understand
2. **Consistency**: Follow existing patterns in the codebase
3. **DRY (Don't Repeat Yourself)**: Extract reusable logic
4. **KISS (Keep It Simple, Stupid)**: Prefer simple solutions
5. **YAGNI (You Aren't Gonna Need It)**: Don't add unnecessary features
6. **Type Safety**: Use TypeScript types, PHP type hints

### Project Conventions

- **Use English** for all code, comments, and documentation
- **Follow framework conventions** (Laravel, React best practices)
- **Accessibility matters**: Follow WCAG 2.1 guidelines where applicable
- **Mobile-first**: Design for mobile, enhance for desktop
- **Test your code**: Run linters and type checks before committing

## TypeScript/React Style

### File Naming

```
Component files:     kebab-case.tsx
Hook files:          use-hook-name.tsx or use-hook-name.ts
Type definition:     name.d.ts
Utility files:       kebab-case.ts
Test files:          name.test.tsx
```

**Examples:**
```
✅ movie-card.tsx
✅ use-mobile.tsx
✅ movie.d.ts
✅ utils.ts

❌ MovieCard.tsx
❌ useMobile.tsx
❌ movie.ts (for types, use .d.ts)
```

### Component Structure

#### Functional Components

Use functional components with TypeScript:

```tsx
// ✅ Good: Clear props interface, destructured props
import { ReactElement } from "react";
import { Card } from "@/components/ui/card";

interface MovieCardProps {
    title: string;
    releaseDate: string;
    onSelect?: () => void;
}

export default function MovieCard({
    title,
    releaseDate,
    onSelect
}: MovieCardProps) {
    return (
        <Card>
            <h2>{title}</h2>
            <p>{releaseDate}</p>
            {onSelect && <button onClick={onSelect}>Select</button>}
        </Card>
    );
}

// ❌ Bad: No types, unclear props
export default function MovieCard(props) {
    return (
        <div>
            <h2>{props.title}</h2>
            <p>{props.releaseDate}</p>
        </div>
    );
}
```

#### Component with Layout

```tsx
import { Head } from '@inertiajs/react';
import AppLayout from '@/layouts/app-layout';

interface PageProps {
    data: string[];
}

export default function ExamplePage({ data }: PageProps) {
    return (
        <>
            <Head title="Example Page" />
            <div>
                {/* Page content */}
            </div>
        </>
    );
}

// Attach layout to component
ExamplePage.layout = (page: React.ReactNode) => (
    <AppLayout>{page}</AppLayout>
);
```

### TypeScript Best Practices

#### Interface vs Type

Prefer **interfaces** for object shapes, **types** for unions/intersections:

```tsx
// ✅ Good: Interface for object shape
interface User {
    id: number;
    name: string;
    email: string;
}

// ✅ Good: Type for union
type Status = 'pending' | 'active' | 'inactive';

// ✅ Good: Type for intersection
type UserWithStatus = User & { status: Status };
```

#### Explicit Return Types

Add return types for complex functions:

```tsx
// ✅ Good: Explicit return type
function calculateTotal(items: Item[]): number {
    return items.reduce((sum, item) => sum + item.price, 0);
}

// ✅ OK for simple functions
const greeting = (name: string) => `Hello, ${name}`;
```

#### Avoid `any`

Never use `any` unless absolutely necessary:

```tsx
// ❌ Bad
function processData(data: any) {
    return data.value;
}

// ✅ Good: Use proper types
interface DataItem {
    value: string;
}

function processData(data: DataItem) {
    return data.value;
}

// ✅ Good: Use unknown for truly unknown types
function processUnknown(data: unknown) {
    if (typeof data === 'object' && data !== null && 'value' in data) {
        return (data as DataItem).value;
    }
}
```

#### Optional vs Undefined

Use optional properties appropriately:

```tsx
// ✅ Good
interface Props {
    required: string;
    optional?: number;  // Can be undefined or omitted
}

// ❌ Avoid
interface Props {
    required: string;
    optional: number | undefined;  // Must be specified
}
```

### React Patterns

#### Hooks

```tsx
// ✅ Good: Custom hook with proper typing
import { useState, useEffect } from 'react';

interface UseDataResult {
    data: string[];
    loading: boolean;
    error: Error | null;
}

export function useData(url: string): UseDataResult {
    const [data, setData] = useState<string[]>([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<Error | null>(null);

    useEffect(() => {
        fetch(url)
            .then(res => res.json())
            .then(setData)
            .catch(setError)
            .finally(() => setLoading(false));
    }, [url]);

    return { data, loading, error };
}
```

#### Event Handlers

```tsx
// ✅ Good: Properly typed event handlers
function handleClick(event: React.MouseEvent<HTMLButtonElement>) {
    event.preventDefault();
    // Handle click
}

function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
    setValue(event.target.value);
}

// ✅ Good: Inline handlers for simple cases
<button onClick={() => setCount(count + 1)}>
    Increment
</button>
```

#### Conditional Rendering

```tsx
// ✅ Good: Clear conditional rendering
{isLoading && <Spinner />}
{error && <ErrorMessage error={error} />}
{data && <DataDisplay data={data} />}

// ✅ Good: Ternary for either/or
{isLoggedIn ? <Dashboard /> : <Login />}

// ❌ Avoid: Complex nested ternaries
{isLoading ? <Spinner /> : error ? <Error /> : data ? <Data /> : null}

// ✅ Better: Early returns or separate logic
if (isLoading) return <Spinner />;
if (error) return <ErrorMessage error={error} />;
if (!data) return null;
return <DataDisplay data={data} />;
```

### Import Organization

Organize imports in the following order (Prettier handles this automatically):

```tsx
// 1. React imports
import { useState, useEffect } from 'react';

// 2. Third-party libraries
import { router } from '@inertiajs/react';

// 3. Components (using @ alias)
import { Button } from '@/components/ui/button';
import MovieCard from '@/components/my-components/moviecard';

// 4. Types
import type { Movie } from '@/types/movie';

// 5. Utilities
import { cn } from '@/lib/utils';

// 6. Relative imports (avoid when possible, use @ alias)
import { helper } from './helper';
```

## PHP/Laravel Style

### File Naming

```
Controllers:     PascalCase + Controller suffix
Models:          PascalCase (singular)
Migrations:      snake_case
Middleware:      PascalCase
Requests:        PascalCase + Request suffix
```

**Examples:**
```
✅ MovieController.php
✅ User.php
✅ 2024_01_01_000000_create_movies_table.php
✅ HandleInertiaRequests.php
✅ LoginRequest.php
```

### Code Style

Follow **PSR-12** coding standard:

```php
<?php

// ✅ Good: Type hints, return types, proper formatting
namespace App\Http\Controllers;

use App\Models\Movie;
use Inertia\Inertia;
use Inertia\Response;

class MovieController extends Controller
{
    public function index(): Response
    {
        $movies = Movie::where('seen', false)
            ->orderBy('created_at', 'desc')
            ->get();

        return Inertia::render('list', [
            'movies' => $movies,
        ]);
    }

    public function store(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'tmdb_id' => 'required|integer',
        ]);

        Movie::create($validated);

        return redirect()->route('movies.index');
    }
}

// ❌ Bad: No type hints, inconsistent formatting
class MovieController extends Controller
{
    public function index()
    {
        $movies = Movie::where('seen',false)->orderBy('created_at','desc')->get();
        return Inertia::render('list',['movies'=>$movies]);
    }
}
```

### Eloquent Best Practices

```php
// ✅ Good: Use Eloquent relationships
$user->movies()->where('seen', false)->get();

// ❌ Avoid: Raw queries when Eloquent can handle it
DB::select('SELECT * FROM movies WHERE user_id = ?', [$userId]);

// ✅ Good: Eager loading to prevent N+1
$movies = Movie::with('user')->get();

// ❌ Bad: Lazy loading in loop (N+1 problem)
foreach ($movies as $movie) {
    echo $movie->user->name;  // New query for each movie!
}

// ✅ Good: Use fillable instead of guarded
protected $fillable = ['title', 'release_date', 'popularity'];

// ✅ Good: Cast attributes
protected $casts = [
    'seen' => 'boolean',
    'release_date' => 'date',
    'popularity' => 'decimal:2',
];
```

### Controller Conventions

```php
// ✅ Good: Resource controller methods
class MovieController extends Controller
{
    public function index()     // Display list
    public function create()    // Show create form
    public function store()     // Save new resource
    public function show($id)   // Display single resource
    public function edit($id)   // Show edit form
    public function update($id) // Update resource
    public function destroy($id) // Delete resource
}

// ✅ Good: Return types for Inertia
public function index(): Response
{
    return Inertia::render('movies/index', [
        'movies' => Movie::all(),
    ]);
}

// ✅ Good: Use Form Requests for complex validation
public function store(StoreMovieRequest $request): RedirectResponse
{
    Movie::create($request->validated());
    return redirect()->route('movies.index');
}
```

### Validation

```php
// ✅ Good: Use Form Request classes
class StoreMovieRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => 'required|string|max:255',
            'release_date' => 'required|date',
            'tmdb_id' => 'required|integer|unique:movies',
        ];
    }

    public function messages(): array
    {
        return [
            'title.required' => 'Please enter a movie title',
            'tmdb_id.unique' => 'This movie is already in your list',
        ];
    }
}

// ✅ OK for simple validation
$request->validate([
    'email' => 'required|email',
    'password' => 'required|min:8',
]);
```

## CSS/Tailwind Style

### Utility-First Approach

Prefer Tailwind utilities over custom CSS:

```tsx
// ✅ Good: Tailwind utilities
<div className="flex items-center gap-4 p-4 rounded-lg bg-white shadow-md">
    <h2 className="text-lg font-semibold">Title</h2>
</div>

// ❌ Avoid: Custom CSS when Tailwind can handle it
<div className="custom-card">
    <h2 className="custom-title">Title</h2>
</div>
```

### Responsive Design

Use mobile-first approach:

```tsx
// ✅ Good: Mobile-first responsive classes
<div className="text-sm md:text-base lg:text-lg">
    Responsive text
</div>

<div className="flex-col md:flex-row">
    Mobile: column, Desktop: row
</div>

// Default = mobile
// md: = tablet (768px+)
// lg: = desktop (1024px+)
// xl: = large desktop (1280px+)
```

### Class Organization

Use the `cn()` utility for conditional classes:

```tsx
import { cn } from '@/lib/utils';

// ✅ Good: Clean conditional classes
<button
    className={cn(
        "px-4 py-2 rounded-md font-medium",
        "transition-colors duration-200",
        isActive && "bg-blue-500 text-white",
        !isActive && "bg-gray-200 text-gray-700",
        isDisabled && "opacity-50 cursor-not-allowed"
    )}
>
    Button
</button>

// ❌ Avoid: String concatenation
<button className={`px-4 py-2 ${isActive ? 'bg-blue-500' : 'bg-gray-200'}`}>
```

### Component Variants (CVA)

For complex components with variants:

```tsx
import { cva, type VariantProps } from "class-variance-authority";

const buttonVariants = cva(
    // Base classes
    "inline-flex items-center justify-center rounded-md font-medium transition-colors",
    {
        variants: {
            variant: {
                default: "bg-blue-500 text-white hover:bg-blue-600",
                outline: "border border-gray-300 bg-white hover:bg-gray-50",
                ghost: "hover:bg-gray-100",
            },
            size: {
                sm: "h-8 px-3 text-sm",
                md: "h-10 px-4 text-base",
                lg: "h-12 px-6 text-lg",
            },
        },
        defaultVariants: {
            variant: "default",
            size: "md",
        },
    }
);

interface ButtonProps
    extends React.ButtonHTMLAttributes<HTMLButtonElement>,
        VariantProps<typeof buttonVariants> {
    // Additional props
}

export function Button({ variant, size, className, ...props }: ButtonProps) {
    return (
        <button
            className={cn(buttonVariants({ variant, size, className }))}
            {...props}
        />
    );
}
```

### Dark Mode

Support dark mode when applicable:

```tsx
// ✅ Good: Dark mode support
<div className="bg-white dark:bg-gray-800 text-gray-900 dark:text-white">
    Content
</div>
```

## File Organization

### Frontend Structure

```
resources/js/
├── components/
│   ├── ui/              # Reusable UI primitives (Button, Card, etc.)
│   └── my-components/   # Business logic components (MovieCard, etc.)
├── hooks/               # Custom React hooks
├── layouts/             # Page layouts
├── pages/               # Inertia page components
├── types/               # TypeScript type definitions
└── lib/                 # Utility functions
```

### Backend Structure

```
app/
├── Http/
│   ├── Controllers/     # Request handlers
│   ├── Middleware/      # Request middleware
│   └── Requests/        # Form request validation
├── Models/              # Eloquent models
└── Providers/           # Service providers
```

## Naming Conventions

### Variables and Functions

```typescript
// ✅ Good: Descriptive camelCase
const userCount = 10;
const isAuthenticated = true;
const movieList = [];

function calculateTotal(items: Item[]): number { }
function handleSubmit(event: FormEvent): void { }

// ❌ Bad: Unclear or inconsistent
const uc = 10;
const authenticated = true;  // Missing "is" prefix for boolean
const movie_list = [];       // snake_case in TypeScript
```

### Components

```typescript
// ✅ Good: PascalCase for components
function MovieCard() { }
function UserProfile() { }
function NavigationMenu() { }

// ❌ Bad
function movieCard() { }
function user_profile() { }
```

### Constants

```typescript
// ✅ Good: SCREAMING_SNAKE_CASE for true constants
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = 'https://api.example.com';

// ✅ Good: Regular camelCase for config objects
const apiConfig = {
    baseUrl: 'https://api.example.com',
    timeout: 5000,
};
```

### PHP Naming

```php
// ✅ Good: PascalCase for classes
class MovieController { }
class Movie extends Model { }

// ✅ Good: camelCase for methods and variables
public function getUserMovies() { }
$isAuthenticated = true;

// ✅ Good: snake_case for database columns
'release_date', 'poster_path', 'created_at'
```

## Code Formatting

### Prettier Configuration

The project uses Prettier with these settings:

```json
{
    "printWidth": 80,
    "tabWidth": 4,
    "useTabs": true,
    "semi": true,
    "singleQuote": false,
    "trailingComma": "es5",
    "bracketSpacing": true,
    "arrowParens": "avoid"
}
```

### ESLint Rules

Key ESLint rules:
- Enforce TypeScript type safety
- Prefer const over let
- No unused variables
- React hooks rules
- Accessibility rules

### Indentation

- **TypeScript/JavaScript**: Tabs (configured in Prettier)
- **PHP**: 4 spaces (PSR-12 standard)
- **Blade templates**: 4 spaces

## Comments and Documentation

### When to Comment

```typescript
// ✅ Good: Explain WHY, not WHAT
// Retry failed requests up to 3 times to handle temporary network issues
const MAX_RETRY_COUNT = 3;

// ✅ Good: Document complex logic
/**
 * Calculates the discounted price based on user tier and promotion codes.
 *
 * @param originalPrice - The original price before discounts
 * @param userTier - User's membership tier (basic, premium, vip)
 * @param promoCode - Optional promotional code
 * @returns The final price after all applicable discounts
 */
function calculateDiscountedPrice(
    originalPrice: number,
    userTier: UserTier,
    promoCode?: string
): number {
    // Implementation
}

// ❌ Bad: Obvious comments
// Set the count to 0
const count = 0;

// ❌ Bad: Commented-out code (delete it instead)
// const oldFunction = () => { ... };
```

### JSDoc/PHPDoc

Use for public APIs and complex functions:

```typescript
/**
 * Custom hook for managing movie list state
 *
 * @param initialMovies - Initial list of movies
 * @returns Object containing movies, add/remove functions, and loading state
 *
 * @example
 * const { movies, addMovie, removeMovie } = useMovieList([]);
 */
export function useMovieList(initialMovies: Movie[]) {
    // Implementation
}
```

```php
/**
 * Store a newly created movie in storage.
 *
 * @param  \App\Http\Requests\StoreMovieRequest  $request
 * @return \Illuminate\Http\RedirectResponse
 */
public function store(StoreMovieRequest $request): RedirectResponse
{
    // Implementation
}
```

### TODO Comments

```typescript
// TODO: Add error handling for network failures
// FIXME: This causes a memory leak in Safari
// HACK: Temporary workaround until API is fixed
// NOTE: This behavior is intentional per product requirements
```

## Git Conventions

### Branch Naming

```
feature/add-movie-search
fix/login-redirect-issue
refactor/movie-card-component
docs/update-readme
claude/ai-generated-feature
```

### Commit Messages

Follow Conventional Commits:

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: Performance improvement
- `test`: Adding or updating tests
- `chore`: Changes to build process or auxiliary tools

**Examples:**

```
feat(movies): add TMDB search integration

Integrate with TMDB API to allow users to search for movies by title.
Includes error handling and loading states.

Closes #42

---

fix(auth): resolve login redirect loop

Users were being redirected to login even after successful authentication.
Fixed by updating middleware to properly check session state.

---

docs: update installation instructions

Added steps for environment configuration and common troubleshooting.

---

refactor(components): extract MovieCard into separate component

Improved code organization and reusability.
```

### Commit Frequency

- Commit often with logical, atomic changes
- Each commit should represent a complete, working change
- Don't commit broken code or commented-out code
- Run linters before committing

## Code Review Checklist

Before submitting code for review (or AI completion):

- [ ] Code follows style guide conventions
- [ ] TypeScript types are properly defined
- [ ] No console.log() or dd() left in code
- [ ] Responsive design works on mobile and desktop
- [ ] No linting errors (`npm run lint`)
- [ ] No type errors (`npm run types`)
- [ ] Code is formatted (`npm run format`)
- [ ] Meaningful commit messages
- [ ] No sensitive data (API keys, passwords) in code
- [ ] Comments explain complex logic
- [ ] Accessibility considerations addressed

---

**Last Updated**: 2025-11-17
**Version**: 1.0.0
