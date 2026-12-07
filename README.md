# CRYPTO RECOVER AI

A web dashboard for public blockchain research and safe organization of wallet-recovery clues.

## Current status
- Neon Auth email/password sign-in, sign-up, sign-out, and session proxy routes.
- Authenticated dashboard with Overview, Wallet Discovery, Transaction History, Token Discovery, Lost Wallet Clues, Recovery Cases, Scan History, Reports, Account Settings, Subscription, and Security.
- Local file selection stays in the browser. It does not upload selected files.
- Local case notes are browser-only and are not synced.
- Blockchain trace, transaction history, token providers, server-side case storage, report generation, and subscriptions are placeholders until their backend services are connected and tested.

## Run
Deploy on Vercel with `NEON_AUTH_BASE_URL` configured. The existing project also uses `DATABASE_URL` for future persistent features.

## Security
Never enter or store seed phrases, private keys, passwords, or OTPs in this application. This product cannot reverse transfers or derive lost private keys.
