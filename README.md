# cobalt-keepalive

Scheduled GitHub Actions keep-alive (`.github/workflows/ping.yml`) has been disabled.
The Cobalt Discord bot (`cobalt_discord_bot/bot.py`) includes a built-in keep-alive loop (`RENDER_EXTERNAL_URL/health` every 9 minutes) and can optionally be monitored externally via `cron-job.org` / `UptimeRobot` (`GET https://cobalt-discord-bot.onrender.com/health` every 10 minutes).
