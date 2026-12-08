# MILKZY Dairy Farm — Flutter starter

This is an interactive UI starter based on the MILKZY blueprint.

## Run locally
1. Install Flutter SDK and Android Studio.
2. Unzip this project.
3. In the project folder run:
   ```bash
   flutter pub get
   flutter run
   ```

## Included in this prototype
- Customer home/catalogue with sample prices from the blueprint
- Basket and demo order flow
- Morning/evening delivery pause toggles
- Subscription summary and calendar
- Profile and wallet sample balance
- Admin demo dashboard, delivery checklist and sample ledger

## Important: demo, not production
The app currently uses in-memory sample data. It does **not** yet connect to:
- OTP/SMS authentication
- Firebase/PostgreSQL database
- Real UPI/payment gateway or wallet ledger
- Google Maps address pin
- Push notifications / WhatsApp Business API
- PDF receipts, cloud backups or production admin permissions

Before launch, implement secure backend APIs, verified payment webhooks, access controls, audit logs, real customer consent and data backups. Replace sample prices and sample admin figures with approved business data.
