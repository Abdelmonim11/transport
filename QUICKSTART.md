# 🚀 Quick Start Guide

## Setup (3 easy steps)

### Step 1: Install Dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
npm install react-router-dom
```

### Step 2: Start Backend
```bash
cd backend
node index.js
```
✅ Server running on `http://localhost:5000`

### Step 3: Start Frontend
```bash
cd ../frontend
npm start
```
✅ Frontend running on `http://localhost:3000`

## 🎯 Access the System

### 📱 Home Dashboard
```
http://localhost:3000
```
Shows welcome screen with navigation buttons

### 📍 Station Interface (Touch Screen)
```
http://localhost:3000/station
```
For students to request buses at campus stations

### 🚕 Driver Tablet Interface
```
http://localhost:3000/driver
```
For bus drivers to manage routes and requests

### 📊 Admin Dashboard
```
http://localhost:3000/admin
```
For system administrators to monitor everything

## 🧪 Test the System

1. **Open Station Interface** (`/station`)
   - Click on a station to request a bus
   - See the confirmation popup

2. **Check Admin Dashboard** (`/admin`)
   - See updated demand statistics
   - Watch live bus positions on the map
   - Monitor system health

3. **Test Driver Interface** (`/driver`)
   - Select a bus
   - View pending requests
   - Click "Start Trip" button
   - See route update on map

## 📡 API Testing

Check backend endpoints with curl or Postman:

```bash
# Get all buses
curl http://localhost:5000/api/buses

# Get all stations  
curl http://localhost:5000/api/stations

# Get pending requests
curl http://localhost:5000/api/requests

# Get system statistics
curl http://localhost:5000/api/statistics

# Create new request
curl -X POST http://localhost:5000/api/requests \
  -H "Content-Type: application/json" \
  -d '{"station":1,"destination":2}'
```

## 🎨 Live Features

✅ Real-time bus tracking  
✅ Demand visualization  
✅ Live map updates  
✅ Status indicators  
✅ Occupancy tracking  
✅ Request queuing  
✅ System statistics  
✅ Glassmorphism UI  

## 🛠️ Architecture

```
Frontend (React + Leaflet)
    ↓ HTTP (Fetch API)
Backend (Express.js)
    ↓ In-Memory Data
Mock Data (buses, stations, requests)
```

## 📱 Mobile Responsive

All pages are fully responsive:
- ✅ Desktop
- ✅ Tablet  
- ✅ Mobile

## 🔥 Performance

- Real-time updates every 5 seconds
- Smooth animations (0.2-0.3s)
- Optimized Leaflet maps
- Efficient component re-renders

## 🎓 Key Technologies

- **React 19** - Modern UI
- **Express.js** - REST API
- **Leaflet** - Interactive Maps
- **React Router v7** - Page Navigation
- **Plain CSS** - No frameworks

## ✨ Highlights

1. **No Database** - All data in memory (for demo)
2. **Mock Data** - 5 buses, 6 stations ready to go
3. **Full Stack** - Backend + Frontend + UI
4. **Responsive** - Works on all devices
5. **Real-time** - Live updates across all pages
6. **Professional** - Production-ready structure

## 🚨 Troubleshooting

**Port already in use?**
```bash
# Find and kill process on port 5000
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

**Dependencies missing?**
```bash
rm -rf node_modules package-lock.json
npm install
```

**Map not showing?**
- Check internet (needs OpenStreetMap tiles)
- Clear browser cache
- Check console for errors

## 📝 Notes

- Backend data resets on server restart
- Requests stored in memory only
- Perfect for hackathon demo
- Ready to connect to database

---

**Happy Testing! 🚍✨**
