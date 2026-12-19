# Index Premium Desk website

Static website (HTML/CSS/JS) + Supabase (database & login) + Netlify (hosting).

Pages: index, services, track-record, terms, about (public) · client.html (login, full trade log) · admin.html (daily trade entry, client approval).

Setup order: 1) Supabase  2) edit js/config.js  3) GitHub  4) Netlify  5) make yourself admin.
Database files are in /supabase: run 1_schema.sql first, then 2_seed_trades.sql (your existing 5 lakh log).
