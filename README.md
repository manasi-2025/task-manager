# Task Manager API

A task management application built using **PHP, Laravel 12 and MySQL**.

This project provides REST APIs for user authentication, task management, role-based access control and database optimization.

## Technologies Used

- PHP 8.2
- Laravel 12
- MySQL
- Laravel Sanctum (API authentication)
- Eloquent ORM
- Git and GitHub

## Implemented Tasks

### Task 1 – Task Management API
- Create, retrieve, update and delete tasks.
- Filter tasks by status.
- Paginate task records.
- Store task title, description, status, priority, due date and owner.

### Task 2 – Authentication and Authorization
- User registration and login.
- Secure password hashing.
- Laravel Sanctum token authentication.
- Protected API endpoints.
- User and admin roles.
- Users can access only their own tasks.
- Admins can access all users' tasks.
- Logout and token expiry configuration.

### Task 3 – Database Design and Optimization
- Users, roles and tasks tables.
- Foreign key relationships and database constraints.
- Indexing for task filtering and due-date queries.
- SQL query optimization using EXPLAIN.

### EXPLAIN Output Screenshot

![Task 3 EXPLAIN Output](public/images/task3-explain.png)





## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/manasi-2025/task-manager.git
   cd task-manager
   ```

2. Install dependencies:
   ```bash
   composer install
   ```

3. Create the environment file:
   ```bash
   cp .env.example .env
   ```

4. Generate the application key:
   ```bash
   php artisan key:generate
   ```

5. Create a MySQL database named `task_manager` and update the database credentials in `.env`.

6. Run migrations and seed roles:
   ```bash
   php artisan migrate
   php artisan db:seed --class=RoleSeeder
   ```

7. Start the Laravel development server:
   ```bash
   php artisan serve
   ```

## API Endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/api/register` | Register user | No |
| POST | `/api/login` | Login user | No |
| POST | `/api/logout` | Logout user | Yes |
| GET | `/api/tasks` | Retrieve tasks | Yes |
| POST | `/api/tasks` | Create task | Yes |
| PUT | `/api/tasks/{id}` | Update task | Yes |
| DELETE | `/api/tasks/{id}` | Delete task | Yes |

Protected endpoints require a Laravel Sanctum bearer token.

## Notes

- Users can manage only their own tasks.
- Admins can access and manage all users' tasks.
- Task listing supports status filtering and pagination.
- API validation and authorization are handled by Laravel.

## Optional Tasks

Optional tasks involving Docker, cloud deployment and AI integration were not implemented.




<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework. You can also check out [Laravel Learn](https://laravel.com/learn), where you will be guided through building a modern Laravel application.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com)**
- **[Tighten Co.](https://tighten.co)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Redberry](https://redberry.international/laravel-development)**
- **[Active Logic](https://activelogic.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
