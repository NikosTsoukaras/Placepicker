# Placepicker

A React application for managing personal collections of places to visit. Users can select, view, and manage their desired places with a seamless interface.

## About this project

I built this app while learning React through the Udemy course:  
**"Dive in and learn React.js from scratch! Learn React, Hooks, Redux, React Router, Next.js, Best Practices and way more!"**  
by *Maximilian Schwarzmüller*.

The backend functionality was provided as part of the course, allowing me to focus on mastering React concepts, hooks, state management, and best practices.

## Features

- View available places and select favorites
- Manage a personal list of places to visit
- Delete places with a confirmation dialog
- Real-time updates with a progress bar
- Error handling

## Project Structure
```
.
├── index.html
├── package.json
├── backend
│   
└── src
    ├── App.jsx
    ├── main.jsx
    ├── components
    │   ├── AvailablePlaces.jsx
    │   ├── DeleteConfirmation.jsx
    │   ├── Error.jsx
    │   ├── Modal.jsx
    │   ├── Places.jsx
    │   └── ProgressBar.jsx
    ├── hooks
    │   └── useFetch.js
    ├── http.js
    └── assets
        └── logo.png
```


## Getting Started

1. **Install dependencies on core project folder:**
    ```bash
    npm install
    ```

2. **Start the development server:**
    ```bash
    npm run dev
    ```
3. **Install dependencies on backend project folder:**
    ```bash
    npm install
    ```

4. **Run the backend server:**
    ```bash
    node app
    ```

5. Open your browser and navigate to http://localhost:5173 to view the app.

