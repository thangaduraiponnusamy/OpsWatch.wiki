# Architecture

Diagram: [docs/architecture.drawio](https://github.com/thangaduraiponnusamy/MyAppsUptime/blob/main/docs/architecture.drawio) (open in [draw.io](https://app.diagrams.net)).

| Part | What it does |
|---|---|
| Server (one Docker image) | Web UI, API, scheduler, alerts, daily backup |
| Data volume `/data` | SQLite database (one file per team), secret key, backups |
| Probe (optional) | Runs checks inside another network and sends results to the server |
| Alert channels | Teams, Email, Slack, Telegram, Discord, Google Chat, ntfy, Webhook |

Connections:

- Users and public status pages use HTTPS to the server.
- The server checks internet targets directly.
- A probe only connects **out** to the server over HTTPS. No ports need to be opened in that network.
- Push monitors and Prometheus call the server.
