# Northstar Market

An original Flask storefront starter with product management, image/video uploads, an in-place add-to-cart confirmation, a session cart, and a demo checkout. It is not affiliated with or a copy of another shop.

Smartsupp live chat loads a third-party script on all pages; update the site's privacy and consent notices to reflect the provider's data handling.

The demo checkout does not accept payment or collect card data. When an order is submitted, its billing/delivery details and selected payment preference are stored with the order in SQLite and shown on the password-protected `/admin` page for fulfillment. The Admin navigation badge counts new orders and clears as each is marked delivered. These details are not included in invoice emails; emails contain only the item list, quantities, total, and order reference. Payment method choices are preferences only until a secure payment provider is integrated. Protect the database file and backups, use HTTPS, and configure a persistent `SECRET_KEY` and strong admin credentials before deployment.

## Run locally

1. Use Python 3.10 or later.
2. Create and activate a virtual environment, then install dependencies:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Configure required secrets in the PowerShell session:

   ```powershell
   $env:SECRET_KEY = "replace-with-a-long-random-secret"
   $env:ADMIN_USERNAME = "choose-an-admin-username"
   $env:ADMIN_PASSWORD = "choose-a-strong-password"
   ```
4. Start the server:

   ```powershell
   python app.py
   ```
5. Visit `http://127.0.0.1:5000` and sign in to `/admin/login` with the configured username and password to add products.

Set `TELEGRAM_URL` and `TIKTOK_URL` to show the contact links. To enable invoice/order-summary emails, configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM`, and `STORE_OWNER_EMAIL`. The SMTP credentials belong only in the server environment, not in source control.

Product forms accept up to 8 image/video files per product; selecting new media while editing replaces the existing gallery. Uploads are limited to 16 MB per request and common image/video formats.

For production, set a persistent random `SECRET_KEY`, set `COOKIE_SECURE=true` behind HTTPS, use a production WSGI server, and add an actual payment provider before treating an order as paid.
