# Backend API Documentation

## `POST /users/register`

Registers a new user and returns an authentication token.

### Request

**Method:** `POST`

**URL:**

```text
http://localhost:4000/users/register
```

**Header:**

```text
Content-Type: application/json
```

**Body:** raw JSON

```json
{
  "fullname": {
    "firstname": "test_firstname",
    "lastname": "test_lastname"
  },
  "email": "test@test.com",
  "password": "test_password"
}
```

### Required data

| Field | Type | Required | Requirements |
|---|---|---:|---|
| `fullname.firstname` | string | Yes | At least 3 characters |
| `fullname.lastname` | string | Yes | At least 3 characters |
| `email` | string | Yes | Must be a valid email address |
| `password` | string | Yes | At least 6 characters |

`fullname` must be an object containing the nested `firstname` and `lastname` fields. The endpoint does not expect `firstname` and `lastname` at the top level.

### Successful response

**Status:** `201 Created`

```json
{
  "token": "<jwt-token>",
  "user": {
    "_id": "<user-id>",
    "fullname": {
      "firstname": "test_firstname",
      "lastname": "test_lastname"
    },
    "email": "test@test.com"
  }
}
```

The password is hashed before storage and is not included in the response.

### Error responses

#### `400 Bad Request`

Returned when validation fails. The response includes an `errors` array describing the invalid fields.

Example:

```json
{
  "errors": [
    {
      "type": "field",
      "msg": "Invalid email address",
      "path": "email",
      "location": "body"
    }
  ]
}
```

Common validation errors include:

- Invalid or missing `email`
- Missing `fullname.firstname`
- `fullname.firstname` shorter than 3 characters
- Missing `fullname.lastname`
- `fullname.lastname` shorter than 3 characters
- Missing `password`
- `password` shorter than 6 characters

#### `500 Internal Server Error`

May occur if the database is unavailable, the email already exists, or another unexpected server error occurs.