# Study Tracker Backend

A Node.js backend application for tracking study tasks and managing user authentication.

## Features

- User authentication (register/login)
- JWT-based authorization
- CRUD operations for study tasks
- MongoDB integration

## Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file with the following variables:
   ```
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   ```
4. Run the development server:
   ```bash
   npm run dev
   ```

## API Endpoints

### Authentication
- POST `/api/auth/register` - Register a new user
- POST `/api/auth/login` - Login user

### Tasks (Protected Routes)
- GET `/api/tasks` - Get all tasks
- POST `/api/tasks` - Create a new task
- PUT `/api/tasks/:id` - Update a task
- DELETE `/api/tasks/:id` - Delete a task

## Technologies Used

- Node.js
- Express.js
- MongoDB
- JWT Authentication
- bcryptjs
- cors