# PureNest Customer App (Expo)

Cross-platform starter for Android and iOS.

## Run locally
1. Install Node.js LTS.
2. Run `npm install` inside `mobile-app`.
3. Run `npx expo start`.
4. Open with Expo Go or an emulator.

## Current prototype
- Premium PureNest customer interface
- Cleaning service selection
- Booking details screen
- Cash-after-cleaning payment label
- Phone and OTP screens (UI only)

## Required before live launch
- Configure Firebase Phone Authentication for real SMS OTP.
- Add a secure backend/database (e.g. Supabase) for customer profiles and bookings.
- Build and connect the admin dashboard with protected admin access.
- Configure privacy policy, terms, support details, and production app signing.

No real OTP is sent and no booking is stored in this prototype yet.