# Market watch

Publishes the market watch site at https://echirileac.github.io/market-watch/ (GitHub Pages).

This repository only runs the scheduled refreshes and hosts the site. The code is kept in a private repository and read by the workflows with the `CODE_TOKEN` secret. While the site is password-locked, its data files are published encrypted.

- `watchlist.json`: the markets shown on the site. Changed from the site (it opens an issue here, which the **Watchlist change** workflow applies; only the repository owner's requests count).
- **Settings → Secrets and variables → Actions** holds the API keys, the Telegram bot, the site password and `CODE_TOKEN`.
- `CODE_TOKEN` is a fine-grained token with *Contents: Read-only* on the code repository. If refreshes fail with "Code token", create a new one and replace the secret.
