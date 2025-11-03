## 📘 API Documentation

### Authentication
All requests require an API key.

### Endpoints

#### POST /api/v1/signup
Register user.

**Parameters**
| Name | Type | Description |
|------|------|--------------|
| page | int | Page number (default: 1) |

**Response**
```json
{
  "id": 1,
  "name": "John Doe"
}


#### GET /api/v1/todos
Get all todos.

#### POST /api/v1/todos
Create a new todo.

#### GET /api/v1/todos/{id}
Get specific todo.

#### PUT /api/v1/todos/{id}
Update existing todo.

#### DELETE /api/v1/todos/{id}
Delete todo.


#### POST/api/v1/todos/{id}/pomodoros
Create a new pomodoro.



