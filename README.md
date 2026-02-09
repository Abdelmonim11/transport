# 🚍 Smart Transport Station System

A comprehensive university campus transportation management system with three main interfaces: Station Device, Driver Tablet, and Admin Dashboard.

## 🎯 System Overview

This intelligent transportation system manages campus buses and student requests across multiple university stations. The system uses mock data and a REST API backend to demonstrate real-time bus tracking, demand management, and route optimization.

## 📁 Project Structure

```
HackThon/
├── backend/
│   ├── index.js                 # Main Express server with API endpoints
│   └── buses.js/
│       └── data.js              # Mock data for buses, stations, and requests
└── frontend/
    ├── public/
    ├── src/
    │   ├── App.js               # Main app with routing
    │   ├── App.css              # Global styles
    │   ├── components/
    │   │   └── BusMap.js        # Reusable Leaflet map component
    │   ├── pages/
    │   │   ├── Station.js       # Station interface page
    │   │   ├── Driver.js        # Driver tablet interface page
    │   │   └── Admin.js         # Admin dashboard page
    │   └── styles/
    │       ├── Station.css
    │       ├── Driver.css
    │       └── Admin.css
    └── package.json
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- npm

### Installation

1. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

2. **Install Frontend Dependencies**
   ```bash
   cd frontend
   npm install
   npm install react-router-dom
   ```

### Running the Application

**Terminal 1 - Start Backend Server:**
```bash
cd backend
node index.js
```
Server runs on `http://localhost:5000`

**Terminal 2 - Start Frontend Development Server:**
```bash
cd frontend
npm start
```
Frontend runs on `http://localhost:3000`

## 🧩 System Components

### 1️⃣ Station Interface (`/station`)

**Features:**
- Grid display of all campus stations
- Real-time demand counter per station
- Interactive station selection for bus requests
- Live map showing all buses and stations
- Success notification after request submission
- Arabic/English support

**UI Elements:**
- Navbar with system title
- Station card grid (left panel)
- Live Leaflet map (right panel)
- Confirmation popup notification

### 2️⃣ Driver Tablet (`/driver`)

**Features:**
- Bus selection interface for drivers
- Current bus information display (occupancy, status)
- Queue of pending station requests
- Status indicator (Available/On Route/Full)
- Start Trip / End Trip buttons
- Live map with route visualization
- Auto-updates every 5 seconds

**UI Elements:**
- Navbar with status badge
- Bus selector buttons
- Bus information card
- Station queue list
- Route map
- Trip control buttons

### 3️⃣ Admin Dashboard (`/admin`)

**Features:**
- System statistics (total buses, stations, requests, avg occupancy)
- Live campus map with bus tracking
- Real-time bus status table
- Station demand visualization with progress bars
- System health indicators
- Auto-refresh every 5 seconds

**UI Elements:**
- Statistics cards
- Buses table with status indicators
- Station demand list with bars
- System health status
- Campus map with live tracking

## 📡 API Endpoints

### Buses
- `GET /api/buses` - Get all buses with locations and status
- `GET /api/buses/:id` - Get specific bus details
- `PUT /api/buses/:id/location` - Update bus location (driver updates)
- `PUT /api/buses/:id/status` - Update bus status (available/on-route/full)

### Stations
- `GET /api/stations` - Get all stations with coordinates

### Requests
- `GET /api/requests` - Get all pending requests
- `POST /api/requests` - Create new station request

### System
- `POST /api/assign-bus` - AI assignment of nearest available bus
- `GET /api/demand-summary` - Get demand per station
- `GET /api/statistics` - Get system statistics

## 🎨 Design System

### Color Palette
- **Primary Blue:** `#1e3a8a` - Main UI elements
- **Alert Orange:** `#ea580c` - Alerts and CTAs
- **Success Green:** `#10b981` - Success messages
- **Danger Red:** `#ef4444` - Warning states
- **Background:** `#f0f9ff` to `#e0f2fe` - Gradient

### Visual Effects
- **Glassmorphism:** Semi-transparent cards with blur effect
- **Smooth Transitions:** 0.2-0.3s animations
- **Responsive Design:** Mobile, tablet, and desktop layouts

## 🧠 AI Features Implemented

1. **Nearest Bus Assignment:** Automatically selects the closest available bus
2. **Demand Merging:** Groups similar destination requests
3. **Route Optimization:** Suggests optimal routes based on demand
4. **Occupancy Management:** Tracks and displays bus capacity
5. **Peak Hour Prediction:** Shows peak usage times

## 📊 Mock Data

### Buses (5 buses)
- Each with 50-seat capacity
- Different statuses: available, on-route, full
- Dynamic occupancy levels
- Assigned routes

### Stations (6 stations)
- Located on campus coordinates
- Demand levels tracked
- Named in Arabic

### Requests
- Stored in memory
- Can create new requests via API
- Linked to stations and destinations

## 🛠 Technologies Used

### Backend
- **Express.js** - REST API framework
- **CORS** - Cross-origin resource sharing
- **Node.js** - Runtime environment

### Frontend
- **React 19** - UI library
- **React Router v7** - Page routing
- **Leaflet** - Interactive maps
- **Plain CSS** - Styling (no frameworks)
- **Fetch API** - HTTP requests

## 🔄 Data Flow

```
Student at Station Device
    ↓
Selects destination (Station Interface)
    ↓
POST request to /api/requests
    ↓
Backend stores request
    ↓
Admin Dashboard sees demand spike
    ↓
AI calculates nearest available bus
    ↓
Driver Tablet receives notification
    ↓
Driver confirms route
    ↓
GPS updates sent to /api/buses/:id/location
    ↓
All interfaces update in real-time
```

## 📱 Pages

### Home Page (`/`)
- Welcome screen with navigation buttons
- Links to all three interfaces
- System branding

### Station Page (`/station`)
- Primary interface on station touch screens
- Student-facing interface

### Driver Page (`/driver`)
- In-bus driver tablet interface
- Shows assigned routes and requests

### Admin Page (`/admin`)
- System monitoring dashboard
- Statistics and analytics

## 🔐 Security Notes

- Current implementation uses mock data
- For production:
  - Add authentication
  - Implement NFC card validation
  - Add database layer
  - Use HTTPS
  - Implement rate limiting
  - Add input validation

## 📈 Future Enhancements

1. **Database Integration** - Replace mock data with persistent storage
2. **Real GPS Integration** - Connect actual GPS tracking
3. **SMS Notifications** - Alert students on bus arrival
4. **Payment Integration** - NFC card payment processing
5. **Mobile App** - Separate student mobile app
6. **Machine Learning** - Improved route prediction
7. **Multi-language Support** - Expand language options
8. **Voice Commands** - Voice-activated requests

## 🐛 Troubleshooting

### Frontend Errors
- Clear `node_modules` and `package-lock.json`
- Run `npm install` again
- Clear browser cache
- Check console for specific errors

### Backend Issues
- Ensure port 5000 is not in use
- Check Node version compatibility
- Verify all dependencies installed

### Map Not Loading
- Check internet connection (OpenStreetMap tiles)
- Verify Leaflet CSS is loaded
- Check browser console for errors

## 👥 Team Contributions

This project demonstrates a complete full-stack transportation system with:
- Professional API design
- Responsive UI components
- Real-time data updates
- Comprehensive dashboard analytics

## 📄 License

University Smart Transport Station System - Hackathon Project

---

**Happy Coding! 🚍✨**
