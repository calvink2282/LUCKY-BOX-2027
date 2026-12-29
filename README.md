# LUCKY BOX 2027

Telegram Mini App prototype: free daily roulette, free boxes, virtual collectible items and a gaming-style interface.

## Current stage

This is a **frontend prototype**. Rewards and balances are demo-only and stored in the browser. They are not real Telegram Gifts, Stars, cash, or transferable assets.

## Deploy with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions**.
3. Pushes to `main` will run the deployment workflow.
4. After the workflow succeeds, the Pages URL will appear in Settings → Pages.

## Telegram setup

1. Create a bot with [@BotFather](https://t.me/BotFather).
2. Set the Mini App URL to the deployed HTTPS Pages URL using BotFather.
3. Never put the bot token in frontend code or commit it to Git.

## Planned production architecture

- Frontend: GitHub Pages.
- Backend: FastAPI hosted separately.
- Database: PostgreSQL.
- Telegram identity: validate raw `initData` on the backend; never trust `initDataUnsafe` for authorization.
- Telegram Stars: create invoices and verify successful payments on the backend.
- Telegram Gifts: retrieve available gifts and send gifts only from the backend using the official Bot API.

## Important

The current prototype uses local browser storage and client-side random selection. It is not secure for competitive play or real-value rewards. Do not connect real payments or valuable prizes until server-authoritative balances, anti-abuse checks, payment verification, and audit logs are implemented.
