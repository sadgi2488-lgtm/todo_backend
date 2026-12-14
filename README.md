# To-do API Server

A REST API for managing tasks, built with Node.js, Express, and MongoDB/Mongoose.

## Features

- Create, read, update, and delete tasks
- Filter tasks by completion status
- Automatic task timestamps
- MongoDB data persistence
- JSON request and response bodies
- Centralized server error handling

## Task fields

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `title` | String | Yes | - | Task title, trimmed, with a maximum length of 100 characters |
| `description` | String | No | - | Additional task details |
| `isCompleted` | Boolean | No | `false` | Whether the task is complete |
| `dueDate` | Date | No | - | Optional due date |

MongoDB automatically adds `_id`, `createdAt`, and `updatedAt` fields.

## Requirements

- Node.js
- npm
- MongoDB database

## Installation

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/todo
   PORT=5007
   ```

   `MONGO_URI` is required. `PORT` is optional for the current server implementation, which defaults to `5007`.

## Running the server

Start normally:

```bash
npm start
```

Start with automatic restarts during development:

```bash
npm run dev
```

The server is available at `http://localhost:5007` by default.

## API

### Health check

```http
GET /
```

Response:

```text
API is running........
```

### Create a task

```http
POST /api/tasks
Content-Type: application/json

{
  "title": "Complete the project",
  "description": "Review and submit the final changes",
  "isCompleted": false,
  "dueDate": "2026-12-20"
}
```

Returns `201 Created` with the new task.

### Get all tasks

```http
GET /api/tasks
```

Filter by completion status:

```http
GET /api/tasks?completed=true
GET /api/tasks?completed=false
```

### Get a task

```http
GET /api/tasks/:id
```

Returns `404 Not Found` when the task does not exist.

### Update a task

```http
PUT /api/tasks/:id
Content-Type: application/json

{
  "title": "Updated task title",
  "isCompleted": true
}
```

Only the fields included in the request body need to be supplied. Validation is applied by Mongoose.

### Delete a task

```http
DELETE /api/tasks/:id
```

Successful response:

```json
{
  "message": "Task deleted successfully"
}
```

## Error responses

Missing tasks return `404` with a JSON message:

```json
{
  "message": "Task not found"
}
```

Unhandled server errors return `500` with:

```json
{
  "message": "Internal server error"
}
```