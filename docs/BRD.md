# BRD - QuestBooking Project Requirements

## 1. Project Overview

**Project name:** QuestBooking  
**System type:** web application for quest room browsing and online booking  
**Document version:** 1.0  
**Date:** 10.05.2026

## 2. Problem Statement

Quest room operators need one system that:
- shows available quests in one place;
- allows customers to book time slots on their own;
- reduces manual administration through calls and messengers;
- gives the administrator tools to manage content and bookings.

## 3. Business Goals

- Increase the number of completed bookings through the online channel.
- Reduce booking conflicts (overlapping time slots).
- Speed up quest and news updates without developer involvement.
- Improve customer convenience (registration, login, personal bookings).

## 4. Stakeholders

- **Business owner:** receives revenue from sold time slots.
- **Administrator:** maintains quests, news, bookings, and users.
- **Customer:** browses quests, registers, books, and manages own bookings.
- **Support team:** maintains availability and updates.

## 5. Project Scope

### Included in current version
- User registration, login, and logout.
- Quest list browsing with filters (category, difficulty, capacity, price).
- Quest details page.
- Creating a booking for an available slot.
- Viewing personal bookings and cancellation (with time rules).
- Admin panel: management of quests, news, users, and bookings.
- News browsing.

### Not included
- Online payments.
- SMS/email notifications.
- Mobile application.
- CRM/ERP integrations.

## 6. Core Requirements

1. The system must allow a customer to create an account and log in.
2. The system must display a filterable quest catalog.
3. The system must show available time slots based on existing bookings.
4. The system must prevent overlapping bookings for the same quest and date.
5. The system must provide a "My Bookings" page for customers.
6. The system must allow cancellation no later than 2 hours before start time.
7. The system must support an administrator role with create/edit/delete operations.
8. The system must store data in a relational database.

## 7. Non-Functional Requirements

- **Availability:** system should be available 24/7 except maintenance windows.
- **Performance:** key pages should load without noticeable delays.
- **Security:** passwords must be hashed; POST operations should use CSRF protection.
- **Scalability:** should support adding new quests and growing booking volume.
- **Maintainability:** modular MVC code structure.

## 8. Success Criteria

- At least 90% of bookings are created without manual admin intervention.
- Zero confirmed time conflicts for one quest on one date.
- Admin can independently create/edit/delete quests and news.
- User can complete full flow: register, log in, book, and cancel booking.

## 9. Assumptions and Risks

### Assumptions
- Stable access to MySQL is available.
- Administrator account exists with role `is_admin = 1`.

### Risks
- Invalid user input in forms.
- Server time mismatch can affect slot availability logic.
- Manual database changes without migrations can break compatibility.

## 10. Constraints

- The system is based on server-side PHP rendering (no SPA).
- Main interface is web only, with no separate mobile client.
- Current API covers only selected scenarios (mostly HTML form flows).

## 11. Expected Business Outcome

After deployment, the administrator gets a practical tool for daily quest and booking management, and customers get a clear online service to choose and book quest rooms without phone calls or manual confirmation.
