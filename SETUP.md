# 🔧 Setup & Configuration Guide

## Prerequisites

### System Requirements
- Windows 10/11 or macOS/Linux
- Node.js v14+ (v22 recommended)
- npm v6+
- 500MB free disk space
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Check Installation
```bash
node --version    # Should be v14 or higher
npm --version     # Should be v6 or higher
```

---

## 🛠️ Installation Steps

### 1. Navigate to Project
```bash
cd "C:\Users\hp\OneDrive\Desktop\HackThon"
```

### 2. Install Backend Dependencies
```bash
cd backend
npm install
```

**Packages installed:**
- `express` - Web framework
- `cors` - Cross-origin support
- Other utilities

### 3. Install Frontend Dependencies
```bash
cd ../frontend
npm install
npm install react-router-dom
```

**Packages installed:**
- `react` - UI library
- `react-dom` - React DOM renderer
- `react-router-dom` - Page routing
- `react-scripts` - Build tools
- `leaflet` - Map library
- `react-leaflet` - React map component
- Testing libraries

---

## 🚀 Running the Application

### Terminal 1: Backend Server
```bash
cd backend
node index.js
```

Expected output:
```
🚍 Smart Transport Server running on port 5000
```

### Terminal 2: Frontend Development
```bash
cd frontend
npm start
```

Expected output:
```
Compiled successfully!

You can now view Frontend in the browser.

  Local:            http://localhost:3000
  On your network:  http://...:3000
```

---

## 🌐 Accessing the Application

After both servers are running, open browser:

| Component | URL | Purpose |
|-----------|-----|---------|
| Home | http://localhost:3000 | Welcome & Navigation |
| Station | http://localhost:3000/station | Student Interface |
| Driver | http://localhost:3000/driver | Driver Tablet |
| Admin | http://localhost:3000/admin | System Dashboard |

---

## 📦 Dependency Details

### Backend (`backend/package.json`)
```json
{
  "dependencies": {
    "express": "^5.2.1",
    "cors": "^2.8.6"
  }
}
```

### Frontend (`frontend/package.json`)
```json
{
  "dependencies": {
    "react": "^19.2.4",
    "react-dom": "^19.2.4",
    "react-router-dom": "^x.x.x",
    "react-leaflet": "^5.0.0",
    "leaflet": "^1.9.4",
    "react-scripts": "^5.0.1",
    "web-vitals": "^2.1.4"
  }
}
```

---

## ⚙️ Configuration

### Backend Configuration

**File:** `backend/index.js`

Default settings:
```javascript
const PORT = 5000;
app.use(cors());  // Allow all origins
```

To change port:
```javascript
const PORT = 8000; // Change to different port
```

### Frontend Configuration

**File:** `frontend/src/App.js`

API base URL:
```javascript
const API_BASE = "http://localhost:5000";
```

Router setup:
```javascript
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
```

---

## 🗂️ Project Structure

```
HackThon/
├── backend/
│   ├── node_modules/       (auto-generated)
│   ├── package.json        (dependencies)
│   ├── package-lock.json   (dependency lock)
│   ├── index.js            (main server)
│   └── buses.js/
│       └── data.js         (mock data)
│
└── frontend/
    ├── node_modules/       (auto-generated)
    ├── package.json        (dependencies)
    ├── package-lock.json   (dependency lock)
    ├── public/             (static files)
    │   ├── index.html
    │   ├── manifest.json
    │   └── robots.txt
    │
    └── src/
        ├── App.js          (main app)
        ├── App.css         (global styles)
        ├── index.js        (entry point)
        ├── pages/          (page components)
        ├── components/     (reusable components)
        └── styles/         (component styles)
```

---

## 🔄 Workflow

### Development Workflow

1. **Start Servers**
   ```bash
   # Terminal 1
   cd backend && node index.js
   
   # Terminal 2
   cd frontend && npm start
   ```

2. **Make Changes**
   - Edit files in `src/` folder
   - Frontend auto-reloads
   - Backend requires manual restart

3. **Test Changes**
   - Open browser to URL
   - Interact with interface
   - Check browser console for errors
   - Check terminal for server logs

4. **Debug**
   - Use browser DevTools (F12)
   - Check React components in DevTools
   - Check Network tab for API calls
   - Check Console tab for errors

---

## 🧪 Testing Checklist

### Backend Testing
- [ ] Server starts without errors
- [ ] API endpoints respond
- [ ] CORS headers present
- [ ] Data loads correctly

### Frontend Testing
- [ ] React app compiles
- [ ] All pages load
- [ ] Navigation works
- [ ] Maps display
- [ ] Buttons clickable

### Integration Testing
- [ ] Frontend connects to backend
- [ ] Data displays in UI
- [ ] Updates are real-time
- [ ] No console errors

---

## 🐛 Common Issues & Solutions

### Issue: "Port 5000 already in use"
**Solution:**
```bash
# Find and kill process
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Issue: "npm command not found"
**Solution:**
- Reinstall Node.js
- Add Node to PATH
- Restart terminal

### Issue: "Cannot find module"
**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Issue: "Map not loading"
**Solution:**
- Check internet connection
- Verify Leaflet CSS loaded
- Check browser console for errors
- Clear browser cache

### Issue: "API 404 errors"
**Solution:**
- Verify backend is running
- Check API endpoint URLs
- Verify request method (GET/POST)
- Check request body format

---

## 📚 Environment Variables

Currently not used, but can be added:

**Backend (.env):**
```
PORT=5000
NODE_ENV=development
CORS_ORIGIN=http://localhost:3000
```

**Frontend (.env):**
```
REACT_APP_API_URL=http://localhost:5000
REACT_APP_ENV=development
```

---

## 🚀 Production Setup

For production deployment:

### Backend
```bash
npm install -g pm2
pm2 start index.js --name "transport-api"
pm2 save
```

### Frontend
```bash
npm run build
# Deploy build/ folder to hosting
```

### Recommendations
- [ ] Set up database
- [ ] Add authentication
- [ ] Use environment variables
- [ ] Enable HTTPS
- [ ] Add logging
- [ ] Set up monitoring
- [ ] Use PM2 for process management
- [ ] Set up CI/CD pipeline

---

## 🔐 Security Checklist

- [ ] Input validation on backend
- [ ] Authentication implemented
- [ ] HTTPS enabled
- [ ] CORS properly configured
- [ ] Rate limiting active
- [ ] Error messages sanitized
- [ ] Secrets in environment variables
- [ ] Regular security updates

---

## 📈 Performance Optimization

### Backend
- Add caching
- Optimize database queries
- Use compression middleware
- Implement pagination

### Frontend
- Code splitting
- Lazy loading components
- Image optimization
- CSS minification

---

## 📋 Deployment Checklist

- [ ] All dependencies installed
- [ ] Environment variables set
- [ ] Database connected
- [ ] Error handling tested
- [ ] Logging configured
- [ ] Security checks passed
- [ ] Performance optimization done
- [ ] Documentation complete

---

## 🆘 Getting Help

### Documentation
- [README.md](README.md) - Full docs
- [API_DOCS.md](API_DOCS.md) - API reference
- [QUICKSTART.md](QUICKSTART.md) - Quick start

### Check These First
1. Terminal output for error messages
2. Browser console (F12)
3. Network tab in DevTools
4. React DevTools in browser

### Common Commands
```bash
# Clear cache
npm cache clean --force

# Update dependencies
npm update

# Check outdated packages
npm outdated

# Install specific version
npm install package@version

# List installed packages
npm list
```

---

## 📞 Support

If issues persist:
1. Check all logs
2. Verify prerequisites installed
3. Reinstall dependencies
4. Restart services
5. Check documentation

---

**Ready to develop! Happy coding! 🚀**
