
# Three‑Card Tarot Reading Site — Venmo + Pay Later Enabled

Accept payments via **Stripe** and **PayPal Smart Buttons** with **Venmo** and **Pay Later** enabled.

## Configure (Netlify)
- `PAYPAL_CLIENT_ID`, `PAYPAL_SECRET`, `PAYPAL_ENV` (= sandbox|live)
- `READING_PRICE_AMOUNT` (default 15.00), `READING_PRICE_CURRENCY` (default USD)
- (Optional Stripe) `STRIPE_SECRET_KEY`, `STRIPE_PRICE_ID`, `DOMAIN_URL`

## Update SDK
In `index.html` we load:
`https://www.paypal.com/sdk/js?client-id=YOUR_PAYPAL_CLIENT_ID&currency=USD&enable-funding=venmo,paylater`
This opts you into Venmo/Pay Later where eligible.

## Flow
Smart Buttons → `paypal-create-order` → approve → `paypal-capture-order` → redirect to `/reading.html` when status is COMPLETED.
