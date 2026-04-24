# 🌶️ Chaat Corner — Setup Guide

## 1. Install dependencies
```bash
npm install
```

## 2. Set your UPI ID  ⚠️ Required for QR payments
Open `public/index.html` and find line:
```js
const UPI_ID = 'chaatcorner@upi';   // ← replace this
```
Change it to your actual UPI ID, e.g.:
- `yourname@paytm`
- `yourname@okaxis`
- `yourname@ybl`

## 3. (Optional) Change admin password
In `server.js`, line 17:
```js
const ADMIN_PASSWORD = 'admin123';  // ← change this
```

## 4. Start the server
```bash
node server.js
```

## 5. Open in browser
- **Customer menu:** http://localhost:3000
- **Admin panel:** http://localhost:3000/admin.html

---

## Payment methods
- **QR / UPI** — customer scans the generated QR and pays via any UPI app (PhonePe, GPay, Paytm, etc.)
- **Cash on Delivery (COD)** — customer pays cash when food is ready

> Both buttons only work when the server is running (`node server.js`).
