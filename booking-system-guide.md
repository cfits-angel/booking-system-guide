# Booking System - Step-by-Step Guide

> A small booking system with schedule selection, approval flow, and Admin/Customer sides.
> Tech stack: **Laravel + Sanctum + Eloquent**

---

## Table of Contents

1. [Database Structure](#1-database-structure)
2. [API Endpoints Cheat Sheet](#2-api-endpoints-cheat-sheet)
3. [Instructions & Rules](#3-instructions--rules)

---

## 1. Database Structure

### ERD Overview

```
users
  ├── id
  ├── name
  ├── email
  ├── password
  ├── role (enum: admin, customer)
  ├── soft_deletes
  └── timestamps

services
  ├── id
  ├── name
  ├── description
  ├── duration_minutes
  ├── price
  ├── is_active (boolean)
  ├── soft_deletes
  └── timestamps

schedules
  ├── id
  ├── service_id (FK → services)
  ├── date
  ├── start_time
  ├── end_time
  ├── max_slots
  ├── booked_slots
  ├── soft_deletes
  └── timestamps

bookings
  ├── id
  ├── user_id (FK → users)
  ├── schedule_id (FK → schedules)
  ├── status (enum: pending, approved, rejected, cancelled)
  ├── notes (nullable)
  ├── approved_by (FK → users, nullable)
  ├── approved_at (nullable)
  ├── soft_deletes
  └── timestamps
```

> **Important:** All tables must use `softDeletes()` in migrations and `SoftDeletes` trait in models. Never permanently delete records. Use `$table->softDeletes();` in every migration and `use SoftDeletes;` in every model.

---

## 2. API Endpoints Cheat Sheet

### Auth
| Method | Endpoint       | Description       | Auth |
|--------|----------------|-------------------|------|
| POST   | `/api/register`| Register customer | No   |
| POST   | `/api/login`   | Login             | No   |
| POST   | `/api/logout`  | Logout            | Yes  |
| GET    | `/api/me`      | Current user info | Yes  |

### Services
| Method | Endpoint               | Description            | Auth  |
|--------|------------------------|------------------------|-------|
| GET    | `/api/services`        | List services          | Yes   |
| GET    | `/api/services/{id}`   | View service           | Yes   |
| POST   | `/api/services`        | Create service         | Admin |
| PUT    | `/api/services/{id}`   | Update service         | Admin |
| DELETE | `/api/services/{id}`   | Soft delete service    | Admin |

### Schedules
| Method | Endpoint                  | Description            | Auth  |
|--------|---------------------------|------------------------|-------|
| GET    | `/api/schedules`          | List available         | Yes   |
| POST   | `/api/schedules`          | Create schedule        | Admin |
| DELETE | `/api/schedules/{id}`     | Soft delete schedule   | Admin |

### Bookings
| Method | Endpoint                          | Description       | Auth     |
|--------|-----------------------------------|-------------------|----------|
| GET    | `/api/bookings`                   | List bookings     | Yes      |
| POST   | `/api/bookings`                   | Create booking    | Customer |
| GET    | `/api/bookings/{id}`              | View booking      | Yes      |
| PATCH  | `/api/bookings/{id}/cancel`       | Cancel booking    | Customer |
| PATCH  | `/api/bookings/{id}/status`       | Approve/Reject    | Admin    |

### Admin
| Method | Endpoint               | Description     | Auth  |
|--------|------------------------|-----------------|-------|
| GET    | `/api/admin/dashboard` | Dashboard stats | Admin |

> **Note:** All DELETE endpoints perform a **soft delete** (`->delete()` with `SoftDeletes` trait). Records are never permanently removed from the database.

---

## 3. Instructions & Rules

### System Flow

```
Customer Register/Login
        │
        ▼
  Browse Services ──→ View Available Schedules
                              │
                              ▼
                      Create Booking (status: pending)
                              │
                              ▼
                  Admin Reviews Booking ──→ Approve or Reject (PATCH)
                              │
                              ▼
                    Customer sees updated status
                    (can also cancel if still pending/approved)
```

### Authentication (Sanctum)

- Use **Laravel Sanctum** for token-based authentication.
- On register or login, the user receives a token. Send it on every request via the `Authorization: Bearer {token}` header.
- There are **register**, **login**, **logout**, and **me** (current user info) endpoints.
- Only two roles: `admin` and `customer`.

### Admin & Customer Side

- Create an **AdminMiddleware** that checks if the user's role is `admin`. If not, return `403 Forbidden`.
- **Customer** can:
  - Browse services
  - View available schedules
  - Create a booking
  - View own bookings
  - Cancel own booking
- **Admin** can:
  - Everything a customer can do
  - Full CRUD on services (soft delete only)
  - Create / soft delete schedules
  - Approve or reject bookings
  - View all bookings
  - View dashboard stats

### Approval Flow

- When a customer creates a booking, the default status is **`pending`**.
- Only an admin can approve or reject using **PATCH** `/api/bookings/{id}/status`.
- When **rejected**, decrement `booked_slots` on the schedule so the slot becomes available again.
- When **cancelled** by the customer (only if still pending or approved), also decrement `booked_slots`.
- A booking can only be approved/rejected if its current status is `pending`.

### Soft Deletes

- **Never permanently delete records.** All models must use the `SoftDeletes` trait.
- In migrations, add `$table->softDeletes();` to every table.
- In models, add `use Illuminate\Database\Eloquent\SoftDeletes;` and `use SoftDeletes;` inside the class.
- When calling `->delete()` on a model with `SoftDeletes`, Laravel will automatically set the `deleted_at` column instead of removing the row.
- Soft-deleted records are automatically excluded from normal queries. Use `->withTrashed()` if you need to include them, or `->onlyTrashed()` to fetch only deleted records.

### REST Standards

- Use proper **HTTP verbs**:
  - `GET` → fetch / read data
  - `POST` → create a new resource
  - `PUT/PATCH` → update an existing resource
  - `DELETE` → soft delete a resource
- Use proper **status codes**:
  - `200 OK` → successful GET, PUT, PATCH, DELETE
  - `201 Created` → successful POST that created a new resource
  - `400 Bad Request` → invalid request (e.g. schedule is fully booked, booking cannot be cancelled)
  - `401 Unauthorized` → missing token or invalid credentials
  - `403 Forbidden` → valid token but no permission (e.g. customer trying an admin route)
  - `404 Not Found` → resource not found
  - `422 Validation Error` → failed validation (automatic when using Laravel Form Requests)

### Pagination

- Use `->paginate(10)` on all list endpoints (services, schedules, bookings).
- Example: `Service::where('is_active', true)->paginate(10);`
- Laravel automatically returns `current_page`, `last_page`, `per_page`, `total`, and `data` in the response.

### Form Requests (Validation)

- **Do not** validate inside controllers. Create a separate **Form Request** class for each action:
  - `RegisterRequest` → name, email, password (confirmed)
  - `LoginRequest` → email, password
  - `StoreBookingRequest` → schedule_id (must exist in schedules table), notes (optional)
  - `UpdateBookingStatusRequest` → status (in: approved, rejected), authorize admin only
  - `StoreServiceRequest` → name, duration_minutes, price, authorize admin only
  - `UpdateServiceRequest` → same fields but use `sometimes` (for partial updates), authorize admin only
  - `StoreScheduleRequest` → service_id, date, start_time, end_time, max_slots, authorize admin only
- In the `authorize()` method of each Form Request, check if the user has permission (e.g. `return $this->user()->isAdmin();`).

### Eloquent (Models & Relationships)

- Use **Eloquent ORM** only. No raw queries.
- All models must use the `SoftDeletes` trait.
- Required relationships:
  - `User` **hasMany** `Booking`
  - `Service` **hasMany** `Schedule`
  - `Schedule` **belongsTo** `Service`
  - `Schedule` **hasMany** `Booking`
  - `Booking` **belongsTo** `User`
  - `Booking` **belongsTo** `Schedule`
  - `Booking` **belongsTo** `User` (as `approver`, via `approved_by` foreign key)
- Use `$fillable` for mass assignment protection.
- Use `casts()` for proper type casting (e.g. `date`, `boolean`, `decimal:2`).
- Use eager loading (`with()`) to avoid the N+1 query problem.
  - Example: `Booking::with(['user', 'schedule.service'])->paginate(10);`
