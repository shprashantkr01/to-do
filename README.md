# To-Do List App - Backend API Planning
### TASK-34 | Express.js

---

## What is this?

This is my planning document for the backend of a To-Do List app using Express.js.
I'm not coding it yet — just figuring out what APIs I'll need and how they'll work.

---

## How to Run (once implemented)

1. Make sure you have **Node.js** installed
2. Clone the project
3. Run `npm install` to install all dependencies
4. Run `node index.js` or `npm start` to start the server
5. Server will run on `http://localhost:3000`

dependencies i'll need:
- express
- nodemon (for dev)

---

## Unique ID Strategy

Every task I create will get a unique ID like `task_001`, `task_002` and so on.

I'm just using a counter that goes up by 1 every time a new task is created.
Once a task is deleted, that ID is gone — it won't be reused.

example:
- first task created → `task_001`
- second task created → `task_002`
- if task_001 is deleted and I create a new task → it gets `task_003` (not task_001 again)

---

## Task Structure

each task looks like this:

```json
{
  "id": "task_001",
  "name": "Buy groceries",
  "description": "Milk, eggs, bread",
  "dueTime": "2024-12-01T10:00:00",
  "status": "0"
}
```

### Status Values

| Value | Meaning |
|-------|---------|
| "0"   | Pending (just created, not done yet) |
| "1"   | Completed |
| "-1"  | Incomplete — dueTime has passed |

---

## All 5 API Endpoints

| Route | Method | What it does | Needs Body? |
|-------|--------|--------------|-------------|
| /tasks | POST | Create a new task | Yes |
| /tasks | GET | Get all tasks | No |
| /tasks/:id | GET | Get one task by its ID | No |
| /tasks/:id | PUT | Update a task | Yes |
| /tasks/:id | DELETE | Delete a task | No |

---

## Endpoint Details

---

### 1. Create a Task
**POST /tasks**

send this in the body:
```json
{
  "name": "Buy groceries",
  "description": "Milk and eggs",
  "dueTime": "2024-12-01T10:00:00",
  "status": "0"
}
```

what you get back:
```json
{
  "id": "task_001",
  "name": "Buy groceries",
  "description": "Milk and eggs",
  "dueTime": "2024-12-01T10:00:00",
  "status": "0"
}
```

---

### 2. Get All Tasks
**GET /tasks**

no body needed.

what you get back:
```json
[
  { "id": "task_001", "name": "Buy groceries", "status": "0" },
  { "id": "task_002", "name": "Submit assignment", "status": "1" }
]
```

if no tasks exist, just returns `[]`

---

### 3. Get Task by ID
**GET /tasks/:id**

no body needed. just put the id in the url like `/tasks/task_001`

if found:
```json
{
  "id": "task_001",
  "name": "Buy groceries",
  "description": "Milk and eggs",
  "dueTime": "2024-12-01T10:00:00",
  "status": "0"
}
```

if not found:
```json
{ "error": "Task not found" }
```
(returns 404)

---

### 4. Update a Task
**PUT /tasks/:id**

only send the fields you want to change:
```json
{
  "status": "1"
}
```

if found and updated:
```json
{
  "id": "task_001",
  "name": "Buy groceries",
  "description": "Milk and eggs",
  "dueTime": "2024-12-01T10:00:00",
  "status": "1"
}
```

if not found:
```json
{ "error": "Task not found" }
```
(returns 404)

---

### 5. Delete a Task
**DELETE /tasks/:id**

no body needed. just put the id in the url like `/tasks/task_001`

if deleted:
```json
{ "message": "task_001 deleted successfully" }
```

if not found:
```json
{ "error": "Task not found" }
```
(returns 404)

---

## Optional Features (thinking about adding later)

- filter tasks by status — like `GET /tasks?status=0` to only get pending tasks
- sort tasks by dueTime
- auto update status to "-1" if dueTime has passed

---

## Notes to self

- dont forget to test all routes in Postman before submitting the actual code
- the actual implementation comes in next class, this is just the planning part