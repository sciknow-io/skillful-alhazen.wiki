# Deployment: Mac Mini (Native Services)

This is the **Stage B** deployment: running Alhazen persistently on a Mac Mini using native macOS launchd daemons rather than the fully containerized VPS stack. It uses a **dual-stack architecture**: your Docker Desktop stack handles TypeDB and dashboards, while a dedicated `openclaw` user runs the AI agent stack as launchd services. This page covers that native layer — how it works, how to manage it, and everything learned debugging it.

> **Related**: [[Deployment]] for the A→B→C workflow overview and `deploy.sh` reference. [[OpenClaw Configuration]] for security hardening details.

The primary production workflow enabled by this setup is the **jobhunt forager** — running nightly via cron to discover candidates, with results delivered to Telegram for morning triage.

---

## Architecture: Dual Stack

```
<your-user> (Docker Desktop)              openclaw user (launchd daemons)
─────────────────────────────────         ──────────────────────────────
alhazen-typedb     :1729                  com.alhazen.openclaw  :18789
alhazen-hub        :8080                  com.alhazen.litellm   :4000
alhazen-dashboard  :3001                  com.alhazen.mcp       :3000
```

The openclaw services connect to the Docker services over `localhost`:
- `openclaw-gateway` → `litellm` at `http://localhost:4000`
- `alhazen-mcp` → `typedb` at `localhost:1729`
- `openclaw-gateway` → `alhazen-mcp` at `http://localhost:3000/sse`

The `openclaw` user does **not** run Docker. Docker Desktop is owned by your login user.

---

## Deploy Command

```bash
cd deploy
./deploy.sh -t localhost --target-type macmini \
  -p anthropic -m claude-sonnet-4-6 -k "$ANTHROPIC_API_KEY" \
  --telegram-token "$TELEGRAM_BOT_TOKEN" \
  --telegram-users 8339090220 \
  --ask-pass
```

Use `localhost` as the target — Ansible runs locally over `connection=local`. `--ask-pass` prompts for your sudo password.

---

## Config File Locations

| File | Path |
|------|------|
| OpenClaw config | `/Users/openclaw/.openclaw/openclaw.json` |
| LiteLLM config | `/Users/openclaw/litellm-config.yaml` |
| Secrets (keys) | `/Users/openclaw/secrets.env` |
| LiteLLM env | `/Users/openclaw/litellm.env` |
| launchd plists | `/Library/LaunchDaemons/com.alhazen.{openclaw,litellm,mcp}.plist` |
| Service logs | `/Users/openclaw/logs/{openclaw,litellm,mcp,mcp-error}.log` |

> **Note**: The OpenClaw config lives at `~openclaw/.openclaw/openclaw.json`, **not** in any Docker data directory. `update-channels.sh` and other tools must use this path when `--target-type macmini`.

---

## Service Management

The three services are managed via launchd system daemons.

### Check Status

```bash
# System-level daemons don't appear in `launchctl list` without sudo
sudo launchctl print system/com.alhazen.openclaw
sudo launchctl print system/com.alhazen.litellm
sudo launchctl print system/com.alhazen.mcp
```

Key fields to look for:
- `state = running` — healthy
- `state = spawn scheduled` — about to start (or crash-looping)
- `runs = N` — how many times it has started (high count = crash loop)
- `last exit code = N` — last termination code (0 = clean exit, non-zero = crash)

### Restart a Service

```bash
sudo launchctl kickstart -k system/com.alhazen.openclaw
sudo launchctl kickstart -k system/com.alhazen.litellm
sudo launchctl kickstart -k system/com.alhazen.mcp
```

The `-k` flag kills the current instance before restarting.

### View Logs

```bash
sudo tail -f /Users/openclaw/logs/openclaw.log
sudo tail -f /Users/openclaw/logs/litellm.log
sudo tail -f /Users/openclaw/logs/mcp-error.log   # TypeDB driver warnings appear here
```

---

## Post-Deploy Operations

### Adding Telegram Users

```bash
cd deploy

# Add a user
./update-channels.sh -t localhost --target-type macmini \
  --channel telegram --add-user 8339090220 --ask-pass

# List current users
./update-channels.sh -t localhost --target-type macmini \
  --channel telegram --list --ask-pass
```

Telegram user IDs are stored as **integers** in `allowFrom`. The `--argjson` flag in `update-channels.yml` ensures this — never pass them as strings.

### Updating the Squid Allowlist

On macmini native there is no Squid — the openclaw agent connects directly to the internet. Squid runs only on the VPS deployment.

### Checking What's Running

```bash
ps aux | grep -E 'openclaw|litellm|mcp' | grep -v grep
```

You should see:
- `openclaw-gateway` (the main agent process)
- `openclaw` (the gateway supervisor)
- `litellm` (the LiteLLM proxy)
- One or more `python` processes for the MCP server

---

## Troubleshooting

### `launchctl list | grep com.alhazen` returns nothing

System LaunchDaemons don't appear in user-level `launchctl list`. Always use:

```bash
sudo launchctl list | grep com.alhazen
# or more detail:
sudo launchctl print system/com.alhazen.mcp
```

### `launchctl bootstrap` or `launchctl load` fails with "Input/output error"

Error 5 means the service is already registered in the system domain. Use `kickstart` instead:

```bash
sudo launchctl kickstart -k system/com.alhazen.mcp
```

### MCP server crash-looping (runs = 194, exit code = 0, empty stdout)

The service starts and immediately exits cleanly. `mcp-error.log` only has TypeDB driver `SyntaxWarning` lines (harmless, from import time). The server is registered but not alive.

Fix: force a kickstart.

```bash
sudo launchctl kickstart -k system/com.alhazen.mcp
nc -zv localhost 3000   # should succeed
```

The server runs fine when started directly (`sudo -u openclaw uv run python -m skillful_alhazen.mcp.typedb_server`) — the crash is specific to how launchd first schedules it. Kickstart breaks the cycle.

### Telegram DM returns `HTTP 400 no_db_connection: No connected db`

LiteLLM requires `allow_requests_on_db_unavailable: true` in `general_settings` when running without a Postgres database. Without it, some internal authentication code paths try to reach a database and fail even when the master key matches exactly.

The template (`litellm-config.yaml.j2`) already includes this setting. To patch a running instance:

```bash
sudo python3 -c "
content = open('/Users/openclaw/litellm-config.yaml').read()
content = content.replace('  max_parallel_requests: 10', '  max_parallel_requests: 10\n  allow_requests_on_db_unavailable: true')
open('/Users/openclaw/litellm-config.yaml', 'w').write(content)
"
sudo launchctl kickstart -k system/com.alhazen.litellm
```

### Telegram DM returns `HTTP 500 Internal Server Error`

LiteLLM's authentication exception handler unconditionally imports `prisma`, which is not installed by default with `litellm[proxy]`. All requests fail with `ModuleNotFoundError: No module named 'prisma'`.

Fix: reinstall LiteLLM with prisma included:

```bash
sudo -u openclaw HOME=/Users/openclaw \
  /opt/homebrew/bin/uv tool install --force --with prisma 'litellm[proxy]'
sudo launchctl kickstart -k system/com.alhazen.litellm
```

The deploy template (`macos-native.yml`) already uses `--with prisma`.

### Browser not working (agent can't take screenshots)

The default `executablePath` in `openclaw.json.j2` is `/usr/bin/chromium-browser` (a Linux path). For macOS, it should be the full Chrome path. The template now sets this correctly based on `target_type`. To patch a running instance:

```bash
sudo python3 -c "
import json
f = '/Users/openclaw/.openclaw/openclaw.json'
c = json.load(open(f))
c['browser']['enabled'] = True
c['browser']['executablePath'] = '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
json.dump(c, open(f, 'w'), indent=2)
"
sudo launchctl kickstart -k system/com.alhazen.openclaw
```

---

## Full Troubleshooting Table

| Symptom | Cause | Fix |
|---------|-------|-----|
| `launchctl list \| grep com.alhazen` empty | System daemons need sudo | Use `sudo launchctl print system/com.alhazen.X` |
| `launchctl bootstrap` fails with error 5 | Service already registered | Use `sudo launchctl kickstart -k system/com.alhazen.X` |
| MCP crash-loop (exit code 0, empty logs) | launchd scheduling race | `sudo launchctl kickstart -k system/com.alhazen.mcp` |
| Telegram `HTTP 400 no_db_connection` | LiteLLM needs DB setting | Add `allow_requests_on_db_unavailable: true` to litellm-config.yaml |
| Telegram `HTTP 500` | Missing `prisma` module | `uv tool install --force --with prisma 'litellm[proxy]'` |
| Agent can't take screenshots | Wrong Chrome path or browser disabled | Patch `openclaw.json` with macOS Chrome path (see above) |
| `update-channels.sh` doesn't update config | Wrong config path for native | Use `--target-type macmini`; the script now correctly targets `~/.openclaw/openclaw.json` |
| Telegram user can DM but gets rejected | `allowFrom` has strings not integers | IDs must be JSON integers: `[8339090220]` not `["8339090220"]` |
| Services not visible in `ps aux` after kickstart | launchd delay | Wait 5-10s; launchd respawns with `KeepAlive: true` |
| `litellm` not finding config | Wrong PATH in launchd | Plist sets `PATH=/opt/homebrew/bin:...`; verify `litellm` binary exists there |

---

## Local Development Stack (A)

Your login user runs a separate local development stack for use with Claude Code directly — no openclaw involved.

```bash
# Start local TypeDB (already running as a Docker container)
make db-start

# Use Claude Code normally
claude
```

The local stack and the openclaw stack share the same TypeDB instance (`alhazen-typedb` container on port 1729). Both the local Python scripts and the MCP server connect to `localhost:1729`.

**To avoid conflicts:** Don't run both the local `typedb_notebook.py` and the MCP server simultaneously against the same TypeDB database in write-heavy scenarios — TypeDB 2.x locks transactions.

---

## VPS Deployment: Known Issues

The VPS deployment uses rootless Podman and is more fully hardened, but has one known limitation:

### OpenClaw Agent Bypasses Squid

The agent container gets direct internet access via `openclaw-external` network and does **not** route through Squid. The `@anthropic-ai/sdk` in Node.js honors `HTTP_PROXY` but ignores `NO_PROXY`, so setting proxy env vars on the agent container would route internal `http://litellm:4000` calls through Squid — where the container hostname can't resolve — breaking LiteLLM connectivity.

**Current state**: Squid runs and filters traffic from the MCP server and other Python services (which correctly respect `NO_PROXY`). The agent itself has unfiltered egress.

**Planned fix**: Transparent proxy with iptables in the container namespace — redirecting port 443 to Squid's intercept port while exempting the internal network. See `deploy/README.md` for the technical approach.

### Squid Was Working (Before Agent Network Change)

The original design had the agent routing through Squid, and it worked until the `HTTP_PROXY`/`NO_PROXY` bug was discovered. The Squid config and allowlist are correct and operational — the issue is purely the agent's network placement.
