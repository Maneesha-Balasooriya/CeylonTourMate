# Quick Start Guide - Profile Picture Upload

## 🎯 What's New?

✅ **Profile pictures now display in the sidebar**
✅ **Upload works with proper authentication**
✅ **All localhost URLs replaced with configurable API URLs**
✅ **Ready for web deployment**

---

## 🚀 Quick Start (Development)

### 1. **Backend Setup**
```bash
cd server
npm install
node index.js
# Server runs on http://localhost:5000
```

### 2. **Frontend Setup**
```bash
cd client
npm install
npm run dev
# Client runs on http://localhost:5173 (or your Vite port)
```

### 3. **Test Profile Picture Upload**
- Login to dashboard
- Go to Profile page
- Upload a picture
- **✨ Picture appears in sidebar immediately!**

---

## 🌐 For Web Deployment

### Option 1: Same Server (Recommended)
If backend and frontend are on the same domain:

**No changes needed!** The config automatically uses `window.location.origin`

### Option 2: Different Domain
If backend and frontend are on different domains:

**Client (.env):**
```env
VITE_API_URL=https://api.yourdomain.com
```

**Server (server/index.js):**
```javascript
app.use(cors({
  origin: 'https://yourdomain.com',
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));
```

---

## 📂 Configuration Files

| File | Purpose |
|------|---------|
| `client/src/config/api.js` | Central API URL management |
| `client/.env` | Environment variables |
| `client/.env.example` | Template for .env |
| `server/.env.example` | Server config template |

---

## 🔄 How It Works

```
1. User uploads picture in Profile
          ↓
2. FormData sent to /api/auth/profile-picture
          ↓
3. Server saves file and returns URL
          ↓
4. Frontend updates user context
          ↓
5. Sidebar detects change and updates display
          ↓
6. Picture shows in sidebar instantly!
```

---

## 🛠️ Troubleshooting

**Picture doesn't appear after upload?**
- Check browser console for errors
- Verify Authorization header is sent
- Check server logs

**CORS errors?**
- Update CORS config in server/index.js
- Ensure frontend domain is whitelisted

**Image not loading from URL?**
- Check `/uploads/profiles` folder exists
- Verify file permissions
- Check image path format in database

---

## ✅ Features

| Feature | Status |
|---------|--------|
| Upload profile picture | ✅ |
| Display in sidebar | ✅ |
| Delete picture | ✅ |
| Real-time update | ✅ |
| Web deployment ready | ✅ |
| Error handling | ✅ |
| CORS support | ✅ |
| Image validation | ✅ |

---

## 📞 Support

For issues with:
- **Upload**: Check `Profile.jsx` and auth routes
- **Display**: Check `Sidebar.jsx` and `api.js` config
- **CORS**: Check `server/index.js` CORS config
- **Environment**: Check `.env` files

---

**Happy uploading! 🎉**
