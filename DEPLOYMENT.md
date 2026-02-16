# UMKM Marketplace - Deployment Guide

## Prerequisites

- Node.js 18+ installed
- Supabase account
- Vercel account
- Google Cloud Console account (for OAuth)

## Step-by-Step Deployment

### 1. Create Supabase Project

1. Go to [https://supabase.com](https://supabase.com) and sign in
2. Click "New Project"
3. Enter project name: `umkm-marketplace`
4. Choose region closest to your target audience
5. Wait for project to be created

### 2. Run Database Schema

1. In Supabase Dashboard, go to "SQL Editor"
2. Click "New Query"
3. Copy and paste the entire content from `supabase/schema.sql`
4. Click "Run" to execute the SQL

### 3. Setup Google OAuth

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Go to "APIs & Services" > "Credentials"
4. Click "Create Credentials" > "OAuth client ID"
5. Configure OAuth consent screen:
   - User Type: External
   - App name: UMKM Marketplace
   - User support email: your-email
   - Developer contact: your-email
6. Create OAuth client ID:
   - Application type: Web application
   - Name: UMKM Marketplace
   - Authorized redirect URIs:
     - `http://localhost:5173/auth/callback` (for local)
     - `https://your-domain.vercel.app/auth/callback` (for production)
7. Copy Client ID and Client Secret

### 4. Configure Supabase Auth

1. In Supabase Dashboard, go to "Authentication" > "Providers"
2. Find "Google" and enable it
3. Paste Client ID and Client Secret from Google Cloud Console
4. Save changes

### 5. Setup Environment Variables

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Fill in your Supabase credentials:
   ```
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```

   Get these from: Supabase Dashboard > Settings > API

### 6. Test Local Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

Open http://localhost:5173 and test:
- Google login
- Browse stores and products
- Add to cart
- Checkout process
- View invoice

### 7. Deploy to Vercel

#### Option A: Using Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy
vercel
```

#### Option B: Using Vercel Dashboard

1. Go to [https://vercel.com](https://vercel.com) and sign in
2. Click "Add New Project"
3. Import your GitHub repository or upload files
4. Configure build settings:
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Add environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
6. Click "Deploy"

### 8. Update Google OAuth Redirect URI

After deployment, update Google OAuth redirect URI:

1. Go to Google Cloud Console > Credentials
2. Edit your OAuth client ID
3. Add production redirect URI:
   - `https://your-domain.vercel.app/auth/callback`
4. Save changes

### 9. Create Sample Data (Optional)

To create the sample seller and store:

1. Sign up with Google using email: `kedaisalma@example.com`
2. In Supabase SQL Editor, run:
   ```sql
   UPDATE users SET role = 'seller' WHERE email = 'kedaisalma@example.com';
   
   UPDATE stores SET owner_id = (
     SELECT id FROM users WHERE email = 'kedaisalma@example.com'
   ) WHERE slug = 'kedai-salma';
   ```

### 10. Production Checklist

- [ ] Database schema deployed
- [ ] Google OAuth configured
- [ ] Environment variables set in Vercel
- [ ] RLS policies enabled
- [ ] Sample data created (optional)
- [ ] Test all features
- [ ] Custom domain configured (optional)

## Troubleshooting

### Common Issues

1. **Google Login Not Working**
   - Check redirect URIs in Google Cloud Console
   - Verify Client ID and Secret in Supabase

2. **Database Errors**
   - Ensure all SQL commands executed successfully
   - Check RLS policies

3. **Build Failures**
   - Verify Node.js version (18+)
   - Check all dependencies installed

## Project Structure

```
app/
├── src/
│   ├── components/     # Reusable components
│   ├── hooks/         # Custom React hooks
│   ├── lib/           # Utilities and configs
│   ├── pages/         # Page components
│   ├── types/         # TypeScript types
│   └── App.tsx        # Main app component
├── supabase/
│   └── schema.sql     # Database schema
├── .env.example       # Environment template
└── DEPLOYMENT.md      # This file
```

## Support

For issues and questions:
- Check Supabase documentation: https://supabase.com/docs
- Check Vercel documentation: https://vercel.com/docs
- Check Vite documentation: https://vitejs.dev/guide
