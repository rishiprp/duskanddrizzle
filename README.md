# Dusk & Drizzle – Stall Management System

A mobile-first web app (installable as a phone app) for running a food and beverage stall. Take customer orders quickly, record expenses, and see sales, profit and trends in real time.

Built for a real stall, **Dusk & Drizzle**, in Vadodara, India. Amounts are in ₹ and dates are shown as DD/MM/YYYY.

## Features

- **Secure admin login** – all business data sits behind a password.
- **Fast order entry** – tap product photo cards, adjust quantities, add a discount, choose Cash / UPI / Other, and optionally add a customer name and note. Duplicate submissions are prevented.
- **Order History** – search by order number, filter by date, remove an order, print a receipt, export CSV, and see the total of all listed orders. Order numbers always run 1, 2, 3… and renumber automatically when an order is removed.
- **Products** – add, edit, hide or delete products, with photo, category, selling price and cost price. Nothing is hard-coded.
- **Expenses** – record expenses by category (raw materials, fruits, packaging, rent and more).
- **Dashboard** – sales, orders, expenses, net profit, items sold, average order value, best seller, profit % and expense %, with sales vs expenses and daily profit charts. Filter by today, yesterday, this week, this month, this year or a custom range.
- **Installable** – works as a Progressive Web App, so it can sit on a phone's home screen and open full screen.

## Tech stack

| Part | Technology |
|---|---|
| Backend | Python, FastAPI |
| Database | PostgreSQL (Neon free tier) |
| Frontend | Plain HTML, CSS and JavaScript, Chart.js |
| Hosting | Render (free web service) |

## Project structure

```
main.py             FastAPI backend (API, database, login)
requirements.txt    Python dependencies
render.yaml         Render deployment blueprint
static/
  index.html        The whole frontend
  manifest.json     PWA manifest
  sw.js             Service worker
  icon-192.png, icon-512.png
```

## Environment variables

| Name | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (required) |
| `ADMIN_PASSWORD` | Admin login password. **Always set this.** If unset, the default is insecure. |
| `ADMIN_USER` | Admin username (default `admin`) |
| `SECRET_KEY` | Secret used to sign login tokens (Render generates one) |

Never commit these values to the repository.

## Run locally

You need Python 3.12+ and a PostgreSQL database (a free [Neon](https://neon.tech) database works).

```bash
pip install -r requirements.txt
export DATABASE_URL="postgresql://user:password@host/dbname?sslmode=require"
export ADMIN_PASSWORD="choose-a-strong-password"
export SECRET_KEY="any-long-random-text"
uvicorn main:app --reload
```

On Windows PowerShell, set variables with `$env:DATABASE_URL = "..."` instead of `export`.

Open http://localhost:8000 and sign in as `admin`.

## Deploy (free)

1. Create a free database at [neon.tech](https://neon.tech) and copy its connection string.
2. Push this project to a **private** GitHub repository.
3. On [render.com](https://render.com) choose **New → Blueprint**, select the repository, and enter `DATABASE_URL` and `ADMIN_PASSWORD`.
4. When it is live, open the link in Chrome on your phone and choose **Install app**.

The free Render plan sleeps after about 15 minutes of inactivity, so the first load can take up to a minute. Data stays safe in Neon.

## Roadmap

- Inventory and recipe-based stock deduction
- Daily closing report
- Dedicated Profit & Loss and Business Growth pages (week/month/year comparisons)
- PDF and Excel report export
- Edit orders and expenses
- Settings page and database backup

## Notes

This is a small personal project and has not had a formal security review. Use a strong admin password and keep the database connection string private.
