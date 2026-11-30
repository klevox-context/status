---
name: Maintenance Event
about: Schedule a work window
title: "[Scheduled Maintenance] "
labels: maintenance
assignees: ''

---

<!--
Replace the start and end timestamps below with your maintenance window (ISO 8601, .000Z).
start: 2000-01-01T00:00:00.000Z
end: 2000-01-01T01:00:00.000Z
expectedDown: api, broker-auth, mcp-gateway, portal-app
-->

Describe the change (deploy, migration, etc.).

**Window:** YYYY-MM-DD HH:MM to HH:MM (CET)

Site slugs (use in `expectedDown`, comma-separated):

- `api`, API (`https://api.aibuku.com/v1/health`)
- `broker-auth`, Broker (auth) (`https://auth.aibuku.com/health`)
- `mcp-gateway`, MCP Gateway (`https://mcp.aibuku.com/health`)
- `portal-app`, Portal (app) (`https://app.aibuku.com/`)

**What to expect:** brief interruptions may occur across the listed services during the window.

No action is required on your part.