# Task Manager Application

A full-stack task management application built with React.js frontend and Laravel backend.

## Features

- **User Authentication**: Register and login functionality
- **Task Management**: Create, read, update, and delete tasks
- **Task Status**: Track tasks with pending, in progress, and completed statuses
- **Due Dates**: Set and track task due dates
- **Responsive Design**: Modern UI that works on desktop and mobile
- **Real-time Updates**: Immediate feedback for all CRUD operations

## Tech Stack

### Backend
- **Laravel 12** - PHP framework
- **Laravel Sanctum** - API authentication
- **SQLite** - Database (can be configured for MySQL/PostgreSQL)
- **RESTful API** - Clean API endpoints

### Frontend
- **React 18** - JavaScript library
- **TypeScript** - Type safety
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **CSS3** - Modern styling with gradients and animations

## Prerequisites

- PHP 8.1 or higher
- Composer
- Node.js 16 or higher
- npm or yarn

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/Co-bie/task-manager.git
cd task-manager
```

### 2. Backend Setup

Navigate to the backend directory:
```bash
cd backend
```

Install PHP dependencies:
```bash
composer install
```

Copy environment file:
```bash
cp .env.example .env
```

Generate application key:
```bash
php artisan key:generate
```

Run database migrations:
```bash
php artisan migrate
```

Start the Laravel development server:
```bash
php artisan serve
```

The backend will be available at `http://localhost:8000`

### 3. Frontend Setup

Navigate to the frontend directory:
```bash
cd ../frontend
```

Install Node.js dependencies:
```bash
npm install
```

Start the React development server:
```bash
npm start
```

The frontend will be available at `http://localhost:3000`

## Usage

1. **Register**: Create a new account at `http://localhost:3000/register`
2. **Login**: Sign in with your credentials at `http://localhost:3000/login`
3. **Dashboard**: Manage your tasks at `http://localhost:3000/dashboard`

### Task Management

- **Create Tasks**: Click "Add New Task" to create a new task
- **Edit Tasks**: Click the "Edit" button on any task card
- **Delete Tasks**: Click the "Delete" button to remove a task
- **Status Tracking**: Change task status between Pending, In Progress, and Completed
- **Due Dates**: Set optional due dates for tasks

## API Endpoints

### Authentication
- `POST /api/register` - User registration
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/user` - Get current user

### Tasks
- `GET /api/tasks` - Get all tasks for authenticated user
- `POST /api/tasks` - Create a new task
- `GET /api/tasks/{id}` - Get a specific task
- `PUT /api/tasks/{id}` - Update a task
- `DELETE /api/tasks/{id}` - Delete a task

## Database Configuration

The application is configured to use SQLite by default. To use MySQL:

1. Update the `.env` file in the backend directory:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=task_manager
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

2. Create the database:
```sql
CREATE DATABASE task_manager;
```

3. Run migrations:
```bash
php artisan migrate:fresh
```

## Project Structure

```
task-manager/
├── backend/                 # Laravel API
│   ├── app/
│   │   ├── Http/Controllers/Api/
│   │   │   ├── AuthController.php
│   │   │   └── TaskController.php
│   │   └── Models/
│   │       ├── User.php
│   │       └── Task.php
│   ├── database/migrations/
│   ├── routes/api.php
│   └── config/
├── frontend/               # React Application
│   ├── src/
│   │   ├── components/
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   └── PrivateRoute.tsx
│   │   ├── contexts/
│   │   │   └── AuthContext.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   └── App.tsx
│   └── package.json
└── README.md
```

## Development

### Backend Development
- The Laravel API is located in the `backend/` directory
- API routes are defined in `routes/api.php`
- Controllers handle business logic
- Models define database relationships

### Frontend Development
- The React app is located in the `frontend/` directory
- Components are in `src/components/`
- API service is in `src/services/api.ts`
- Authentication context is in `src/contexts/AuthContext.tsx`

## Troubleshooting

### Common Issues

1. **CORS Errors**: Ensure the Laravel backend is running on port 8000
2. **Database Connection**: Check your database configuration in `.env`
3. **Authentication**: Clear browser storage if experiencing login issues

### Reset Database
```bash
cd backend
php artisan migrate:fresh
```

### Clear Cache
```bash
cd backend
php artisan cache:clear
php artisan config:clear
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE). 
