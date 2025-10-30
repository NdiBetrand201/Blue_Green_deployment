# Blue/Green Observability Runbook

## Overview
This runbook explains alerts from the `watcher` service, sent to Slack via webhook, and operator actions for failover and error rate issues in the Blue/Green deployment setup.

## Alerts

### 1. Failover Detected
- **Trigger:** Traffic switches pools (e.g., blue → green due to primary failure).
- **Slack Message Example:** "🔄 *Failover Detected* Pool switched to green. Release: v1.0-green Addr: app_green:3000"
- **Cause:** Primary pool (e.g., `app_blue`) failed (timeout, 5xx errors).
- **Operator Actions:**
  1. Check primary logs: `docker compose logs app_blue`.
  2. Test health: `curl http://localhost:8081/healthz`.
  3. If resolved, toggle back: Edit `.env` (`ACTIVE_POOL=blue`), then `docker compose down && docker compose up -d`.
  4. If unresolved, restart: `docker compose restart app_blue` or investigate app issues.
- **Suppression:** Set `MAINTENANCE_MODE=1` in `.env` during planned toggles, then restart: `docker compose down && docker compose up -d`.

### 2. High Error Rate Alert
- **Trigger:** >2% 5xx errors in the last 200 requests.
- **Slack Message Example:** "⚠️ *High Error Rate Alert* 3.5% 5xx errors in last 200 requests. Current pool: blue"
- **Cause:** Upstream errors (e.g., timeouts, 500s from primary or backup).
- **Operator Actions:**
  1. Check Nginx logs: `docker compose logs nginx`.
  2. Check watcher logs: `docker compose logs watcher`.
  3. Consider toggling pools: Edit `.env` (`ACTIVE_POOL=green`), then `docker compose down && docker compose up -d`.
  4. Suppress during maintenance: Set `MAINTENANCE_MODE=1` in `.env`, then restart.
- **Suppression:** Same as above.

### 3. Recovery
- **Indication:** No further alerts; traffic returns to primary pool.
- **Operator Actions:**
  1. Verify: `curl -v http://localhost:8080/version` (expect HTTP 200, correct `X-App-Pool` and `X-Release-Id`).
  2. Monitor logs: `docker compose logs -f nginx`.

## Maintenance Mode
- To suppress alerts during planned toggles or maintenance:
  1. Edit `.env`: Set `MAINTENANCE_MODE=1`.
  2. Restart: `docker compose down && docker compose up -d`.
  3. After maintenance, set `MAINTENANCE_MODE=0` and restart.

## Monitoring
- View all logs: `docker compose logs -f`.
- Test failover: `curl -X POST "http://localhost:8081/chaos/start?mode=error"`.
- Check network: `docker network inspect app_network`.

## Escalation
- If alerts persist for >10 minutes, escalate to the on-call developer via Slack.