# Chowcini Racing Mail — V5.4

Rapid-start README (copy-paste friendly). This repo contains the Landing page, Dashboard, VIP Dashboard (reversed theme), Admin panel, role-based routing (standard / vip / admin), SendGrid daily email tips script, and PayPal subscription flow. Built with Node.js + Express + SQLite. Deploy guides for Render (backend) + Vercel (frontend) included.

## What's included
- Landing page (Poppins font, gold #d4af37 + green branding)
- User Dashboard (standard)
- VIP Dashboard (reversed theme)
- Admin Panel (manage users, tips, subscriptions)
- Role-based routing (standard, vip, admin)
- PayPal subscription integration (stubs)
- SendGrid daily email tips script (stub)
- SQLite database migrations + seed script
- .env.example and simple install scripts

## Quick start (copy & paste)
```bash
git clone <your-repo-url> chowcini-v5.4
cd chowcini-v5.4
cp .env.example .env
npm install
npm run migrate
npm run seed
npm run dev
# open http://localhost:3000
```

Admin seeded: admin@example.com / changeme123

## Notes
- Replace keys in .env
- PayPal & SendGrid code are stubs ready to connect to real credentials
