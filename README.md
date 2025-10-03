# Ahofama Loan - Full Package (Backend + Mobile App)

Folders:
- backend/    -> Node.js + Express server with Hubtel SMS & OTP helpers
- mobile_app/ -> Expo React Native client (App.js)

## Next steps (deploy & run)
1. Backend:
   - copy backend/.env.example to backend/.env and update values (DATABASE_URL, HUBTEL creds, WEBHOOK_BASE_URL)
   - run migrations: psql $DATABASE_URL -f migrations/create_tables.sql
   - npm install && npm start inside backend/

2. Mobile app:
   - Replace BACKEND_URL in mobile_app/App.js with your backend URL
   - Create an Expo project or use this folder: `npx expo start`

3. Webhooks:
   - Use a public HTTPS URL for WEBHOOK_BASE_URL (ngrok for testing)
   - Set PrimaryCallbackUrl in Hubtel to `${WEBHOOK_BASE_URL}/api/transactions/webhook`

## Notes
- This package uses Hubtel sandbox defaults. Replace with live Hubtel credentials to go live.
- Secure secrets and use HTTPS in production.
