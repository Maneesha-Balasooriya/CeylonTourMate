# Ceylon Tour Mate - Complete Database Tables List

## All Database Tables Used

### 1. **users**
Primary table for all user accounts
- Columns: id, email, password, first_name, last_name, phone, role, is_active, profile_picture, created_at, updated_at, created_by
- Used by: Authentication, User Management, Bookings
- Roles: admin, manager, driver, hotel_agent, tourist

### 2. **driver_details**
Extended information for driver accounts
- Columns: id, user_id, license_number, address, city, district, province, languages, other_skills, years_of_experience, vehicle_type, vehicle_number, vehicle_model, vehicle_year, vehicle_color, availability_status, rating, total_trips, emergency_contact_name, emergency_contact_phone, created_at, updated_at
- Related: users (user_id)
- Used by: Driver Management, Trip Assignments

### 3. **driver_availability** (NEW)
Tracks driver availability for specific dates
- Columns: id, driver_id, available_date, status, created_at, updated_at
- Status values: available, assigned, blocked, leave
- Related: driver_details (driver_id)
- Used by: Driver Assignment, Booking Management

### 4. **driver_package_assignments**
Links drivers to bookings for specific date ranges
- Columns: id, booking_id, package_id, driver_id, start_date, end_date, total_days (GENERATED), assigned_by, status, assigned_at
- Status values: assigned, ongoing, completed, cancelled
- Related: booking_form, packages, driver_details, users (assigned_by)
- Used by: Trip Management, Driver Assignment

### 5. **booking_form**
Tourist booking requests and information
- Columns: id, user_id, package_id, fullname, email, phone, passport_number, flight_number, arrival_date, arrival_time, travel_days, vehicle_type, vehicle_model, pax, pickup_location, languages, notes, destinations, custom_components, estimated_price, payment_slip_path, status, created_at, updated_at
- Status values: pending, confirmed, completed, cancelled
- Related: users (user_id), packages (package_id)
- Used by: Booking Management, Package Selection, Tourist Dashboard

### 6. **packages**
Tour packages available for booking
- Columns: id, package_name, package_code, category, description, duration_days, destinations, price, available_rooms, facilities, images, itinerary, meal_plan, created_at, updated_at
- Related: booking_form, driver_package_assignments
- Used by: Package Management, Booking Selection

### 7. **hotel_agents**
Hotel partner information
- Columns: id, user_id, hotel_name, registration_number, location, contact_person, description, rating, destinations, hotel_type, province, district, created_at, updated_at
- Related: users (user_id)
- Used by: Hotel Management, Room Booking

### 8. **hotel_rooms**
Room types and capacities in hotels
- Columns: id, hotel_agent_id, room_type (Single, Double, Deluxe, Suite), total_rooms, max_guests, price_per_night, created_at, updated_at
- Related: hotel_agents (hotel_agent_id)
- Used by: Hotel Room Management, Room Availability

### 9. **hotel_room_availability** (Alternate name: hotel_room_inventory)
Daily availability tracking for hotel rooms
- Columns: id, hotel_room_id, booking_date (or available_date), available_rooms, status, created_at, updated_at
- Status values: available, fully_booked, blocked
- Related: hotel_rooms (hotel_room_id)
- Used by: Hotel Room Booking, Availability Checking

### 10. **hotel_room_bookings** (Also referred to as booking_hotels)
Bookings for hotel rooms
- Columns: id, booking_id, hotel_agent_id, room_type, rooms_required, check_in, check_out, availability_status, manager_status, created_at, updated_at
- Status values: pending, available, unavailable, blocked, confirmed, rejected
- Related: booking_form (booking_id), hotel_agents (hotel_agent_id)
- Used by: Hotel Booking Management

### 11. **notification_messages** (NEW)
Trip confirmation messages for tourists
- Columns: id, user_id, booking_id, message, type, is_dismissed, dismissed_at, created_at, updated_at
- Type values: booking_confirmed
- Related: users (user_id), booking_form (booking_id)
- Used by: Tourist Dashboard Notifications

### 12. **tour_feedback**
Customer feedback and reviews
- Columns: id, tour_id, user_id, rating, comment, created_at, updated_at
- Related: users (user_id)
- Used by: Feedback Management, Ratings

### 13. **advertisements**
Marketing advertisements
- Columns: id (likely includes title, description, image, views, created_at, updated_at)
- Used by: Advertisement Management, Dashboard Analytics

### 14. **package_destinations** (Optional/Related)
Destinations included in tour packages
- Related: packages (package_id)
- Used by: Package Details, Filtering by Destination

### 15. **package_itinerary_days** (Optional/Related)
Daily itinerary breakdown for packages
- Related: packages (package_id)
- Used by: Package Details, Itinerary Management

### 16. **package_itinerary_activities** (Optional/Related)
Activities for each day of itinerary
- Related: package_itinerary_days
- Used by: Detailed Itinerary, Activity Planning

### 17. **user_activity** (Optional)
Tracks user login/logout sessions
- Columns: id, user_id, login_time, logout_time (likely)
- Related: users (user_id)
- Used by: Activity Reports, Session Analytics

---

## Table Relationships Summary

```
users (PK: id)
  ├─ driver_details (FK: user_id)
  │   ├─ driver_availability (FK: driver_id)
  │   └─ driver_package_assignments (FK: driver_id)
  │
  ├─ hotel_agents (FK: user_id)
  │   └─ hotel_rooms (FK: hotel_agent_id)
  │       └─ hotel_room_availability (FK: hotel_room_id)
  │
  └─ booking_form (FK: user_id)
      ├─ packages (FK: package_id)
      ├─ driver_package_assignments (FK: booking_id)
      ├─ hotel_room_bookings (FK: booking_id)
      └─ notification_messages (FK: booking_id)
```

---

## Table Statistics

| Table | Purpose | Status |
|-------|---------|--------|
| users | Core user accounts | Existing |
| driver_details | Driver profile information | Existing |
| driver_availability | Driver availability calendar | NEW |
| driver_package_assignments | Driver-to-booking assignments | Existing |
| booking_form | Tourist bookings | Existing |
| packages | Tour packages | Existing |
| hotel_agents | Hotel partners | Existing |
| hotel_rooms | Hotel room types | Existing |
| hotel_room_availability | Room availability calendar | Existing |
| hotel_room_bookings | Hotel room reservations | Existing |
| notification_messages | Trip confirmations | NEW |
| tour_feedback | Customer feedback | Existing |
| advertisements | Marketing ads | Existing |
| package_destinations | Destinations per package | Existing (optional) |
| package_itinerary_days | Daily itinerary | Existing (optional) |
| package_itinerary_activities | Activities per day | Existing (optional) |
| user_activity | User sessions | Existing (optional) |

---

## Core vs. Supporting Tables

### Core Tables (Always Used)
1. users
2. booking_form
3. packages
4. driver_details

### Driver Management
1. driver_details
2. driver_availability (NEW)
3. driver_package_assignments

### Hotel Management
1. hotel_agents
2. hotel_rooms
3. hotel_room_availability
4. hotel_room_bookings

### Tourist Features
1. booking_form
2. notification_messages (NEW)
3. packages

### Analytics & Support
1. tour_feedback
2. advertisements
3. user_activity (optional)

---

## Recently Added Tables

### 1. driver_availability
**Purpose**: Track which drivers are available for which dates
**Why**: Prevents double-booking and conflicts
**Migration**: `server/migrations/populate_driver_availability.sql`
**Status**: Essential for driver assignment feature

### 2. notification_messages
**Purpose**: Store trip confirmation messages shown to tourists
**Why**: Persistent notifications that don't reappear after dismissal
**Migration**: `server/migrations/create_notification_messages.sql`
**Status**: New feature for tourist engagement

---

## Database Diagram (Text Format)

```
┌─────────────────────────────────────────────────────────────────┐
│                          USERS TABLE                             │
│  id | email | password | first_name | last_name | role | ...    │
│     └─────────────────────┬─────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   DRIVER_            HOTEL_AGENTS         BOOKING_
   DETAILS                │                 FORM
     │                    │                  │
     ├─ DRIVER_       └─ HOTEL_          ├─ PACKAGES
     │  AVAILABILITY      ROOMS          │
     │                    │              ├─ NOTIFICATION_
     └─ DRIVER_      └─ HOTEL_ROOM_       │ MESSAGES
        PACKAGE_         AVAILABILITY    │
        ASSIGNMENTS   │                  └─ driver_
                      └─ HOTEL_ROOM_       PACKAGE_
                         BOOKINGS          ASSIGNMENTS
```

---

## Query Examples by Use Case

### Get Available Drivers for Booking
```sql
SELECT DISTINCT d.id, u.first_name, u.last_name, d.vehicle_type
FROM driver_details d
JOIN users u ON d.user_id = u.id
JOIN driver_availability da ON d.id = da.driver_id
WHERE da.available_date BETWEEN '2026-03-04' AND '2026-03-06'
  AND da.status = 'available';
```

### Get Pending Notifications for Tourist
```sql
SELECT nm.id, nm.message, nm.created_at
FROM notification_messages nm
WHERE nm.user_id = 5 AND nm.is_dismissed = FALSE
ORDER BY nm.created_at DESC;
```

### Get Complete Booking Details
```sql
SELECT bf.*, p.package_name, u.first_name, u.last_name, dpa.driver_id, dpa.start_date, dpa.end_date
FROM booking_form bf
LEFT JOIN packages p ON bf.package_id = p.id
LEFT JOIN users u ON bf.user_id = u.id
LEFT JOIN driver_package_assignments dpa ON bf.id = dpa.booking_id
WHERE bf.id = 1;
```

### Get Hotel Room Availability
```sql
SELECT hr.id, hr.room_type, ha.hotel_name, hra.available_rooms, hra.available_date
FROM hotel_rooms hr
JOIN hotel_agents ha ON hr.hotel_agent_id = ha.id
LEFT JOIN hotel_room_availability hra ON hr.id = hra.hotel_room_id
WHERE hra.available_date BETWEEN '2026-03-04' AND '2026-03-06'
  AND hra.status = 'available';
```

---

## Index Information

Key indexes created for performance:
- driver_availability: (driver_id, available_date)
- notification_messages: (user_id, is_dismissed)
- booking_form: various on status, user_id, created_at
- hotel_rooms: (hotel_agent_id, room_type)
- driver_details: (user_id, vehicle_type, province)

---

## Migration Order (If Starting Fresh)

1. users
2. driver_details
3. packages
4. booking_form
5. hotel_agents
6. hotel_rooms
7. hotel_room_availability
8. hotel_room_bookings
9. driver_availability (NEW)
10. driver_package_assignments
11. notification_messages (NEW)
12. tour_feedback
13. advertisements
14. user_activity (optional)

---

## Total Tables: ~17

- **Core Tables**: 4
- **Driver Management**: 3 (including 1 new)
- **Hotel Management**: 4
- **Booking & Notifications**: 3 (including 1 new)
- **Analytics & Support**: 3+

