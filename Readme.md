# Booking Deployment

## Clone Repository

```bash
git clone https://github.com/Harsha975/booking-deployment.git
```

## Setup Guide

### Step 1: Register

**Endpoint:** `POST http://localhost:8081/register`

**Request Body:**
```json
{
    "username": "admin",
    "password": "admin@123q",
    "email": "admin@gmail.com"
}
```

---

### Step 2: Login

**Endpoint:** `POST http://localhost:8081/login`

**Request Body:**
```json
{
    "username": "admin",
    "password": "admin@123q"
}
```

**Note:** Get the Bearer token from the login response. You can use this token for authentication in the following steps, or simply use your username and password.

---

### Step 3: Create Event

**Endpoint:** `POST http://localhost:8081/api/events/createEvent`

**Authentication:** Required (Bearer Token or credentials)

**Request Body:**
```json
{
    "movieName": "Harry Potter",
    "start_time": "2026-01-16T10:30:00",
    "end_time": "2026-01-16T11:30:00",
    "city": "Banglore"
}
```

---

### Step 4: Generate Seats

**Endpoint:** `POST http://localhost:8081/api/events/1/seats/createSeats`

**Authentication:** Required (Bearer Token or credentials)

**Request Body:**
```json
[
    {
        "seatId": 1,
        "eventId": 1,
        "status": "OPEN"
    },
    {
        "seatId": 2,
        "eventId": 1,
        "status": "OPEN"
    },
    {
        "seatId": 3,
        "eventId": 1,
        "status": "OPEN"
    }
]
```

---

### Step 5: Book Seats

**Endpoint:** `POST http://localhost:8081/api/bookings`

**Authentication:** Required (Bearer Token or credentials)

**Request Body:**
```json
{
    "eventId": 1,
    "seatIds": [1, 2, 3],
    "userId": 1
}
```

---

## Notes

- Replace event IDs and seat IDs with actual values from your system
- Ensure the server is running on `localhost:8081`
- Use the Bearer token obtained from login step for authenticated requests
