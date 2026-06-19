# Inventory System API v1

Base URL: `http://localhost:8000/api/v1`

## Auth

### POST /register
Body:
- `name`
- `email`
- `password`
- `password_confirmation`

Response: `201 Created`
```json
{
  "status": "success",
  "data": {
    "user": ..., 
    "token": ...
  },
  "message": "User registered"
}
```

### POST /login
Body:
- `email`
- `password`

Response:
```json
{
  "status": "success",
  "data": {
    "user": ..., 
    "token": ...
  },
  "message": "User logged in"
}
```

## Categories

### GET /categories
List semua kategori.

### POST /categories
Body:
- `name`

### GET /categories/{id}
Ambil detail kategori.

### PUT /categories/{id}
Body:
- `name`

### DELETE /categories/{id}
Admin only.

## Items

### GET /items
List semua item.

### POST /items
Body:
- `name`
- `quantity`
- `price`
- `category_id`

### GET /items/{id}
Ambil detail item.

### PUT /items/{id}
Body:
- `name`
- `quantity`
- `price`
- `category_id`

### DELETE /items/{id}
Admin only.


### GET /items?category_id={id}
Description: Filter items by category, optional.