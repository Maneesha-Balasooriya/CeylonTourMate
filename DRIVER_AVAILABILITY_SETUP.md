# Driver Availability Setup Guide

## Problem
When managers try to assign drivers to bookings, they see: **"No drivers available for the selected dates."**

### Root Cause
The `driver_availability` table is empty. The system uses this table to check which drivers are available for specific date ranges.

## Solution

### Step 1: Populate Driver Availability Table

Run the migration script to populate driver availability records for all drivers:

```bash
# From the server directory
cd server

# Execute the migration SQL file directly
psql -U your_db_user -d ceylon_tour_mate -f migrations/populate_driver_availability.sql
```

**OR using Node.js:**

```bash
# From the server directory
node setup-driver-availability.js
```

### What This Does
- Deletes existing availability records (for clean slate)
- Creates 180 days of availability for all drivers
- Each day, all drivers are marked as 'available'
- When assignments are made, specific dates are marked as 'assigned'

### Step 2: Verify the Setup

After running the migration, verify drivers are now available:

```bash
# Check total availability records
psql -U your_db_user -d ceylon_tour_mate -c "SELECT COUNT(*) FROM driver_availability;"

# Check availability for March 4, 2026
psql -U your_db_user -d ceylon_tour_mate -c "
  SELECT d.id, u.first_name, u.last_name, d.vehicle_type 
  FROM driver_availability da
  JOIN driver_details d ON da.driver_id = d.id
  JOIN users u ON d.user_id = u.id
  WHERE da.available_date = '2026-03-04' 
  AND da.status = 'available'
  LIMIT 5;
"
```

### Step 3: Now Try Assigning a Driver

1. Go to Manager Dashboard → Booking Approvals
2. Select a booking (e.g., arrival date: Mar 04, 2026)
3. Click "Step 2: Assign Driver"
4. You should now see available drivers for Mar 04, 2026

## How Driver Availability Works

### Driver Availability Status Options

| Status | Meaning | Assignment | Query |
|--------|---------|-----------|-------|
| `available` | Driver is free | Can be assigned | Shows in available drivers list |
| `assigned` | Driver is booked | Being used | Hidden from available drivers list |
| `blocked` | Intentionally unavailable | Cannot assign | Hidden from available drivers list |
| `leave` | Driver on leave | Cannot assign | Hidden from available drivers list |

### Timeline

- **Default**: 180 days (from today forward)
- **Scope**: All active drivers with `driver_details` records
- **Auto-update**: When a manager assigns a driver, those dates are marked as `assigned`

### Example Flow

```
Day 1: Manager opens booking with arrival Jan 15, duration 3 days (Jan 15-17)
  ↓
Query: /api/drivers/available?start_date=2026-01-15&end_date=2026-01-17
  ↓
System checks: Any drivers without conflicts (marked as 'assigned', 'blocked', 'leave')?
  ↓
Returns: All drivers available for those dates
  ↓
Manager selects Driver ID 25
  ↓
System updates driver_availability:
  - Jan 15 → status: 'assigned'
  - Jan 16 → status: 'assigned'
  - Jan 17 → status: 'assigned'
  ↓
Next booking request won't show Driver 25 for Jan 15-17
```

## Troubleshooting

### Still seeing "No drivers available"?

1. **Check if `driver_availability` is populated:**
```bash
psql -U your_db_user -d ceylon_tour_mate
ceylon_tour_mate=# SELECT COUNT(*) FROM driver_availability;
```
Expected: Large number (e.g., 2160 for 12 drivers × 180 days)
If 0, run the migration again.

2. **Check if drivers have `driver_details` records:**
```bash
ceylon_tour_mate=# SELECT u.id, u.first_name, d.id as driver_details_id 
  FROM users u 
  LEFT JOIN driver_details d ON u.id = d.user_id 
  WHERE u.role = 'driver';
```
Expected: Each driver should have a `driver_details_id`
If NULL, create driver details first.

3. **Check driver's availability_status:**
```bash
ceylon_tour_mate=# SELECT id, user_id, availability_status FROM driver_details;
```
Expected: All should be 'available' (not 'busy', 'inactive', etc.)

4. **Check for date-specific conflicts:**
```bash
ceylon_tour_mate=# SELECT * FROM driver_availability 
  WHERE available_date = '2026-03-04' 
  AND status != 'available';
```
If results show drivers are 'assigned', 'blocked', or 'leave', they won't appear available.

### To manually add a driver's availability:

```sql
INSERT INTO driver_availability (driver_id, available_date, status)
VALUES 
  (25, '2026-03-04', 'available'),
  (25, '2026-03-05', 'available'),
  (25, '2026-03-06', 'available')
ON CONFLICT (driver_id, available_date) 
DO UPDATE SET status = 'available';
```

### To unblock a date if wrongly assigned:

```sql
UPDATE driver_availability 
SET status = 'available' 
WHERE driver_id = 25 
  AND available_date = '2026-03-04';
```

## Integration with Booking Assignment

When you assign a driver to a booking through the UI:

1. **Frontend** sends:
   - `bookingId`
   - `driverId`
   - `startDate` (e.g., 2026-03-04)
   - `endDate` (e.g., 2026-03-06)

2. **Backend** (assignDriver endpoint):
   - Checks `driver_availability` for conflicts
   - Creates record in `driver_package_assignments`
   - Updates `driver_availability` to mark dates as 'assigned'

3. **Future Queries**:
   - Those dates won't show this driver as available
   - Other date ranges will still show the driver

## Next Steps

Once drivers are showing as available:

1. Test assigning a driver to a booking
2. Verify dates are marked as 'assigned' in `driver_availability`
3. Try booking a different date range - same driver should be available
4. Try same date range - driver should NOT appear available

## Files Modified/Created

- `server/migrations/populate_driver_availability.sql` - Migration script
- `server/setup-driver-availability.js` - Node.js setup script
- `server/controllers/bookingController.js` - Updated `updateBookingStatus` to create notifications
- `server/routes/notificationRoutes.js` - Notification routes
- `client/src/pages/Dashboard.jsx` - Updated tourist dashboard notifications

