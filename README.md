# FilmCraft PR #2614 watcher

A scheduled GitHub Actions workflow that reports the status of
[storytold/filmcraft#2614](https://github.com/storytold/filmcraft/pull/2614) to Discord,
so the notification arrives even when the author's computer is off.

- Runs every 10 minutes (GitHub may delay scheduled runs).
- Posts once when the PR is merged or closed, then creates the `pr-2614-notified` branch so it
  never repeats.
- `DISCORD_WEBHOOK` is stored as an Actions secret, never in this repository.
- Run it manually from the Actions tab with **Send a test message** checked to verify delivery.
