## Users

```
POST /api/session - login
DELETE /api/session - logout
POST /api/users - signup
```

## Spots

```
GET /api/spots - view all spots (also serialize the reviews)
GET /api/spots/:id - gets a specific spot (also serialize booking dates)
```

## Bookings

```
GET /api/bookings - to get current user's bookings
POST /api/bookings
DELETE /api/bookings/:id (optional)
```