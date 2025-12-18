# StudyDrip Deployment Guide

## Overview
This guide will help you deploy StudyDrip to production. The application is ready to deploy with all features including PayPal payment integration.

## Prerequisites
- Node.js 18+ installed
- A Supabase account (already configured)
- A PayPal Business account
- A hosting platform account (Vercel, Netlify, or similar)

## Quick Start

### 1. Environment Variables

Your `.env` file should contain:

```env
VITE_APP_ID=app-8asuvg4tt91f
VITE_SUPABASE_URL=https://znwuvvdpacokfdgeqvec.supabase.co
VITE_SUPABASE_ANON_KEY=<your-anon-key>
VITE_GEMINI_API_KEY=<your-gemini-key>
```

### 2. Build the Application

```bash
npm install
npm run build
```

This creates a `dist` folder with your production-ready application.

## Deployment Options

### Option 1: Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Configure Environment Variables**
   - Go to your Vercel project dashboard
   - Navigate to Settings → Environment Variables
   - Add all variables from your `.env` file

4. **Set Production Domain**
   - Update `APP_URL` in Supabase Edge Function secrets
   - Update PayPal return URLs

### Option 2: Netlify

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Deploy**
   ```bash
   netlify deploy --prod
   ```

3. **Configure Environment Variables**
   - Go to Site Settings → Environment Variables
   - Add all variables from your `.env` file

### Option 3: Custom Server

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Serve the dist folder**
   ```bash
   npm install -g serve
   serve -s dist -p 3000
   ```

3. **Use a reverse proxy (nginx/Apache)**
   - Configure SSL certificate
   - Point domain to your server
   - Set up reverse proxy to port 3000

## Post-Deployment Checklist

### 1. Update Supabase Configuration

- [ ] Update `APP_URL` in Edge Function secrets
- [ ] Verify Edge Functions are deployed
- [ ] Test database connections
- [ ] Check RLS policies are active

### 2. Configure PayPal

- [ ] Follow `PAYPAL_SETUP.md` guide
- [ ] Update return URLs to production domain
- [ ] Switch from Sandbox to Live mode
- [ ] Test payment flow

### 3. Security

- [ ] Enable HTTPS (SSL certificate)
- [ ] Configure CORS in Supabase
- [ ] Set up rate limiting
- [ ] Enable Supabase Auth email verification
- [ ] Review RLS policies

### 4. Performance

- [ ] Enable CDN for static assets
- [ ] Configure caching headers
- [ ] Optimize images
- [ ] Enable compression

### 5. Monitoring

- [ ] Set up error tracking (Sentry, etc.)
- [ ] Configure analytics (Google Analytics, etc.)
- [ ] Monitor Supabase usage
- [ ] Set up uptime monitoring

## Domain Configuration

### Custom Domain Setup

1. **Purchase a domain** (e.g., studydrip.com)

2. **Configure DNS**
   - Add A record pointing to your hosting provider
   - Or add CNAME record for Vercel/Netlify

3. **Update Environment Variables**
   ```
   APP_URL=https://yourdomain.com
   ```

4. **Update PayPal Settings**
   - Return URL: `https://yourdomain.com/premium/success`
   - Cancel URL: `https://yourdomain.com/premium`

## Testing in Production

### 1. Authentication Flow
- [ ] Sign up new user
- [ ] Verify email confirmation
- [ ] Complete onboarding
- [ ] Test login/logout

### 2. Core Features
- [ ] AI Chat functionality
- [ ] PDF upload and analysis
- [ ] Study guide generation
- [ ] Flashcards creation
- [ ] Quiz generation
- [ ] Brain games (all 4 games)

### 3. Payment Flow
- [ ] Subscribe to Premium
- [ ] Complete PayPal payment
- [ ] Verify Premium access granted
- [ ] Test game access (unlimited)
- [ ] Test subscription cancellation

### 4. Mobile Responsiveness
- [ ] Test on mobile devices
- [ ] Check tablet layout
- [ ] Verify touch interactions
- [ ] Test PDF upload on mobile

## Troubleshooting

### Build Errors

**Error: "Module not found"**
```bash
rm -rf node_modules package-lock.json
npm install
npm run build
```

**Error: "Out of memory"**
```bash
NODE_OPTIONS=--max-old-space-size=4096 npm run build
```

### Runtime Errors

**Supabase connection failed**
- Verify VITE_SUPABASE_URL is correct
- Check VITE_SUPABASE_ANON_KEY is valid
- Ensure RLS policies allow access

**PayPal integration not working**
- Check Edge Function logs in Supabase
- Verify PayPal credentials in secrets
- Ensure PAYPAL_MODE matches credentials (sandbox/live)

**PDF upload fails**
- Check storage bucket exists
- Verify storage policies
- Check file size limits (5MB)

## Maintenance

### Regular Tasks

**Weekly:**
- Monitor error logs
- Check payment transactions
- Review user feedback

**Monthly:**
- Update dependencies
- Review security patches
- Analyze usage metrics
- Backup database

**Quarterly:**
- Rotate API keys
- Review and optimize costs
- Update documentation
- Plan new features

## Scaling Considerations

### Database
- Monitor Supabase usage
- Upgrade plan if needed
- Optimize queries
- Add indexes for performance

### Storage
- Monitor PDF storage usage
- Implement cleanup for old files
- Consider CDN for static assets

### Edge Functions
- Monitor invocation count
- Optimize function performance
- Consider caching strategies

## Support & Resources

### Documentation
- Supabase Docs: https://supabase.com/docs
- PayPal Developer: https://developer.paypal.com/docs
- Vite Docs: https://vitejs.dev/guide/

### Community
- Supabase Discord: https://discord.supabase.com
- PayPal Developer Forum: https://www.paypal-community.com/

## Rollback Plan

If deployment fails:

1. **Revert to previous version**
   ```bash
   vercel rollback  # or netlify rollback
   ```

2. **Check logs**
   - Review build logs
   - Check runtime errors
   - Verify environment variables

3. **Fix issues locally**
   - Test thoroughly
   - Run `npm run lint`
   - Verify build succeeds

4. **Redeploy**
   ```bash
   vercel --prod  # or netlify deploy --prod
   ```

## Success Metrics

Track these metrics post-deployment:

- User sign-ups
- Premium conversion rate
- Payment success rate
- PDF uploads
- Game plays
- Chat sessions
- Error rate
- Page load time
- Mobile vs desktop usage

## Next Steps

After successful deployment:

1. **Marketing**
   - Create landing page content
   - Set up social media
   - Plan launch campaign

2. **User Feedback**
   - Add feedback form
   - Monitor user behavior
   - Collect testimonials

3. **Feature Development**
   - Plan roadmap
   - Prioritize features
   - Schedule updates

4. **Growth**
   - Analyze metrics
   - Optimize conversion
   - Scale infrastructure

---

**Congratulations!** 🎉 Your StudyDrip application is now ready for production deployment!
