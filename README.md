# MERN Stack Todo App

A full-stack todo application built with MongoDB, Express, React, and Node.js.

## Features

- Create, read, update, and delete todos
- Mark todos as complete/incomplete
- Edit todo title and description
- Responsive design
- Real-time updates

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

## Installation

### Backend Setup

1. Navigate to backend directory:
bash
cd app/backend


2. Install dependencies:
bash
npm install


3. Configure environment variables in `.env`:

PORT=5000
MONGO_URI=mongodb://localhost:27017/todoapp


4. Start the server:
bash
npm start


For development with auto-reload:
bash
npm run dev


### Frontend Setup

1. Navigate to frontend directory:
bash
cd app/frontend


2. Install dependencies:
bash
npm install


3. Start the development server:
bash
npm start


The app will open at `http://localhost:3000`

## Project Structure


app/
├── backend/
│   ├── models/
│   │   └── Todo.js
│   ├── routes/
│   │   └── todos.js
│   ├── server.js
│   ├── package.json
│   └── .env
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── TodoForm.js
    │   │   ├── TodoForm.css
    │   │   ├── TodoList.js
    │   │   ├── TodoList.css
    │   │   ├── TodoItem.js
    │   │   └── TodoItem.css
    │   ├── App.js
    │   ├── App.css
    │   ├── index.js
    │   └── index.css
    └── package.json


## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PATCH /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo

## Technologies Used

### Backend
- Express.js - Web framework
- MongoDB - Database
- Mongoose - ODM
- CORS - Cross-origin resource sharing
- dotenv - Environment variables

### Frontend
- React - UI library
- Axios - HTTP client
- CSS3 - Styling

## License

MIT