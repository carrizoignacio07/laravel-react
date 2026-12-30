# Laravel + React Starter

A full-stack starter application built with Laravel 13, React 19, and Inertia.js. The frontend is powered by Vite and Tailwind CSS 4, with Laravel handling the application backend.

## Technologies

- PHP 8.3+
- Laravel 13
- Inertia.js 3
- React 19 and TypeScript
- Tailwind CSS 4
- Vite Plus
- Laravel Fortify for authentication
- Pest for testing

## Requirements

- PHP 8.3 or later
- Composer
- Node.js and npm
- A database supported by Laravel

## Installation

Install PHP dependencies and frontend packages, create the environment file, generate the application key, run migrations, and build the frontend:

```bash
composer run setup
```

If you prefer to configure the project manually:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
```

On Windows, copy `.env.example` to `.env` manually if the `cp` command is unavailable.

## Development

Start the Laravel development environment:

```bash
composer run dev
```

## Quality checks and tests

```bash
composer run lint
composer run lint:check
composer run types:check
composer run test
composer run ci:check
```

## Application routes

- `/`: welcome page
- `/dashboard`: authenticated and verified users
- Additional account settings routes are registered in `routes/settings.php`.