# GOJO GUILD GLORY — Multi-page frontend

## Pages
- index.html — Home
- packages.html — Package selection
- order.html — Guild details form
- payment.html — Razorpay Checkout
- my-orders.html — Local order history
- how-it-works.html, faq.html, support.html, about.html
- privacy.html, terms.html, refund.html
- success.html, failed.html

## Packages
1. 1 Token • 4 Bots — 60K Glory — ₹60
2. 2 Tokens • 8 Bots — 130K Glory — ₹110
3. 4 Tokens • 16 Bots — 280K Glory — ₹200
4. 7 Level Max Guild Max Glory — ₹480

## Before production
1. Add Razorpay Key ID in assets/app.js.
2. Implement and configure a secure backend endpoint in CONFIG.backendOrderEndpoint.
3. Backend must create/verify Razorpay orders and verify signatures/webhooks before marking an order paid.
4. Send Telegram admin/customer notifications from the backend. Never place Telegram Bot Token or Razorpay Secret Key in frontend files.
5. Replace template policy text with the store's final policies.
6. My Orders currently uses localStorage; connect a backend database for cross-device and persistent order history.

This is a frontend starter. Secure payment verification and Telegram notifications are not active until the backend is implemented.
