# MongoDB Setup Guide

## The Issue
Your server is running but getting a 500 error because MongoDB is not connected. The error shows:
```
MongoDB connection error: MongooseServerSelectionError: connect ECONNREFUSED ::1:27017
```

## Quick Fix Options

### Option 1: MongoDB Atlas (Recommended - Free Cloud Database)

1. **Go to [MongoDB Atlas](https://www.mongodb.com/atlas)**
2. **Sign up for free account**
3. **Create a new project** called "HealthMate"
4. **Build a cluster** (choose FREE tier)
5. **Create database user**:
   - Username: `healthmate_user`
   - Password: `your_secure_password`
6. **Whitelist your IP** (or use 0.0.0.0/0 for development)
7. **Get connection string** - it will look like:
   ```
   mongodb+srv://healthmate_user:your_password@cluster0.xxxxx.mongodb.net/healthmate?retryWrites=true&w=majority
   ```

8. **Update your .env file** in the backend folder:
   ```env
   MONGODB_URI=mongodb+srv://healthmate_user:your_password@cluster0.xxxxx.mongodb.net/healthmate?retryWrites=true&w=majority
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   PORT=5000
   NODE_ENV=development
   FRONTEND_URL=http://localhost:5173
   ```

### Option 2: Local MongoDB Installation

1. **Download MongoDB Community Server** from [mongodb.com](https://www.mongodb.com/try/download/community)
2. **Install MongoDB** with default settings
3. **Start MongoDB service**:
   ```powershell
   net start MongoDB
   ```
4. **Keep the default .env**:
   ```env
   MONGODB_URI=mongodb://localhost:27017/healthmate
   ```

## After Setup

1. **Restart your backend server**:
   ```bash
   cd backend
   node server.js
   ```

2. **Test the connection** by visiting: http://localhost:5000/api/health

3. **Start your frontend**:
   ```bash
   npm run dev
   ```

## Test Registration

Once MongoDB is connected, you can test user registration at:
http://localhost:5173

The 500 error should be resolved and you'll be able to create accounts and use the chat dashboard!
