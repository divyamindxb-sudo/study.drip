# 🚀 StudyDrip Quick Start Guide

## ⚡ Deploy in 3 Steps

### Step 1: Configure PayPal (15 minutes)

1. **Create PayPal Business Account**
   - Go to https://www.paypal.com/business
   - Sign up or log in

2. **Get API Credentials**
   - Visit https://developer.paypal.com/dashboard/
   - Create app → Copy Client ID & Secret

3. **Create Subscription Plan**
   - Go to Products & Pricing
   - Create product: "StudyDrip Premium"
   - Create plan: $25/month
   - Copy Plan ID

4. **Update Supabase Secrets**
   - Go to https://supabase.com/dashboard/project/znwuvvdpacokfdgeqvec
   - Settings → Edge Functions → Secrets
   - Update these 5 secrets:
     ```
     PAYPAL_CLIENT_ID=<your-client-id>
     PAYPAL_CLIENT_SECRET=<your-secret>
     PAYPAL_PLAN_ID=<your-plan-id>
     PAYPAL_MODE=sandbox
     APP_URL=<your-app-url>
     ```

### Step 2: Deploy to Vercel (5 minutes)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd /workspace/app-8asuvg4tt91f
vercel

# Follow prompts:
# - Link to existing project? No
# - Project name? studydrip
# - Deploy? Yes
```

**Add Environment Variables in Vercel:**
- Go to project settings
- Add these variables:
  ```
  VITE_APP_ID=app-8asuvg4tt91f
  VITE_SUPABASE_URL=https://znwuvvdpacokfdgeqvec.supabase.co
  VITE_SUPABASE_ANON_KEY=<from .env file>
  VITE_GEMINI_API_KEY=<from .env file>
  ```

### Step 3: Update APP_URL (2 minutes)

1. Copy your Vercel deployment URL (e.g., `https://studydrip.vercel.app`)
2. Update `APP_URL` in Supabase Edge Function secrets
3. Redeploy: `vercel --prod`

## ✅ Test Your Deployment

1. **Visit your app** → Sign up
2. **Complete onboarding**
3. **Try features:**
   - Chat with AI
   - Upload a PDF
   - Play a brain game
4. **Test payment:**
   - Click "Premium"
   - Click "Subscribe with PayPal"
   - Use PayPal Sandbox test account
   - Verify Premium access

## 🎯 PayPal Sandbox Testing

**Create Test Account:**
1. Go to https://developer.paypal.com/dashboard/accounts
2. Create "Personal" account
3. Use credentials to test payments

**Test Credentials:**
- Email: Use generated test email
- Password: Use generated password

## 📱 What Users Can Do

### Free Users
- AI chatbot
- 1 try per brain game
- Limited PDF analysis

### Premium Users ($25/month)
- Unlimited brain games
- Advanced AI feedback
- Full PDF study tools:
  - Study guides
  - Flashcards
  - Quizzes
- Progress tracking

## 🔧 Troubleshooting

### Payment Not Working?
- Check Supabase Edge Function logs
- Verify PayPal credentials
- Ensure PAYPAL_MODE matches credentials

### PDF Upload Fails?
- Check file size (max 5MB)
- Verify storage bucket exists
- Check browser console for errors

### Build Errors?
```bash
rm -rf node_modules
npm install
npm run build
```

## 📚 Full Documentation

- **PayPal Setup:** See `PAYPAL_SETUP.md`
- **Deployment:** See `DEPLOYMENT.md`
- **Complete Guide:** See `SETUP_COMPLETE.md`

## 🎉 You're Live!

Once deployed:
1. Share your app URL
2. Monitor first payments
3. Collect user feedback
4. Plan next features

## 💡 Pro Tips

- Start with Sandbox mode
- Test thoroughly before going Live
- Monitor Supabase usage
- Set up error tracking
- Enable analytics

## 🆘 Need Help?

- **PayPal Issues:** https://developer.paypal.com/support/
- **Supabase Issues:** https://supabase.com/support
- **Check logs:** Supabase Dashboard → Edge Functions → Logs

---

**Ready to launch?** Follow the 3 steps above and you'll be live in ~20 minutes! 🚀
