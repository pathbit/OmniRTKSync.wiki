# OmniRTKSync

**OmniRoute Universal Token & Connection Synchronizer** — a high-availability guardian for
[OmniRoute](https://github.com/diegosouzapw/OmniRoute) gateways. It keeps OAuth accounts alive, heals
credential formats the gateway cannot read, clears stale rate-limit locks, and reports exactly
why each connection was or was not renewed.

The source of these guides is [`docs/wiki/`](https://github.com/pathbit/OmniRTKSync/tree/main/docs/wiki) in the main repository. Open a pull request there to update the guides. GitHub Actions republishes them when changes reach `main` after the Wiki has been initialized.

---

## Pages

| Page | What it covers |
| :--- | :--- |
| [Installation](https://github.com/pathbit/OmniRTKSync/wiki/Installation) | Docker Compose and local virtual environment |
| [Docker Deployment](https://github.com/pathbit/OmniRTKSync/wiki/Docker-Deployment) | Docker run, Compose, Headroom, Caveman, Tunnel, Tailscale |
| [Configuration](https://github.com/pathbit/OmniRTKSync/wiki/Configuration) | Every environment variable — the full headless contract |
| [Dashboard](https://github.com/pathbit/OmniRTKSync/wiki/Dashboard) | The server-rendered panel, language switcher, cron logs |
| [Authentication](https://github.com/pathbit/OmniRTKSync/wiki/Authentication) | Credentials, headless mode, break-glass recovery |
| [Single Sign-On](https://github.com/pathbit/OmniRTKSync/wiki/Single-Sign-On) | Identity-provider sign-in and recovery for the dashboard |
| [Logging](https://github.com/pathbit/OmniRTKSync/wiki/Logging) | Persistent file log, rotation, 30-day retention |
| [Architecture](https://github.com/pathbit/OmniRTKSync/wiki/Architecture) | How the sync engine talks to the OmniRoute database |
| [Remote Access](https://github.com/pathbit/OmniRTKSync/wiki/Remote-Access) | Tunnel, Tailscale, and what has to be on before either |
| [Egress Testing](https://github.com/pathbit/OmniRTKSync/wiki/Egress-Testing) | A bench that proves where the traffic actually leaves from |
| [Egress and Multi-Session](https://github.com/pathbit/OmniRTKSync/wiki/Egress-And-Multi-Session) | Why several accounts sharing one outbound address is the risk, and what the gateway models |
| [Licensing and Capacity](https://github.com/pathbit/OmniRTKSync/wiki/Licensing-And-Capacity) | How many subscriptions for how many developers — the formula, the measured demand, and the divisor nobody publishes |
| [Troubleshooting](https://github.com/pathbit/OmniRTKSync/wiki/Troubleshooting) | Concrete symptoms and what they actually mean |
| [Upstream Fixes](https://github.com/pathbit/OmniRTKSync/wiki/Upstream-Fixes) | Bugs found in the gateways and the patches sent upstream |

---

## What it does

**Credential format healing.** OmniRoute keeps `expires_at` in a TEXT column and reads it with
`new Date(...)`. A value in a shape that parser rejects silently stops the gateway's proactive
refresh for that connection, and the account 401s until someone re-authenticates by hand.
OmniRTKSync writes ISO-8601 there, the gateway's own native format.

**Proactive OAuth renewal.** Google Antigravity and Gemini CLI tokens are refreshed before they
expire, using a configurable margin (`REFRESH_MARGIN`, default 15 minutes). Credentials found on
the host (`~/.gemini/`, `~/.config/antigravity/`) are picked up and synced into the gateway.

**Rate-limit unlocking.** Expired `rateLimitedUntil` locks and stale `modelLock_*` entries are
removed, and `backoffLevel` is reset, so a connection stops being skipped once its cooldown has
actually passed.

**Local provider health.** Ollama, vLLM, LM Studio and any OpenAI-compatible local instance are
probed for their model catalog. A local instance that stops answering is marked `unreachable`
instead of being assumed healthy.

**Server-rendered dashboard.** Port `9090` inside the container (published on `9092`), bound to
loopback. The page is assembled on the server with the data already embedded — the browser never
queries the SQLite database.

---

## The sibling project

If you run the original [9Router](https://github.com/decolua/9router) instead of OmniRoute, use
[9RTKSync](https://github.com/pathbit/9RTKSync), which targets that gateway's JSON-column
schema. The two projects share the same dashboard, logging, authentication and configuration
contract; only the database layer and the provider set differ.

Both synchronizers listen on **port 9090 inside their container**. The published host ports
differ so they can run side by side: `9091` for 9RTKSync, `9092` for OmniRTKSync.

---

## Signing in to the dashboard

| | |
| :--- | :--- |
| **Address** | `http://localhost:9092` |
| **User** | `admin` — or whatever `DASHBOARD_USER` says |
| **Password** | the value you set in `DASHBOARD_PASSWORD` |

There is **no factory password**: a fixed one shipped in an image is public the
moment the image is. Set yours in `.env` before bringing the stack up.

Brought it up without setting one? The container generated a recovery
credential on first boot — read it and sign in as `admin`, then set a real
password on the screen:

```bash
docker exec omnirtk-sync cat /app/data/.dashboard_recovery
```

Full detail in [Authentication](https://github.com/pathbit/OmniRTKSync/wiki/Authentication).

## License

MIT — see [LICENSE](https://github.com/pathbit/OmniRTKSync/blob/main/LICENSE).

Built by [Pathbit](https://pathbit.co/).
