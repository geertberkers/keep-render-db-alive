# Keep Render PostgreSQL Database Alive

This repository contains a GitHub Actions workflow that **pings a Render-hosted PostgreSQL database once a day** to prevent it from being automatically deleted due to inactivity. Update the cronjob.

---

## Why?

Render's free PostgreSQL databases are **automatically deleted after 30 days of inactivity**. To avoid losing your data, this workflow runs a simple query daily to keep the database active.

---

## How it works

- The GitHub Action runs every day at 03:00 UTC.
- It connects to the PostgreSQL database using the connection string stored securely as a GitHub Secret (`RENDER_DB_URL`).
- Executes a harmless query: `SELECT NOW();` to keep the database “alive”.

---

## Setup

1. Create a GitHub repository and add this workflow file under `.github/workflows/ping-db.yml`.
2. Add your Render PostgreSQL connection string as a secret named `RENDER_DB_URL` in your repo settings.
3. The workflow will run automatically every day, keeping your database active.

---

## Notes

- Make sure your connection string includes the correct database name.
- You can manually trigger the workflow from the GitHub Actions tab if needed.
- This workflow helps keep your free Render PostgreSQL instance from being deleted due to inactivity.

---

## License

This repository is provided as-is without warranty. Use at your own risk.

---

*Maintained by [geertberkers]*
