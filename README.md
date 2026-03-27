# Temporary Mail Service

A simple, beautiful temporary mailer web service built with **Flask**, **Supabase**, and **Cloudflare Workers**.

## Features
- ✨ Generate random temporary email addresses instantly.
- 📥 Receive emails in real-time.
- 🕒 Automatic email expiration setup (default 1 hour).
- 🔐 Secure data storage with Supabase.
- 🛠️ Scalable email ingestion using Cloudflare Workers.

## Technology Stack
- **Frontend**: HTML5, Vanilla CSS, JavaScript.
- **Backend**: Flask (Python).
- **Database**: Supabase (PostgreSQL with RLS).
- **Email Ingestion**: Cloudflare Worker (using Email Routing).

## Getting Started

### 1. Prerequisites
- Python 3.8+
- Supabase account.
- Cloudflare account with a domain for email routing.

### 2. Setup
1. Clone the repository.
2. Create a `.env` file with your Supabase credentials (see `.env.example`).
3. Run the SQL from `supabase_setup.sql` in your Supabase SQL Editor.
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Run the server:
   ```bash
   python app.py
   ```

## Cloudflare Worker Setup
Deploy the `worker.js` to a Cloudflare Worker and configure it to handle your domain's incoming emails via Cloudflare Email Routing. Make sure to set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in the worker's environment variables.

## License
MIT
