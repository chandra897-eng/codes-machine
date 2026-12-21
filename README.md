# Codes

A single-page password vault with a Bombe-style machine that shows each login being scrambled and put back.

- One code opens the vault and encrypts every login (PBKDF2-SHA256, 600,000 rounds, then AES-256-GCM).
- Logins are stored encrypted in the browser that created them. They are never uploaded, and this repository contains none.
- The page makes no network requests of its own.
- A forgotten code cannot be recovered.

Run locally with `npm run dev` (needs Python 3).

Never commit your code, your logins or a scrambled backup to this repository.
