# SSD - QuestBooking System Specification

## 1. Purpose

QuestBooking is a web system for quest room management, news publishing, and online booking of time slots.

## 2. Technology Stack

- **Backend:** PHP 8+, MVC structure.
- **Database:** MySQL (PDO).
- **Frontend:** server-side rendering (PHP Views), CSS.
- **Web server:** Apache/Nginx (entry point - `public/index.php`).

## 3. Application Architecture

The system follows the MVC pattern:
- **Model:** database operations (`User`, `Room`, `Booking`, `News`).
- **View:** page templates in `app/views`.
- **Controller:** HTTP request handling, validation, business logic.
- **Core:** routing, base controller, autoload, DB singleton.

Routing is implemented by `Core\App`:
- URL format is `/controller/method/param1/...`.
- If method name is passed in kebab-case, it is converted to camelCase.

## 4. Functional Modules

### 4.1 Authentication Module
- Registration (`/auth/register`).
- Login (`/auth/login`).
- Logout (`/auth/logout`).
- Session variables: `user_id`, `user_name`, `user_email`, `is_admin`.

### 4.2 Quest Catalog Module
- View all quests (`/quest`).
- Filters: category, difficulty, capacity, price range.
- View quests by category (`/quest/category/{category}`).

### 4.3 Booking Module
- Open slot selection page (`/booking/index/{roomId}`).
- Generate available slots based on duration and existing bookings.
- Create booking (`/booking/store`, POST).
- Cancel booking (`/booking/cancel`, POST, 2-hour rule).
- User page "My Bookings" (`/booking/my`).

### 4.4 News Module
- News list (`/news`).
- News details (`/news/show/{id}`).
- News CRUD in admin panel.

### 4.5 Admin Module
- Dashboard with statistics.
- Quest management (CRUD).
- News management (CRUD).
- User management (delete/ban with related bookings).
- Booking management (view/edit/delete).

## 5. Data and Entities

Main database entities:
- **users:** user accounts and admin role.
- **rooms:** quest information (title, category, difficulty, duration, price, capacity).
- **bookings:** link between user and room with date/time interval.
- **news:** content for home page and news section.

Key relations:
- `bookings.user_id -> users.id`
- `bookings.room_id -> rooms.id`

## 6. Implemented Business Rules

- Booking is available only for authenticated users.
- Booking in the past is not allowed.
- For current date, a minimum 2-minute buffer before slot start is required.
- One user cannot create duplicate booking for the same room and date.
- Overlapping time intervals are blocked.
- Cancellation is allowed only when at least 2 hours remain before start.

## 7. Security

- Passwords are hashed with `password_hash(..., PASSWORD_DEFAULT)`.
- Password verification uses `password_verify`.
- CSRF token is used for sensitive POST booking actions.
- Admin route access is controlled via `$_SESSION['is_admin']`.

## 8. Non-Functional Characteristics

- **Reliability:** controller initialization errors are handled on startup.
- **Maintainability:** modular classes and centralized DB access.
- **Performance:** SQL queries are suitable for common filtering and JOIN scenarios.
- **Compatibility:** standard web browser + PHP/MySQL environment.

## 9. Current Limitations

- Part of functionality uses server-side forms instead of full REST API.
- Validation is partially duplicated across controllers and models.
- Not all actions return a unified JSON response format.

## 10. Acceptance Criteria

1. User can complete full flow: registration -> login -> booking -> view/cancel booking.
2. Administrator has access to all admin panel sections.
3. Conflicting time slots are not allowed during booking creation.
4. API documentation (`openapi.yaml`) describes at least 2 working endpoints.

## 11. Module Interaction Diagram

```
User -> Controller -> Model -> MySQL
                    |
                    -> View (HTML)
```
