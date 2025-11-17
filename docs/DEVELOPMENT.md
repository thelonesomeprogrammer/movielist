# MovieList Development Guide

This guide covers development workflows, best practices, and common patterns for contributing to the MovieList project.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Environment](#development-environment)
- [Project Commands](#project-commands)
- [Development Workflow](#development-workflow)
- [Code Patterns](#code-patterns)
- [Database Operations](#database-operations)
- [Testing](#testing)
- [Debugging](#debugging)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **PHP 8.0 or higher**
  - Check: `php --version`
  - Extensions: OpenSSL, PDO, Mbstring, Tokenizer, XML, Ctype, JSON, BCMath

- **Composer** (PHP dependency manager)
  - Check: `composer --version`
  - Install: https://getcomposer.org/

- **Node.js 16 or higher**
  - Check: `node --version`
  - Recommended: Use nvm for version management

- **npm** (comes with Node.js)
  - Check: `npm --version`

- **MySQL 5.7 or higher**
  - Check: `mysql --version`
  - Alternative: MariaDB 10.3+

### Initial Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/thelonesomeprogrammer/movielist.git
   cd movielist
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install JavaScript dependencies**
   ```bash
   npm install
   ```

4. **Set up environment file**
   ```bash
   cp .env.example .env
   ```

5. **Configure your `.env` file**
   ```env
   APP_NAME=MovieList
   APP_ENV=local
   APP_DEBUG=true
   APP_URL=http://localhost:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=movielist
   DB_USERNAME=your_username
   DB_PASSWORD=your_password

   # Optional: TMDB API key for movie data
   TMDB_API_KEY=your_api_key_here
   ```

6. **Generate application key**
   ```bash
   php artisan key:generate
   ```

7. **Create database**
   ```bash
   mysql -u root -p
   CREATE DATABASE movielist;
   exit;
   ```

8. **Run migrations**
   ```bash
   php artisan migrate
   ```

9. **Start development servers**
   ```bash
   # Terminal 1: Laravel backend
   php artisan serve

   # Terminal 2: Vite frontend
   npm run dev
   ```

10. **Access the application**
    - Open http://localhost:8000 in your browser
    - Register a new account to get started

## Development Environment

### Recommended IDE Setup

#### Visual Studio Code
Recommended extensions:
- **PHP Intelephense**: PHP language support
- **Laravel Extra Intellisense**: Laravel autocomplete
- **ESLint**: JavaScript/TypeScript linting
- **Prettier**: Code formatting
- **Tailwind CSS IntelliSense**: Tailwind class autocomplete
- **TypeScript Vue Plugin (Volar)**: TypeScript support for TSX

#### PhpStorm
Built-in support for:
- Laravel
- TypeScript/React
- Composer
- Database tools

### Code Quality Tools

The project includes several tools to maintain code quality:

1. **ESLint** - JavaScript/TypeScript linting
2. **Prettier** - Code formatting
3. **TypeScript** - Type checking
4. **PHP CS Fixer** - PHP code style (`.php-cs-fixer.cache` present)

## Project Commands

### Frontend Commands

```bash
# Start Vite development server (HMR enabled)
npm run dev

# Build for production
npm run build

# Build with SSR support
npm run build:ssr

# Lint TypeScript/React code
npm run lint

# Format code with Prettier
npm run format

# Check if code is formatted
npm run format:check

# Type check without emitting files
npm run types
```

### Backend Commands

```bash
# Start Laravel development server
php artisan serve

# Run database migrations
php artisan migrate

# Rollback last migration
php artisan migrate:rollback

# Refresh database (drop and recreate)
php artisan migrate:fresh

# Seed database
php artisan db:seed

# Create new controller
php artisan make:controller ControllerName

# Create new model
php artisan make:model ModelName

# Create new migration
php artisan make:migration create_table_name

# Clear application cache
php artisan cache:clear

# Clear config cache
php artisan config:clear

# Clear route cache
php artisan route:clear

# Clear view cache
php artisan view:clear

# Interactive REPL
php artisan tinker
```

### Code Quality Commands

```bash
# Run all quality checks before committing
npm run lint && npm run format:check && npm run types

# Fix linting issues automatically
npm run lint

# Format all files
npm run format
```

## Development Workflow

### Feature Development

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Follow the style guide in `docs/STYLE_GUIDE.md`
   - Write clean, self-documenting code
   - Add TypeScript types for new interfaces

3. **Test your changes**
   ```bash
   npm run lint
   npm run types
   php artisan test  # if tests exist
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add description of feature"
   ```

5. **Push to remote**
   ```bash
   git push -u origin feature/your-feature-name
   ```

### Branch Naming Conventions

- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `claude/` - AI agent development branches

### Commit Message Format

Follow conventional commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(movies): add movie search functionality
fix(auth): resolve login redirect issue
docs: update installation instructions
refactor(components): extract MovieCard component
```

## Code Patterns

### Creating a New Page

1. **Create the React component**
   ```tsx
   // resources/js/pages/example.tsx
   import { Head } from '@inertiajs/react';
   import AppLayout from '@/layouts/app-layout';

   interface ExamplePageProps {
       data: string;
   }

   export default function ExamplePage({ data }: ExamplePageProps) {
       return (
           <>
               <Head title="Example Page" />
               <div>
                   <h1>Example Page</h1>
                   <p>{data}</p>
               </div>
           </>
       );
   }

   ExamplePage.layout = (page: React.ReactNode) => (
       <AppLayout>{page}</AppLayout>
   );
   ```

2. **Add the route**
   ```php
   // routes/web.php
   use App\Http\Controllers\ExampleController;

   Route::get('/example', [ExampleController::class, 'index'])
       ->middleware('auth')
       ->name('example');
   ```

3. **Create the controller**
   ```php
   // app/Http/Controllers/ExampleController.php
   namespace App\Http\Controllers;

   use Inertia\Inertia;

   class ExampleController extends Controller
   {
       public function index()
       {
           return Inertia::render('example', [
               'data' => 'Hello from Laravel!'
           ]);
       }
   }
   ```

### Creating a Reusable Component

```tsx
// resources/js/components/ui/example-component.tsx
import * as React from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

const exampleVariants = cva(
    "base-classes-here",
    {
        variants: {
            variant: {
                default: "default-classes",
                secondary: "secondary-classes",
            },
            size: {
                default: "default-size-classes",
                sm: "small-size-classes",
                lg: "large-size-classes",
            },
        },
        defaultVariants: {
            variant: "default",
            size: "default",
        },
    }
);

export interface ExampleComponentProps
    extends React.HTMLAttributes<HTMLDivElement>,
        VariantProps<typeof exampleVariants> {
    title: string;
}

const ExampleComponent = React.forwardRef<HTMLDivElement, ExampleComponentProps>(
    ({ className, variant, size, title, children, ...props }, ref) => {
        return (
            <div
                ref={ref}
                className={cn(exampleVariants({ variant, size, className }))}
                {...props}
            >
                <h3>{title}</h3>
                {children}
            </div>
        );
    }
);

ExampleComponent.displayName = "ExampleComponent";

export { ExampleComponent, exampleVariants };
```

### Creating a Custom Hook

```tsx
// resources/js/hooks/use-example.tsx
import { useState, useEffect } from 'react';

export function useExample(initialValue: string) {
    const [value, setValue] = useState(initialValue);

    useEffect(() => {
        // Effect logic here
        console.log('Value changed:', value);
    }, [value]);

    return { value, setValue };
}
```

### Working with Forms (Inertia.js)

```tsx
import { useForm } from '@inertiajs/react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import InputError from '@/components/input-error';

interface FormData {
    title: string;
    description: string;
}

export default function ExampleForm() {
    const { data, setData, post, processing, errors } = useForm<FormData>({
        title: '',
        description: '',
    });

    function handleSubmit(e: React.FormEvent) {
        e.preventDefault();
        post('/example', {
            preserveScroll: true,
            onSuccess: () => {
                // Handle success
            },
        });
    }

    return (
        <form onSubmit={handleSubmit}>
            <div>
                <Input
                    value={data.title}
                    onChange={e => setData('title', e.target.value)}
                    placeholder="Title"
                />
                <InputError message={errors.title} />
            </div>

            <div>
                <Input
                    value={data.description}
                    onChange={e => setData('description', e.target.value)}
                    placeholder="Description"
                />
                <InputError message={errors.description} />
            </div>

            <Button type="submit" disabled={processing}>
                Submit
            </Button>
        </form>
    );
}
```

## Database Operations

### Creating a Migration

```bash
# Create migration
php artisan make:migration create_movies_table

# Edit migration file
# database/migrations/YYYY_MM_DD_HHMMSS_create_movies_table.php
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('movies', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->string('title');
            $table->string('release_date');
            $table->decimal('popularity', 8, 2);
            $table->text('overview');
            $table->string('poster_path')->nullable();
            $table->integer('tmdb_id');
            $table->boolean('seen')->default(false);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('movies');
    }
};
```

### Creating a Model

```bash
php artisan make:model Movie
```

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Movie extends Model
{
    protected $fillable = [
        'title',
        'release_date',
        'popularity',
        'overview',
        'poster_path',
        'tmdb_id',
        'seen'
    ];

    protected $casts = [
        'seen' => 'boolean',
        'popularity' => 'decimal:2',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

### Database Seeding

```bash
php artisan make:seeder MovieSeeder
```

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Movie;
use App\Models\User;

class MovieSeeder extends Seeder
{
    public function run(): void
    {
        $user = User::first();

        Movie::create([
            'user_id' => $user->id,
            'title' => 'Example Movie',
            'release_date' => '2024-01-01',
            'popularity' => 8.5,
            'overview' => 'An example movie for testing',
            'poster_path' => '/example.jpg',
            'tmdb_id' => 12345,
            'seen' => false,
        ]);
    }
}
```

## Testing

### Running Tests

```bash
# Run all tests
php artisan test

# Run specific test file
php artisan test --filter=ExampleTest

# Run with coverage
php artisan test --coverage
```

### Writing Tests

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\Movie;
use Illuminate\Foundation\Testing\RefreshDatabase;

class MovieTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_view_movies(): void
    {
        $user = User::factory()->create();
        $movie = Movie::factory()->create(['user_id' => $user->id]);

        $response = $this->actingAs($user)->get('/list');

        $response->assertStatus(200);
        $response->assertSee($movie->title);
    }
}
```

## Debugging

### Frontend Debugging

1. **React DevTools**
   - Install browser extension
   - Inspect component tree and props

2. **Console Logging**
   ```tsx
   console.log('Component rendered:', props);
   ```

3. **Vite Source Maps**
   - Enabled in development mode
   - Shows original TypeScript source in browser

### Backend Debugging

1. **Laravel Debugbar** (optional, install separately)
   ```bash
   composer require barryvdh/laravel-debugbar --dev
   ```

2. **Dump and Die**
   ```php
   dd($variable); // Dump and die
   dump($variable); // Dump without stopping
   ```

3. **Logs**
   ```php
   use Illuminate\Support\Facades\Log;

   Log::info('Debug message', ['data' => $data]);
   ```

   View logs: `storage/logs/laravel.log`

4. **Tinker**
   ```bash
   php artisan tinker
   >>> User::all()
   >>> Movie::where('seen', false)->get()
   ```

### Debugging Inertia Requests

1. **Network Tab**
   - Check request/response in browser DevTools
   - Look for `X-Inertia` header

2. **Inertia DevTools** (optional)
   - Browser extension for inspecting Inertia requests

## Common Tasks

### Adding a Navigation Item

Edit `resources/js/nav.tsx`:

```tsx
export const navMain = [
    {
        title: "Dashboard",
        url: "/dashboard",
        icon: Home,
    },
    {
        title: "New Item",
        url: "/new-item",
        icon: YourIcon,
    },
];
```

### Adding a Setting Page

1. Create page in `resources/js/pages/settings/`
2. Add route in `routes/web.php`
3. Add link in settings navigation

### Changing Theme Colors

Edit Tailwind configuration and CSS variables in `resources/css/app.css`

### Adding TypeScript Types

```typescript
// resources/js/types/example.d.ts
export interface Example {
    id: number;
    name: string;
    created_at: string;
}

// Use in components
import type { Example } from '@/types/example';
```

## Troubleshooting

### Common Issues

#### Issue: "Vite manifest not found"
**Solution:**
```bash
npm run dev  # Make sure Vite is running
# or
npm run build  # Build assets for production
```

#### Issue: "Class not found"
**Solution:**
```bash
composer dump-autoload
```

#### Issue: "SQLSTATE connection refused"
**Solution:**
- Check MySQL is running
- Verify database credentials in `.env`
- Ensure database exists

#### Issue: "Mix/Vite not updating"
**Solution:**
```bash
# Stop Vite
# Clear cache
php artisan cache:clear
php artisan view:clear
# Restart Vite
npm run dev
```

#### Issue: TypeScript errors
**Solution:**
```bash
npm run types  # Check what's wrong
# Fix the errors, or
# Check tsconfig.json for correct paths
```

#### Issue: "Inertia version mismatch"
**Solution:**
```bash
composer update inertiajs/inertia-laravel
npm update @inertiajs/react
php artisan cache:clear
```

### Performance Issues

#### Slow page loads
- Check for N+1 queries (use eager loading)
- Enable query logging to identify slow queries
- Consider adding database indexes

#### Large bundle size
- Check for duplicate dependencies
- Use dynamic imports for heavy components
- Analyze bundle with Vite rollup visualizer

### Getting Help

1. **Check Laravel logs**: `storage/logs/laravel.log`
2. **Check browser console** for JavaScript errors
3. **Run diagnostics**:
   ```bash
   php artisan about
   npm run types
   npm run lint
   ```

## Best Practices

1. **Always run linters before committing**
2. **Write descriptive commit messages**
3. **Keep components small and focused**
4. **Use TypeScript types properly**
5. **Test in both desktop and mobile views**
6. **Clear cache when configuration changes**
7. **Use Eloquent relationships instead of joins**
8. **Leverage Inertia's built-in features** (forms, routing, etc.)
9. **Follow the style guide** in `docs/STYLE_GUIDE.md`
10. **Document complex logic** with comments

---

**Last Updated**: 2025-11-17
**Version**: 1.0.0
