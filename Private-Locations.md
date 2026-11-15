# Private locations (probes)

Use a probe to check devices the server cannot reach, for example a router or a lab server in an office network.

Example used on this page:

| Item | Example |
|---|---|
| Location name | `Office-Lab` |
| Probe runs on | Lab server |
| Router | `10.0.0.1` |
| Lab server web UI | `http://10.0.0.20:8080` |

## 1. Add the location

1. **Settings > Private locations**, enter `Office-Lab`, click **Add location**.
2. Copy the token (shown only once).
3. Run the probe on the lab server:

```bash
docker run -d --name myappsuptime-probe --restart unless-stopped --network host \
  --sysctl net.ipv4.ping_group_range="0 2147483647" \
  -e SERVER_URL=https://uptime.example.com \
  -e PROBE_TOKEN='<probe-token>' \
  ghcr.io/thangaduraiponnusamy/myappsuptime-probe:latest
```

The location shows **Online** within a few seconds.

## 2. Add monitors

| Monitor | Type | Target | Run from |
|---|---|---|---|
| Router | Ping (or TCP port 80) | `10.0.0.1` | Office-Lab |
| Lab server | HTTP | `http://10.0.0.20:8080` | Office-Lab |

Tips:

- Set **Retries before DOWN** to 1 or 2 to avoid alerts for one lost check.
- Set the lab server monitor to **Depends on: Router**. When the router is down you get one alert, not two.
- Self-signed HTTPS certificates fail the HTTP check. Use `http://` or a **TCP port** check instead.

## 3. Alerts

| Event | Alert |
|---|---|
| Probe silent for 90 s | One alert "Private location Office-Lab" DOWN. Its monitors show PENDING |
| Probe back | One alert "Private location is reporting again" |

The alert goes to the channels of the location's monitors, so the location needs at least one monitor.

## 4. Watch the probe's own host

If the probe runs on the same server it checks, it cannot report that server as down (it stops too). Add a [push heartbeat](Push-Monitors) from that server, so the main server notices when it goes quiet.

## Troubleshooting

| Problem | Fix |
|---|---|
| All Ping monitors DOWN "No ICMP reply (... Operation not permitted)" | Older Docker: start the probe with `--sysctl net.ipv4.ping_group_range="0 2147483647"`, or update to the latest probe image |
| Location stays **Offline** | Check `SERVER_URL` (must be `https://...`) and the token: `docker logs myappsuptime-probe` |
| Device not reachable | Use `--network host` |

Security: the probe uses HTTPS and a token. The server stores only a hash of the token. **New token** stops the old probe at once.
