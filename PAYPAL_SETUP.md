# PayPal Integration Setup Guide

## Overview
StudyDrip now includes PayPal subscription integration for Premium memberships ($25/month). This guide will help you configure PayPal to accept payments.

## Prerequisites
- A PayPal Business account (or create one at https://www.paypal.com/business)
- Access to your Supabase project dashboard

## Step 1: Create PayPal App

1. Go to https://developer.paypal.com/dashboard/
2. Log in with your PayPal Business account
3. Click "Apps & Credentials"
4. Under "REST API apps", click "Create App"
5. Enter app name: "StudyDrip"
6. Click "Create App"
7. Copy your **Client ID** and **Secret** (you'll need these later)

## Step 2: Create Subscription Plan

1. In PayPal Developer Dashboard, go to "Products & Pricing"
2. Click "Create Product"
   - Product name: "StudyDrip Premium"
   - Product type: "Service"
   - Category: "Education"
3. Click "Create Plan"
   - Plan name: "StudyDrip Premium Monthly"
   - Billing cycle: Monthly
   - Price: $25.00 USD
   - Setup fee: $0.00
4. Save the plan and copy the **Plan ID** (starts with "P-")

## Step 3: Configure Supabase Environment Variables

1. Go to your Supabase project dashboard: https://supabase.com/dashboard/project/znwuvvdpacokfdgeqvec
2. Navigate to "Project Settings" → "Edge Functions" → "Secrets"
3. Update the following secrets with your actual PayPal credentials:

```
PAYPAL_CLIENT_ID=<Your PayPal Client ID>
PAYPAL_CLIENT_SECRET=<Your PayPal Secret>
PAYPAL_PLAN_ID=<Your Plan ID from Step 2>
PAYPAL_MODE=sandbox  (change to "live" when ready for production)
APP_URL=<Your deployed app URL>
```

### How to Update Secrets:
- Click on each secret name
- Click "Edit"
- Paste your actual value
- Click "Save"

## Step 4: Test in Sandbox Mode

1. Create a PayPal Sandbox account at https://developer.paypal.com/dashboard/accounts
2. Create a test buyer account
3. Use the test buyer credentials to test the subscription flow
4. Verify the subscription appears in your PayPal Sandbox dashboard

## Step 5: Go Live

Once testing is complete:

1. Switch to Live credentials:
   - Get Live Client ID and Secret from PayPal Dashboard (toggle from Sandbox to Live)
   - Create a Live subscription plan
   - Update Supabase secrets with Live credentials
   - Change `PAYPAL_MODE` to `live`

2. Update `APP_URL` to your production domain

## Payment Flow

### User Journey:
1. User clicks "Subscribe with PayPal" on Premium page
2. User is redirected to PayPal to approve subscription
3. After approval, user returns to `/premium/success`
4. Subscription is activated and user gains Premium access

### Backend Process:
1. Edge Function creates PayPal subscription
2. User approves on PayPal
3. PayPal redirects back with subscription ID
4. Database is updated with subscription details
5. User's `subscription_tier` is set to "premium"

## Webhook Configuration (Optional but Recommended)

To handle subscription updates (cancellations, renewals, etc.):

1. In PayPal Dashboard, go to "Webhooks"
2. Click "Add Webhook"
3. Webhook URL: `https://znwuvvdpacokfdgeqvec.supabase.co/functions/v1/paypal-subscription`
4. Select events:
   - `BILLING.SUBSCRIPTION.ACTIVATED`
   - `BILLING.SUBSCRIPTION.CANCELLED`
   - `BILLING.SUBSCRIPTION.EXPIRED`
   - `PAYMENT.SALE.COMPLETED`
5. Save webhook

## Testing Checklist

- [ ] PayPal app created and credentials obtained
- [ ] Subscription plan created
- [ ] Supabase secrets configured
- [ ] Test subscription in Sandbox mode
- [ ] Verify subscription appears in database
- [ ] Test cancellation flow
- [ ] Verify user gets Premium access after payment
- [ ] Test return URL after PayPal approval

## Troubleshooting

### "Failed to create subscription"
- Check that PAYPAL_CLIENT_ID and PAYPAL_CLIENT_SECRET are correct
- Verify PAYPAL_MODE matches your credentials (sandbox vs live)
- Check Edge Function logs in Supabase dashboard

### "No approval URL received"
- Verify PAYPAL_PLAN_ID is correct
- Check that the plan is active in PayPal dashboard
- Review Edge Function logs for errors

### User not getting Premium access
- Check subscriptions table in Supabase
- Verify Edge Function successfully created subscription record
- Check profiles table to see if subscription_tier was updated

## Support

For PayPal-specific issues:
- PayPal Developer Support: https://developer.paypal.com/support/

For Supabase issues:
- Supabase Support: https://supabase.com/support

## Security Notes

- Never commit PayPal credentials to version control
- Always use HTTPS in production
- Regularly rotate API credentials
- Monitor subscription webhooks for suspicious activity
- Keep PayPal SDK and dependencies updated

## Database Schema

The following tables store subscription data:

### subscriptions
- Stores active subscriptions
- Links to PayPal subscription ID
- Tracks billing periods

### payment_transactions
- Records all payment events
- Audit trail for financial records
- Links to subscriptions table

## Next Steps

After setup is complete:
1. Test the full payment flow
2. Monitor the first few real transactions
3. Set up email notifications for failed payments
4. Consider adding analytics to track conversion rates
5. Plan for handling refunds and disputes
