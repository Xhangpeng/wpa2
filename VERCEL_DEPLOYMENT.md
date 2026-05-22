# Vercel Deployment Guide - Western Public Academy

## Quick Start (One-Click Deployment)

1. **Push this repository to GitHub**
   ```bash
   git push -u origin main
   ```

2. **Go to Vercel**: https://vercel.com/new

3. **Import your GitHub repository**
   - Click "Import Project"
   - Select your GitHub repository
   - Vercel will auto-detect the configuration

4. **Deploy**
   - Click "Deploy"
   - Your site will be live in seconds!

## Manual Deployment Steps

### Prerequisites
- Node.js 20.x or higher
- pnpm package manager

### Build Locally
```bash
# Install dependencies
pnpm install

# Build for production
pnpm run build

# Test the build locally
pnpm run preview
```

### Deploy to Vercel CLI
```bash
# Install Vercel CLI globally
npm install -g vercel

# Deploy from project root
vercel

# For production deployment
vercel --prod
```

## Project Structure

```
western-public-academy-work/
├── client/              # React frontend source code
│   └── src/
│       ├── pages/       # Page components
│       ├── components/  # Reusable components
│       └── styles/      # Global styles
├── server/              # Express backend (optional)
├── dist/                # Build output
│   └── public/          # Static files for Vercel
├── vercel.json          # Vercel configuration
├── vite.config.ts       # Vite build configuration
└── package.json         # Dependencies and scripts
```

## Key Features

✅ **Responsive Design** - Mobile, tablet, and desktop optimized
✅ **Gallery Integration** - Lightbox gallery with image showcase
✅ **Professional UI** - Built with TailwindCSS and Radix UI
✅ **Fast Performance** - Optimized React + Vite build
✅ **SEO Ready** - Proper meta tags and structure

## Environment Variables (Optional)

If you need environment variables, add them in Vercel dashboard:
- Go to Project Settings → Environment Variables
- Add your variables
- Redeploy

## Troubleshooting

### Build Fails
- Ensure Node.js version is 20.x or higher
- Check `pnpm-lock.yaml` is committed
- Clear build cache: `vercel env pull` then `vercel`

### 404 Errors on Routes
- The `vercel.json` includes rewrites to handle SPA routing
- All routes will serve `index.html` correctly

### Images Not Loading
- Ensure all image paths are relative or absolute URLs
- Check `public/` folder is properly structured

## Support

For issues, check:
- Vercel Docs: https://vercel.com/docs
- Vite Docs: https://vitejs.dev
- React Docs: https://react.dev
