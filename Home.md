# To-Do List App Wiki

## Overview
The To-Do List app is a full-stack application designed to help users manage their tasks efficiently. Built with **React**, **Django**, **Zustand**, and **Mantine**, it provides a smooth user experience to add, mark, and delete tasks while keeping the user interface clean and responsive.

## Features

- **Add Tasks**: Users can add new tasks to their to-do list.
- **Toggle Completion**: Tasks can be marked as completed or pending.
- **Delete Tasks**: Users can delete tasks they no longer need.
- **Responsive Design**: The app is built with the **Mantine UI** library to ensure a clean and responsive layout.
- **State Management**: Global state management using **Zustand**.
- **Routing**: Easy navigation between views like All Tasks, Pending Tasks, and Completed Tasks using **React Router**.

## Tech Stack

### Frontend

- **React**: A JavaScript library for building user interfaces.
- **Mantine**: A React component library with a clean UI for building fast and responsive interfaces.
- **Zustand**: A small, fast, and scalable state management solution for React.
- **React Router**: A declarative routing library for React to handle navigation within the app.

### Backend

- **Django**: A Python web framework used to create the backend API.
- **Django REST Framework**: A powerful toolkit to build Web APIs in Django.

## Project Structure

The project is divided into **backend** and **frontend** directories.

1. **Backend**: Contains Django app code for handling task data (e.g., creating, updating, deleting tasks).
2. **Frontend**: Contains React code for the user interface, including components, pages, and state management.

### Backend Folder Structure

- `todos/backend/`
  - `manage.py`: Django project entry point.
  - `todos/`: Django app that manages tasks.
  - `tasks/`: Contains models, serializers, and views for task data.
  - `requirements.txt`: Lists the dependencies for the backend.

### Frontend Folder Structure

- `todos/frontend/`
  - `src/`: Contains React components, pages, and features.
  - `components/`: Reusable components like NavBar and TaskCard.
  - `features/`: Contains task-related logic and state management using Zustand.
  - `store/`: Manages global app state using Zustand.
  - `App.jsx`: Main entry point for the React application.
  - `package.json`: Lists dependencies and scripts for frontend.

## Installation Guide

### Backend Setup (Django)

1. Clone the repository:

```bash
git clone [<repository-url>](https://github.com/biniyam-kefyalew/todos.git)
cd todos/backend
```

2. Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

3. Run the Django server:

```bash
python manage.py runserver
```

The backend will be available at `http://127.0.0.1:8000/`.

### Frontend Setup (React)

1. Navigate to the frontend directory:

```bash
cd todos/frontend
```

2. Install the required Node.js dependencies:

```bash
npm install zustand react-router-dom @mantine/core @mantine/hooks
```

3. Start the React development server:

```bash
npm start
```

The frontend will be available at `http://localhost:3000/`.

## Usage

- **Routes**:
  - `/`: Displays all tasks (both completed and pending).
  - `/pending`: Displays only tasks that are still pending.
  - `/completed`: Displays only tasks that have been completed.

- **State Management**: The app uses **Zustand** to manage the global state, including the task list and task operations (add, delete, toggle completion).

## Contribution

1. Fork the repository.
2. Create a new branch for your feature or bugfix (`git checkout -b feature-name`).
3. Commit your changes (`git commit -am 'Add feature'`).
4. Push to your branch (`git push origin feature-name`).
5. Create a new Pull Request.

## License

This project is licensed under the MIT License - see the [[LICENSE]

---

This Wiki entry provides an overview, setup instructions, and usage guidelines for the app, offering users and contributors clear guidance on getting started and understanding the app's structure.