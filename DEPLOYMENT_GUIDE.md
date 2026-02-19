# Lost & Found Tracker - Frontend Deployment Guide

## Overview
Your frontend is now configured to work with environment variables for the API base URL. This allows you to easily switch between development and production backends.

## What Changed
- Created `/src/lib/api.js` - Central API configuration using `VITE_API_BASE_URL`
- Updated all API calls in:
  - `src/contexts/AuthContext.jsx`
  - `src/pages/SignUp.jsx`
  - `src/pages/ReportItem.jsx`
  - `src/pages/Dashboard.jsx`
- Created `.env.production` file for production settings

## Environment Variables
- **Development** (`.env.local`): Uses `http://localhost/lostfound`
- **Production** (`.env.production`): Set to your production API URL

## How to Update Production API URL
Before deploying, update the `VITE_API_BASE_URL` in `.env.production`:
```env
VITE_API_BASE_URL='https://your-api-domain.com/lostfound'
```

Replace `https://your-api-domain.com/lostfound` with your actual backend API URL.

## Deployment to Netlify

### Option 1: Netlify with GitHub (Recommended)
1. Push your code to GitHub
2. Go to [netlify.com](https://netlify.com) and sign in
3. Click "New site from Git"
4. Connect your GitHub account and select your repository
5. Configure build settings:
   - **Base directory**: `LostandFound`
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
6. Set environment variables:
   - Go to Site settings → Build & deploy → Environment
   - Add `VITE_API_BASE_URL` with your production API URL
7. Click Deploy

### Option 2: Manual Deploy to Netlify
1. Build the project locally:
   ```bash
   cd LostandFound
   npm run build
   ```
2. Go to [netlify.com/drop](https://netlify.com/drop)
3. Drag and drop the `dist` folder
4. Your site will be deployed instantly (with a temp URL)
5. For a custom domain and permanent deployment:
   - Connect your Git repository to Netlify
   - Set the environment variable as described above

### Option 3: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Go to your project directory
cd LostandFound

# Build
npm run build

# Deploy
netlify deploy --prod --dir=dist
```

## Building the Project Locally
```bash
cd LostandFound
npm install  # If not already done
npm run build
```

The `dist` folder is what you deploy to Netlify.

## Important Notes
- ✅ Frontend is now environment-aware
- ✅ No more hardcoded localhost URLs
- ✅ CORS must be enabled on your backend API
- ✅ The backend should accept requests from your Netlify domain

## Troubleshooting
If your API calls fail after deployment:
1. Check that `VITE_API_BASE_URL` is correctly set on Netlify
2. Verify CORS headers are configured on your backend
3. Check browser console for exact error messages
4. Ensure the backend API is accessible from your Netlify domain

## Next Steps
1. Get your production backend API URL
2. Update `VITE_API_BASE_URL` in `.env.production`
3. Choose a deployment method above and deploy!
