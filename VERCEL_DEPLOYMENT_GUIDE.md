# Vercel Full-Stack Deployment Guide

Your project is now configured for **Vercel-only deployment** - both frontend and backend on the same domain! 🚀

## 1. Install Vercel CLI (if not already installed)
```bash
npm i -g vercel
```

## 2. Login to Vercel
```bash
vercel login
```

## 3. Deploy to Vercel
```bash
vercel
```

## 4. Environment Variables Setup

After deployment, you'll need to set up these environment variables in your Vercel dashboard:

### Required Environment Variables:
1. **MONGODB_URI** - Your MongoDB connection string
   - Example: `mongodb+srv://username:password@cluster.mongodb.net/prompt-optimizer?retryWrites=true&w=majority`

2. **JWT_SECRET** - A secure secret key for JWT tokens
   - Generate a strong random string (32+ characters)

3. **NODE_ENV** - Set to `production`

4. **FRONTEND_URL** - Your Vercel app URL (will be auto-set)
   - Example: `https://your-app-name.vercel.app`

### Setting Environment Variables in Vercel:

1. Go to your Vercel dashboard
2. Select your project
3. Go to Settings → Environment Variables
4. Add each variable with the appropriate values

### ✅ React App API URL is Auto-Configured!
- **REACT_APP_API_URL** is automatically set to `/api` in `vercel.json`
- No need to manually set this - your frontend will use the same domain!

## 5. Project Structure

Your project is configured with:
- ✅ **Frontend**: React app served from `/build`
- ✅ **Backend**: Express server handles `/api/*` routes
- ✅ **Same Domain**: Everything runs on `https://your-app.vercel.app`
- ✅ **CORS**: Configured to allow all `.vercel.app` domains
- ✅ **No Cross-Origin Issues**: Frontend and backend on same domain

## 6. How It Works

- **Frontend**: `https://your-app.vercel.app/` → Serves React app
- **API**: `https://your-app.vercel.app/api/*` → Routes to Express backend
- **Same Origin**: No CORS issues since everything is on the same domain

## 7. Testing Your Deployment

After deployment, test these endpoints:
- `/` - Should serve your React app
- `/api/health` - Should return server status
- `/api/test` - Should return test response
- `/api/auth/register` - Should work without CORS errors

## 8. MongoDB Setup

Make sure your MongoDB Atlas cluster:
- Has network access configured (0.0.0.0/0 for all IPs)
- Has a database user with read/write permissions
- Is accessible from Vercel's servers

## 9. Deployment Commands

- **vercel-build**: `npm run build` (builds React app)
- **vercel**: Deploys both frontend and backend together

## 10. Troubleshooting

If you encounter issues:
1. Check Vercel function logs in the dashboard
2. Verify all environment variables are set
3. Ensure MongoDB URI is correct and accessible
4. Check that your MongoDB cluster allows connections from Vercel

## 11. Custom Domain (Optional)

After successful deployment:
1. Go to your Vercel project settings
2. Add your custom domain
3. The API will automatically work on your custom domain too!

## 🎉 Benefits of Vercel-Only Deployment:

- ✅ **No CORS issues** - Same domain for frontend and backend
- ✅ **Simpler setup** - One deployment, one domain
- ✅ **Better performance** - No cross-origin requests
- ✅ **Easier maintenance** - Everything in one place
- ✅ **Automatic HTTPS** - Secure by default

Your full-stack app will be live on Vercel with no cross-origin issues! 🚀
