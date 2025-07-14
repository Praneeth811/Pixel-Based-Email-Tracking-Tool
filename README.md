# Email Tracker with Pixel, IP Logger & Dashboard

This project allows you to track when a recipient opens your email by embedding a 1x1 invisible pixel image. The system logs the recipient's IP address, email ID, timestamp (in IST), and open count. A real-time dashboard shows logs and allows CSV export.

>  Gmail-based sending enabled using SMTP and App Password.

---

##  Features

-  1x1 tracking pixel for email opens
-  Logs:
  - Email ID
  - Timestamp (in IST)
  - IP Address
  - Open count
-  Realtime Dashboard (`/dashboard`)
-  CSV Export (`/export`)
-  Hosted via ngrok (auto-tunnel on Colab)

---

## Requirements

- `Flask`
- `pyngrok`
- `pytz`
- `requests`

Install with:

```bash
pip install flask pyngrok pytz requests
