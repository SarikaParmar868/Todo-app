
# iTask - Todo Manager React App

This project is a React-based todo manager for quickly adding, editing, deleting, and completing tasks.

## Getting Started

1. Clone the repo
2. Run npm install to install dependencies
3. Run npm start to launch the app in a local development server

## Features

- Add todos with validation (minimum length 4)
- Edit/delete individual todos
- Toggle completion status via checkboxes
- Show/hide finished todos with a toggle checkbox
- Todos are saved in browser localStorage and restored on load
- User-friendly styling with React Icons and utility CSS classes

## Code Overview

- Uses React hooks: useState for managing todos and current input, and useEffect for syncing with localStorage.
- The main App component holds the todo list and the interface for adding and managing todos.
- Todo items are rendered dynamically with map, each with its own edit and delete buttons.
- State updates trigger localStorage sync to keep data persistent.

## How to Use

- Type a task in the input field and click "Save" to add it.
- Click on the edit icon to modify a task.
- Click on the delete icon to remove a task.
- Use the "Show Finished" checkbox to toggle visibility of completed tasks.

## Dependencies

- react
- react-icons
- uuid (for generating unique todo IDs)

Enjoy managing your tasks efficiently with iTask!
