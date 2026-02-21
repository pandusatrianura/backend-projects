# 📝 Task Tracker CLI

A simple Command Line Interface (CLI) application to track and manage your tasks efficiently. This project focuses on core programming skills like filesystem interaction, handling user input, and building functional CLI tools without external dependencies.

## 🚀 Features

- **CRUD Operations**: Add, update, and delete tasks.
- **Status Management**: Mark tasks as `todo`, `in-progress`, or `done`.
- **Filtering**: List tasks by their current status.
- **Persistence**: All data is stored locally in a JSON file.

## 📋 Requirements

The application runs from the command line and accepts positional arguments.

### Constraints
- **No External Libraries**: Built using only native modules.
- **Data Storage**: Uses a `tasks.json` file in the current directory (auto-created if missing).
- **Error Handling**: Graceful handling of edge cases and invalid inputs.

## 💻 Usage

### Basic Commands

```bash
# Adding a new task
task-cli add "Buy groceries" 
# Output: Task added successfully (ID: 1)

# Updating and deleting tasks
task-cli update 1 "Buy groceries and cook dinner"
task-cli delete 1

# Marking a task as in progress or done
task-cli mark-in-progress 1
task-cli mark-done 1
```

### Listing Tasks

```bash
# Listing all tasks
task-cli list

# Listing tasks by status
task-cli list done
task-cli list todo
task-cli list in-progress
```

## 🛠 Task Properties

Each task object contains the following fields:

| Property | Description |
| :--- | :--- |
| `id` | A unique identifier for the task |
| `description` | A short description of the task |
| `status` | `todo`, `in-progress`, or `done` |
| `createdAt` | Timestamp when the task was created |
| `updatedAt` | Timestamp when the task was last updated |

---
*This project is part of a programming roadmap to practice filesystem operations and CLI design.*