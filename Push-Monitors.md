# Push monitors (heartbeat)

A push monitor waits for calls. If no call arrives within the interval, it goes DOWN and alerts.

Use it for:

- Cron jobs and backups ("did the job run?")
- A server that hosts a probe ("is the server itself alive?")

## 1. Create the monitor

**New monitor**:

| Field | Value |
|---|---|
| Type | Push |
| Name | `Lab server heartbeat` |
| Interval | `60` (same as how often the job calls) |
| Retries before DOWN | `1` |

Save, then copy the **Push URL** from the monitor page. The token is the part after `/push/`.

## 2. Call it

```bash
curl -fsS -m 10 "https://uptime.example.com/api/public/push/<push-token>?status=up&msg=OK" > /dev/null
```

Test once by hand. The answer is `{"ok":true}` and the monitor turns Up.

### Linux cron (every minute)

```bash
* * * * * curl -fsS -m 10 "https://uptime.example.com/api/public/push/<push-token>?status=up&msg=OK" > /dev/null
```

### NAS task scheduler (for example Synology DSM)

1. **Control Panel > Task Scheduler > Create > Scheduled Task > User-defined script**.
2. **Schedule**: Daily, start `00:00`, tick **Continue running within the same day**, repeat every 1 minute (or 5), last run `23:59`.
3. **Task Settings**: paste the curl command.
4. Monitor interval: `60` for 1 minute, `300` for 5 minutes.

## Options

| Parameter | Use |
|---|---|
| `status=down` | Report a failure right away |
| `msg=...` | Text shown in history and alerts |
| `ping=123` | Response time in ms (leave it out if you have none; an empty value is rejected) |

## Errors

| Error | Cause |
|---|---|
| 404 `Unknown push token` | Wrong token, or the monitor is not of type Push. Copy the Push URL again |
| 422 | Empty or invalid parameter, for example `&ping=` without a number |

Keep the push URL private: anyone who has it can mark the monitor as up.
