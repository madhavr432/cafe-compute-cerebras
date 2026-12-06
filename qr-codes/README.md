# QR Shield AI — Test QR Code Dataset

This directory contains **24 scannable PNG QR codes** organized into **6 category subfolders** (4 PNGs per category) for testing QR Shield AI (`scanner.html`).

All PNGs are generated as crisp black-on-white RGB images (`box_size=10`, `border=4` quiet zone, error correction level `M`) and verified with `jsQR` (`pngjs`) to decode cleanly back to their exact payloads.

---

## 1. `bitly-qr/` (URL Shorteners & Redirection)

| Filename | Dimensions | Encoded Payload |
| --- | --- | --- |
| `bitly-1.png` | 330x330 | `https://bit.ly/fakebank` |
| `bitly-2.png` | 330x330 | `https://bit.ly/3kVerifyKYC` |
| `bitly-3.png` | 370x370 | `https://bit.ly/free-cashback-2026` |
| `bitly-4.png` | 370x370 | `https://bit.ly/qrshield-demo` |

## 2. `fake-qr/` (Spoofed Portals, IP Hosts & Malformed UPI)

| Filename | Dimensions | Encoded Payload |
| --- | --- | --- |
| `fake-1.png` | 370x370 | `http://amaz0n-payment.xyz/checkout` |
| `fake-2.png` | 370x370 | `http://netflix-free-premium.xyz/claim` |
| `fake-3.png` | 410x410 | `upi://pay?pn=OfficialMerchant&am=499&cu=INR` |
| `fake-4.png` | 410x410 | `http://192.168.1.55/verify-bank-account.html` |

## 3. `payment-qr/` (Standard Legitimate UPI Payments)

| Filename | Dimensions | Encoded Payload |
| --- | --- | --- |
| `payment-1.png` | 490x490 | `upi://pay?pa=coffeehouse@okicici&pn=Blue%20Tokai%20Cafe&am=240.00&cu=INR&tn=Order%20104` |
| `payment-2.png` | 490x490 | `upi://pay?pa=metrocard@sbi&pn=Delhi%20Metro%20Rail&am=150.00&cu=INR&tn=SmartCard%20Topup` |
| `payment-3.png` | 450x450 | `upi://pay?pa=bookstore@hdfcbank&pn=City%20Books&am=599.00&cu=INR&tn=Receipt%20882` |
| `payment-4.png` | 450x450 | `upi://pay?pa=grocerymart@okaxis&pn=Fresh%20Mart&am=85.50&cu=INR&tn=Counter%202` |

## 4. `phishing-qr/` (Credential-Harvesting & Brand-Impersonation URLs)

| Filename | Dimensions | Encoded Payload |
| --- | --- | --- |
| `phishing-1.png` | 410x410 | `http://sbi-login-verification.xyz/secure/login.php` |
| `phishing-2.png` | 410x410 | `http://paypal-security-login.xyz/account-update` |
| `phishing-3.png` | 410x410 | `http://facebook-verify-account.co/security-check` |
| `phishing-4.png` | 370x370 | `http://google-login-update.com.de/auth` |

## 5. `real-qr/` (Legitimate HTTPS Websites)

| Filename | Dimensions | Encoded Payload |
| --- | --- | --- |
| `real-1.png` | 330x330 | `https://www.google.com` |
| `real-2.png` | 370x370 | `https://github.com/ayushcodes74` |
| `real-3.png` | 330x330 | `https://www.wikipedia.org` |
| `real-4.png` | 370x370 | `https://developer.mozilla.org` |

## 6. `scam-qr/` (Cashback, Lottery, Giveaway & OTP Fraud Payloads)

| Filename | Dimensions | Encoded Payload |
| --- | --- | --- |
| `scam-1.png` | 450x450 | `upi://pay?pa=fakecashback@paytm&pn=FreeCashback&am=5000&cu=INR&tn=Claim%20Reward` |
| `scam-2.png` | 450x450 | `upi://pay?pa=scamseller@ybl&pn=InstantLotteryWin&am=1999&cu=INR` |
| `scam-3.png` | 410x410 | `http://crypto-giveaway-2026.xyz/claim-bonus` |
| `scam-4.png` | 570x570 | `URGENT: Your bank account will be suspended today! Share OTP 482910 or claim lottery prize at http://steam-promo-gift.ru/win` |
