# Flask Auth (sqlite3) - Google OAuth + Email Login + Forgot/Reset Password

## Features
- Email/password registration & login (werkzeug hashing)
- Google OAuth login (Authlib)
- Forgot password: sends time-limited reset link via email (itsdangerous)
- Reset password page
- Uses built-in sqlite3 (no SQLAlchemy) — compatible with Python 3.14
- Simple Jinja2 templates (Bootstrap 5 CDN)

## Quick start
1. Extract the ZIP.
2. Create and activate a virtualenv (recommended):
   - Windows (PowerShell):
     ```powershell
     py -3.10 -m venv venv    # or use your python if 3.10/3.11 installed
     venv\Scripts\Activate.ps1
     ```
   - If you want to use your Python 3.14, it is supported for this sqlite version as well.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Copy `.env.example` → `.env` and fill values (MAIL_USERNAME, MAIL_PASSWORD, GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, SECRET_KEY).
5. Run the app:
   ```bash
   python app.py
   ```
   or
   ```bash
   set FLASK_APP=app.py   # Windows cmd
   $env:FLASK_APP='app.py'  # PowerShell
   flask run
   ```
6. Open `http://127.0.0.1:5000`

## Notes
- For Gmail SMTP, if your account has 2FA, create an App Password and use it for MAIL_PASSWORD.
- Set Redirect URI in Google Console to `http://127.0.0.1:5000/auth/google/callback`
- This project stores users in a simple `site.db` sqlite file (table created automatically).
- For production, use HTTPS and a proper email provider (SendGrid/SES).
