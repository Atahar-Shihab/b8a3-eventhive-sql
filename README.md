# EventHive - Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform. It manages users, events, and ticket bookings, and helps answer practical questions such as which events have never been booked, which tech events still have open seats, and how much revenue popular events have made.

This project shows relational database design using primary keys, foreign keys, constraints, and four SQL queries covering joins, `NOT EXISTS`, filtering, and grouping.

## Design Considerations
- The database uses three tables: `users`, `events`, and `bookings`.
- A user can book the same event more than once, and an event can have many attendees. Attendance is a many-to-many (M:N) relationship handled through the `bookings` table.
- Both `attendee` and `organizer` roles can book tickets, but an organizer can only book tickets for events created by another organizer.
- User roles and booking statuses use `CHECK` constraints instead of `ENUM` types so allowed values are easy to update later.
- Passwords are stored as hashes, never in plain text.
- Different events can have the same title, so event `title` is not unique.
- Available seats always stay between `0` and `total_seats`. A new event starts with `available_seats` equal to `total_seats`.
- A confirmed booking reduces `available_seats`, and cancelling a booking puts those seats back while keeping the record in booking history.
- `bookings.total_price` stores the booking total at the time of booking (`tickets_booked * price`), so future ticket price changes do not affect past bookings.
- Every table has an auto-generated primary key `id` along with `created_at` and `updated_at` timestamps. `updated_at` is refreshed whenever a row is updated.

## Database Tables

### users
Stores account details for all attendees and organizers.

Attributes:
- `id`: `INT`, Primary Key, auto-generated, required
- `name`: `VARCHAR(100)`, required
- `email`: `VARCHAR(255)`, unique, required
- `password`: `VARCHAR(255)`, required (stored as a hash)
- `role`: `VARCHAR(20)`, required, default `'attendee'`, allowed values: `'attendee'` or `'organizer'`
- `created_at`: `TIMESTAMPTZ`, required, default `CURRENT_TIMESTAMP`
- `updated_at`: `TIMESTAMPTZ`, required, default `CURRENT_TIMESTAMP`

### events
Stores information about each event created by an organizer.

Attributes:
- `id`: `INT`, Primary Key, auto-generated, required
- `title`: `VARCHAR(200)`, required (not unique)
- `description`: `TEXT`, required
- `category`: `VARCHAR(100)`, required
- `date`: `TIMESTAMPTZ`, required (event start date and time)
- `location`: `VARCHAR(200)`, required
- `total_seats`: `INT`, required, must be greater than `0`
- `available_seats`: `INT`, required, must be between `0` and `total_seats`
- `price`: `NUMERIC(10, 2)`, required, `0` or greater (two decimal places)
- `organizer_id`: `INT`, Foreign Key referencing `users(id)`, required
- `created_at`: `TIMESTAMPTZ`, required, default `CURRENT_TIMESTAMP`
- `updated_at`: `TIMESTAMPTZ`, required, default `CURRENT_TIMESTAMP`

### bookings
Stores ticket bookings made by users for events.

Attributes:
- `id`: `INT`, Primary Key, auto-generated, required
- `event_id`: `INT`, Foreign Key referencing `events(id)`, required
- `attendee_id`: `INT`, Foreign Key referencing `users(id)`, required
- `tickets_booked`: `INT`, required, must be `1` or greater
- `total_price`: `NUMERIC(10, 2)`, required, `0` or greater (stored at booking time)
- `status`: `VARCHAR(20)`, required, default `'confirmed'`, allowed values: `'confirmed'` or `'cancelled'`
- `created_at`: `TIMESTAMPTZ`, required, default `CURRENT_TIMESTAMP`
- `updated_at`: `TIMESTAMPTZ`, required, default `CURRENT_TIMESTAMP`

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User -> Events | 1:N | N:1 | An organizer can create zero or more events. Each event belongs to one organizer. |
| User -> Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event -> Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users <-> Events | M:N | M:N | A user can attend many events and an event can have many attendees. This works through the `bookings` table. |

## ERD
[EventHive ERD on drawSQL](https://drawsql.app/draw?t=8ad0a763-7b1d-4c11-9258-c889791b8e1d&view=1)

## queries.sql Explanation

All four queries are written in `queries.sql` in order, and each query has a `-- Query N` comment before it.

### Query 1: Booking history (`INNER JOIN`)
Requirement: Show the booking ID, attendee name, event ID, event title, tickets booked, total price, and status for all bookings (including cancelled ones), sorted by booking ID.

Explanation: The `bookings` table is joined with `users` on `attendee_id` and with `events` on `event_id` using `INNER JOIN`. Because every booking has a valid attendee and a valid event via foreign keys, all booking rows appear. Finally, `ORDER BY b.id ASC` sorts the result from lowest booking ID to highest.

### Query 2: Events with no booking history (`NOT EXISTS`)
Requirement: Find events that have never received any booking, sorted by event ID.

Explanation: For each event in `events`, the subquery checks if any matching row exists in `bookings`. `NOT EXISTS` keeps an event only if no booking row is found at all. If an event only has cancelled bookings, it still has booking history and is excluded.

### Query 3: Available tech events (`WHERE`, `AND`, `ORDER BY`)
Requirement: Find `tech` events that have at least one available seat and start on or after `2027-02-01 09:00:00+06`, sorted by start time and then event ID.

Explanation: Three filters are combined using `WHERE` and `AND`: `category = 'tech'`, `available_seats > 0`, and `date >= '2027-02-01 09:00:00+06'`. Events with zero seats left or earlier start times are excluded, and `ORDER BY e.date ASC, e.id ASC` sorts the output.

### Query 4: Ticket sales and revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)
Requirement: For events with more than two confirmed bookings, show the event ID, title, confirmed booking count, total tickets sold, and revenue, ordered by highest revenue first and then smallest event ID.

Explanation: First, `WHERE b.status = 'confirmed'` removes cancelled bookings before grouping. Then `GROUP BY e.id, e.title` groups rows per event ID so events with the same title stay separate. Next, `HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings. `COUNT` and `SUM` calculate the totals, and `ORDER BY revenue DESC, e.id ASC` sorts the results.

## Key Features
- Three-table PostgreSQL design with primary keys, foreign keys, and check constraints
- Booking price snapshot saved at the time of booking
- Queries built using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Tested in PostgreSQL 15 using the provided sample dataset (5 users, 7 events, 15 bookings)

## Viva Video
[EventHive Viva Video](https://drive.google.com/file/d/1i2lLyEMaCsGvIrbhzOu8azFQftq6I9ug/view?usp=sharing)

## Conclusion
EventHive shows how to model a real-world booking system with three related PostgreSQL tables and write clear SQL reports using joins, existence checks, filters, and aggregate grouping.
