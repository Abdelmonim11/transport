# 📡 API Documentation

## Base URL
```
http://localhost:5000/api
```

## 🚌 Buses Endpoints

### Get All Buses
```
GET /api/buses
```
Returns array of all buses with current status and location.

**Response:**
```json
[
  {
    "id": 1,
    "name": "باص 1",
    "coords": [36.352, 43.144],
    "status": "available",
    "capacity": 50,
    "occupancy": 12,
    "route": [1, 3, 5]
  }
]
```

### Get Specific Bus
```
GET /api/buses/:id
```
Returns details for a specific bus by ID.

**Parameters:**
- `id` (integer) - Bus ID

**Response:**
```json
{
  "id": 1,
  "name": "باص 1",
  "coords": [36.352, 43.144],
  "status": "available",
  "capacity": 50,
  "occupancy": 12,
  "route": [1, 3, 5]
}
```

### Update Bus Location
```
PUT /api/buses/:id/location
```
Driver sends GPS updates.

**Parameters:**
- `id` (integer) - Bus ID

**Request Body:**
```json
{
  "coords": [36.353, 43.145],
  "status": "on-route"
}
```

**Response:** Updated bus object

### Update Bus Status
```
PUT /api/buses/:id/status
```
Change bus status (available, on-route, full).

**Parameters:**
- `id` (integer) - Bus ID

**Request Body:**
```json
{
  "status": "available"
}
```

**Status Options:**
- `available` - Bus ready for passengers
- `on-route` - Bus currently serving route
- `full` - Bus at full capacity

**Response:** Updated bus object

---

## 📍 Stations Endpoints

### Get All Stations
```
GET /api/stations
```
Returns array of all campus stations.

**Response:**
```json
[
  {
    "id": 1,
    "name": "محطة المكتبة",
    "coords": [36.352, 43.144],
    "demand": 25
  }
]
```

**Fields:**
- `id` - Station identifier
- `name` - Station name (Arabic)
- `coords` - [latitude, longitude] coordinates
- `demand` - Number of pending requests

---

## 📝 Requests Endpoints

### Get All Pending Requests
```
GET /api/requests
```
Returns all active requests waiting for buses.

**Response:**
```json
[
  {
    "id": 1,
    "station": 1,
    "destination": 3,
    "timestamp": "2026-02-09T10:30:00Z",
    "status": "pending"
  }
]
```

### Create New Request
```
POST /api/requests
```
Student submits a bus request from a station.

**Request Body:**
```json
{
  "station": 1,
  "destination": 3
}
```

**Response:**
```json
{
  "id": 2,
  "station": 1,
  "destination": 3,
  "timestamp": "2026-02-09T10:30:00Z",
  "status": "pending"
}
```

**Notes:**
- `station` - Starting location (station ID)
- `destination` - Target station (station ID)
- `status` - Always "pending" for new requests

---

## 🤖 AI & Assignment Endpoints

### Assign Bus to Route
```
POST /api/assign-bus
```
AI algorithm selects nearest available bus for a route.

**Request Body:**
```json
{
  "destination": 3
}
```

**Response:**
```json
{
  "bus": {
    "id": 1,
    "name": "باص 1",
    "coords": [36.352, 43.144],
    "status": "available"
  },
  "destination": 3
}
```

**Error (No buses available):**
```json
{
  "error": "No available buses"
}
```

---

## 📊 Analytics Endpoints

### Get Demand Summary
```
GET /api/demand-summary
```
Returns demand levels for all stations.

**Response:**
```json
[
  {
    "id": 1,
    "name": "محطة المكتبة",
    "demand": 5
  },
  {
    "id": 2,
    "name": "محطة الهندسة",
    "demand": 3
  }
]
```

### Get System Statistics
```
GET /api/statistics
```
Returns overall system metrics.

**Response:**
```json
{
  "totalBuses": 5,
  "totalStations": 6,
  "totalRequests": 12,
  "averageOccupancy": 42,
  "peakHour": "12:00 - 13:00"
}
```

**Fields:**
- `totalBuses` - Number of active buses
- `totalStations` - Number of campus stations
- `totalRequests` - Pending requests
- `averageOccupancy` - Average occupancy percentage
- `peakHour` - Busiest time period

---

## 🔄 Request/Response Format

### Headers
All requests and responses use:
```
Content-Type: application/json
```

### Status Codes
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `404` - Not Found
- `500` - Server Error

### Error Response
```json
{
  "error": "Bus not found"
}
```

---

## 📱 Example Usage (JavaScript)

### Get all buses
```javascript
fetch('http://localhost:5000/api/buses')
  .then(res => res.json())
  .then(buses => console.log(buses));
```

### Create a request
```javascript
fetch('http://localhost:5000/api/requests', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    station: 1,
    destination: 3
  })
})
.then(res => res.json())
.then(request => console.log('Request created:', request));
```

### Update bus status
```javascript
fetch('http://localhost:5000/api/buses/1/status', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ status: 'on-route' })
})
.then(res => res.json())
.then(bus => console.log('Bus updated:', bus));
```

---

## 🧪 Testing with Curl

```bash
# Get buses
curl http://localhost:5000/api/buses

# Get stations
curl http://localhost:5000/api/stations

# Create request
curl -X POST http://localhost:5000/api/requests \
  -H "Content-Type: application/json" \
  -d '{"station":1,"destination":2}'

# Get statistics
curl http://localhost:5000/api/statistics

# Update bus status
curl -X PUT http://localhost:5000/api/buses/1/status \
  -H "Content-Type: application/json" \
  -d '{"status":"on-route"}'
```

---

## 🔐 Security Notes

Current implementation is for development/demo only:
- ✅ No authentication
- ✅ No authorization checks
- ✅ In-memory data (no persistence)
- ✅ No input validation
- ✅ No rate limiting

**For production:**
- Add JWT authentication
- Implement role-based access
- Add database persistence
- Validate all inputs
- Add rate limiting
- Use HTTPS only
- Implement CORS properly

---

## 🚀 Live Data Updates

The frontend automatically polls these endpoints:
- `/api/buses` - Every 5 seconds
- `/api/requests` - On demand
- `/api/statistics` - Every 5 seconds (Admin)
- `/api/demand-summary` - Every 5 seconds (Admin)

---

## 📝 Data Model

### Bus Object
```
{
  id: number,
  name: string,
  coords: [number, number],    // [latitude, longitude]
  status: string,              // "available" | "on-route" | "full"
  capacity: number,
  occupancy: number,
  route: number[]              // Array of station IDs
}
```

### Station Object
```
{
  id: number,
  name: string,
  coords: [number, number],    // [latitude, longitude]
  demand: number               // Pending requests count
}
```

### Request Object
```
{
  id: number,
  station: number,             // Starting location
  destination: number,         // Target location
  timestamp: ISO8601,
  status: string               // "pending" | "assigned" | "completed"
}
```

---

**API Documentation Complete! 🚀**
