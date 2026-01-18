# Productivity Management Dashboard API

Backend API for a productivity management dashboard built with Node.js, Express, and MongoDB.

## Features

- **User Authentication**: Register, Login, JWT-based auth.
- **Task Management**: CRUD operations for tasks with priorities, status, deadlines, and tags.
- **Advanced Querying**: Filter tasks by status, priority, and search by keyword.
- **Productivity Dashboard**: Aggregated statistics including completion rates and overdue counts.
- **Automated Overdue Checker**: Background cron job (runs hourly) to mark tasks as 'Overdue' if the deadline has passed.

## prerequisites

- Node.js (v14+)
- MongoDB (running locally or cloud)

## Setup

1.  **Install Dependencies**
    ```bash
    npm install
    ```

2.  **Environment Configuration**
    Create a `.env` file in the root directory (already created):
    ```env
    PORT=5000
    MONGO_URI=mongodb://localhost:27017/productivity-dashboard
    JWT_SECRET=your_jwt_secret
    NODE_ENV=development
    ```

3.  **Run the Server**
    ```bash
    # Development mode (nodemon)
    npm run dev

    # Production mode
    npm start
    ```

## API Endpoints

### Auth
- `POST /api/users` - Register a user
- `POST /api/users/login` - Login user
- `GET /api/users/me` - Get current user info (Protected)

### Tasks
- `GET /api/tasks` - Get all tasks (Supports queries: `?status=Pending`, `?priority=High`, `?keyword=search`)
- `POST /api/tasks` - Create a task
- `GET /api/tasks/:id` - Get a single task
- `PUT /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task

### Dashboard
- `GET /api/dashboard/stats` - Get productivity statistics (Protected)

## Project Structure
- `src/app.js` - App entry point
- `src/controllers` - Route logic
- `src/models` - Mongoose schemas
- `src/routes` - API routes
- `src/middleware` - Auth and error handling
- `src/jobs` - Cron jobs