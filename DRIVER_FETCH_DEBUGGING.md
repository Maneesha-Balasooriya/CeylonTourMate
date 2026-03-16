# Driver Fetch Error - Debugging Guide

## Enhanced Error Diagnostics

Both the client and server have been enhanced with detailed logging to help identify the exact issue.

---

## How to Debug

### Step 1: Check Browser Console Logs

Open DevTools (F12) and look for logs like:

```
🔍 Fetching available drivers with params: {
  start_date: "2024-02-15",
  end_date: "2024-02-20",
  vehicle_type: "Van",
  province: "Western"
}
API URL: http://localhost:5000/api/drivers/available
```

**What to check:**
- ✅ Dates are in `YYYY-MM-DD` format
- ✅ `vehicle_type` and `province` values are not empty or undefined
- ✅ API_BASE_URL is correct and server is running

### Step 2: Check Server Console Logs

Look at your backend terminal for logs like:

```
📋 Available drivers query: SELECT u.id as user_id, ...
📌 Available drivers params: ["2024-02-15", "2024-02-20"]
🔍 Filter - Start: 2024-02-15 End: 2024-02-20 Vehicle: Van Province: Western
✅ Found 3 available driver(s)
```

**What to check:**
- ✅ SQL query looks valid
- ✅ Parameters are passed correctly
- ✅ Response shows number of drivers found

### Step 3: Check Network Tab

In DevTools, go to **Network** tab and look for the API request:

```
GET /api/drivers/available?start_date=2024-02-15&end_date=2024-02-20&vehicle_type=Van&province=Western
Status: 200 (Success) or 500 (Error)
```

**What to check:**
- ✅ Status code (200 = success, 400 = bad request, 500 = server error)
- ✅ Response body shows `{ success: true, data: [...] }`
- ✅ No CORS errors

---

## Common Issues & Solutions

### 1. "Network error: Cannot connect to server"

**Symptoms:**
```
❌ Error fetching drivers: Error: Network Error
Network error: Cannot connect to server. Is the backend running?
```

**Cause:** Backend server is not running

**Solution:**
```bash
# Terminal 1 - Start backend
cd server
npm start

# Should show:
# Server is running on port 5000
# Database connected successfully
```

**Verify:** Open browser to `http://localhost:5000/api/drivers/available?start_date=2024-02-15&end_date=2024-02-20`

---

### 2. "Invalid request: Missing required parameters"

**Symptoms:**
```
❌ Error fetching drivers
Invalid request: Missing required parameters: start_date and end_date
Status: 400
```

**Cause:** Date parameters not being passed to API

**Solution:**
Check booking data:
```javascript
// Add this to console to verify:
console.log('Booking data:', {
  arrival_date: selectedBooking?.arrival_date,
  travel_days: selectedBooking?.travel_days
});
```

Should show:
```
Booking data: {
  arrival_date: "2024-02-15",
  travel_days: 5
}
```

---

### 3. "Server error: Database connection failed"

**Symptoms:**
```
❌ Error fetching drivers
Server error: Database connection failed. Check server logs.
```

**Server logs:**
```
❌ Get available drivers error: Error: connect ECONNREFUSED
```

**Cause:** PostgreSQL database not running or connection details wrong

**Solution:**
```bash
# Check if PostgreSQL is running
# On Windows, check Services or:
psql -U postgres

# Verify .env file has correct credentials
# In server/.env:
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=ceylon_tour_mate
```

---

### 4. "No drivers available for the selected dates"

**Symptoms:**
```
⚠️ No drivers available for the selected dates. Try different dates or vehicle type.
Server logs: ✅ Found 0 available driver(s)
```

**Possible causes:**
- No drivers in system
- All drivers are busy for those dates
- Filters are too restrictive

**Solution:**

Check database for drivers:
```sql
-- Terminal or pgAdmin
SELECT COUNT(*) FROM driver_details;

-- Should return > 0

-- Check if drivers have availability
SELECT COUNT(*) FROM driver_availability 
WHERE status = 'available';

-- Check specific date availability
SELECT * FROM driver_availability 
WHERE available_date BETWEEN '2024-02-15' AND '2024-02-20'
AND status IN ('assigned', 'blocked', 'leave');
```

**Workaround:**
- Try a different date range
- Remove vehicle_type filter
- Create more driver test data

---

### 5. "Query syntax error"

**Symptoms:**
```
❌ Get available drivers error: Error: syntax error
Server error: Query syntax error - contact administrator
```

**Cause:** SQL query building issue (likely parameter formatting)

**Solution:**
Check server logs for full error:
```
Error details: {
  message: "syntax error at or near...",
  code: "42601"
}
```

Look at the generated SQL in console logs to find the issue. Most likely causes:
- Wrong parameter count
- Missing quotes
- Date format issue

---

## Step-by-Step Debugging Checklist

1. **Verify Backend is Running**
   ```bash
   # You should see in terminal:
   # Server is running on port 5000
   # Database connected successfully
   ```

2. **Check .env File**
   ```
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=postgres
   DB_PASSWORD=***
   DB_NAME=ceylon_tour_mate
   NODE_ENV=development
   ```

3. **Verify API URL on Frontend**
   ```
   client/src/config/api.js:
   export const API_BASE_URL = 'http://localhost:5000';
   ```

4. **Select a Booking and Navigate to Step 2**
   - Check browser console for "🔍 Fetching available drivers"
   - Verify all parameters are logged

5. **Check Server Console**
   - Should show "📋 Available drivers query"
   - Should show "✅ Found X available driver(s)"

6. **Review Network Tab (DevTools)**
   - Find `/api/drivers/available` request
   - Status should be 200
   - Response should have `{ success: true, data: [...] }`

7. **Check Database**
   ```sql
   -- Verify drivers exist
   SELECT * FROM driver_details LIMIT 5;
   
   -- Verify availability tracking
   SELECT * FROM driver_availability LIMIT 10;
   ```

---

## New Logging Features

### Server-Side Logs (Enhanced)

```javascript
// Validation
✅ All parameters present and valid
❌ Missing date parameters

// Query Building
📋 Available drivers query: [Full SQL]
📌 Available drivers params: [Parameter array]
🔍 Filter - Start: ... End: ... Vehicle: ... Province: ...

// Results
✅ Found X driver(s)
⚠️ No drivers found

// Errors
❌ Get available drivers error: [Error details]
Error details: { message, code, detail }
```

### Client-Side Logs (Enhanced)

```javascript
// Request
🔍 Fetching available drivers with params: {...}
API URL: http://localhost:5000/api/drivers/available

// Success
✅ Driver fetch response: {...}
✨ Loaded X available driver(s)

// Errors
❌ Error fetching drivers: [Error]
Error status: 400/500/Network
Error response: {...}
Error message: ...
```

---

## Test with Curl (Advanced)

If frontend isn't working, test API directly:

```bash
# Windows PowerShell
$url = "http://localhost:5000/api/drivers/available?start_date=2024-02-15&end_date=2024-02-20"
Invoke-WebRequest -Uri $url -Method Get

# Should return:
# { "success": true, "data": [...] }
```

---

## Still Not Working?

1. ✅ Take a screenshot of error message
2. ✅ Copy full server console logs
3. ✅ Copy full browser console logs
4. ✅ Check Network tab response body
5. ✅ Run: `SELECT * FROM driver_details LIMIT 1;` in database
6. ✅ Verify dates are `YYYY-MM-DD` format

These details will help diagnose the exact issue!
