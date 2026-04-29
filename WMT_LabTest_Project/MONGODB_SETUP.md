# MongoDB Setup Guide for Students

## Quick Start

### Option 1: Use MongoDB Atlas (Cloud)

1. **Create a MongoDB Atlas Account**
   - Go to [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
   - Sign up for a free account

2. **Create a Cluster**
   - Click "Create a Deployment" → Choose "M0 (Free)"
   - Select a region and create the cluster (takes a few minutes)

3. **Set Up Database Access**
   - Go to **Security** → **Database Access**
   - Click **Add New Database User**
   - Username: `exam`
   - Password: `exam123` (or your choice)
   - Click **Add User**

4. **Allow Network Access**
   - Go to **Security** → **Network Access**
   - Click **Add IP Address**
   - Choose **Allow Access from Anywhere** (for development)
   - Click **Confirm**

5. **Get Your Connection String**
   - Go to **Databases** → Click **Connect** on your cluster
   - Choose **Drivers** → **Node.js**
   - Copy the connection string
   - Replace `<password>` with your actual password

6. **Update `.env` File**
   ```
   PORT=5000
   MONGO_URI=mongodb+srv://exam:exam123@cluster0.zwin6me.mongodb.net/itemDb?retryWrites=true&w=majority
   ```

7. **Start the Server**
   ```bash
   cd backend
   npm run dev
   ```

### Option 2: Use Local MongoDB (Recommended for Learning)

1. **Install MongoDB Community Edition**
   - Download from [mongodb.com/try/download/community](https://mongodb.com/try/download/community)
   - Run installer and follow setup wizard

2. **Update `.env` File**
   ```
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/itemDb
   ```

3. **Start MongoDB Service**
   - Windows: MongoDB should auto-start, or go to Services and start "MongoDB"
   - Or run: `mongod`

4. **Start the Server**
   ```bash
   cd backend
   npm run dev
   ```

## Troubleshooting

### Error: `querySrv ECONNREFUSED`
- **Atlas Issue**: Check Network Access IP whitelist is configured
- **Local Issue**: Make sure MongoDB service is running

### Error: `Authentication failed`
- Verify username and password in connection string
- Make sure `@` symbol is present between credentials and host

### Still Not Working?
- Check your internet connection
- Try a different browser/incognito mode for MongoDB Atlas
- Restart the server: press `rs` in the terminal

## Verifying Connection

Once the server starts, you should see:
```
MongoDB connected
Server running on port 5000
```

Visit [http://localhost:5000](http://localhost:5000) to see the API response.
