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
