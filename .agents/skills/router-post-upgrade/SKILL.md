---
name: router-post-upgrade
description: Check and recover this homelab's BIND, Gatus and node exporter after a GL.iNet firmware upgrade. Use when the owner says “оновив прошивку роутера”, “оновив роутер” or reports missing .home DNS or monitoring after an upgrade. Excludes installing firmware.
---

# Router post-upgrade recovery

Work from the homelab root on the Mac. Follow `AGENTS.md`, read `docs/index.yaml`
first, then `docs/hosts/router.yaml` and the router upgrade, reflash and
BIND login entries in `docs/traps.yaml`.

## Inspect first

Read `/etc/glversion`, `/etc/openwrt_release` and `uname -r` over SSH with
`BatchMode=yes` and a short timeout. Check boot enablement for `named`,
`gatus` and `prometheus-node-exporter-lua` with `/etc/init.d/<service> enabled`.
Run the service probes below before deciding what needs repair.

A changed SSH host key or missing LAN settings can indicate a full reset.
Stop automatic recovery there and explain the UI checks. Preserve host key
verification. Never edit firmware settings over SSH or reboot.

For a status-only request, report findings and stop. A firmware announcement
alone starts inspection. If recovery needs writes and the owner hasn't already
authorized them for this upgrade, ask once for the affected services together.
Skip healthy, enabled services.

## Recover with the repository installers

1. For BIND, check both contexts using
   `kubectl --context "$ctx" -n external-dns get externalsecret bind-tsig -o json | jq '{refresh:.status.refreshTime,interval:.spec.refreshInterval,ready:[.status.conditions[]|select(.type=="Ready")|.status]}'`
   for `core` and `lab`. Require both ready and recently synced against their
   refresh intervals. Run `router/bind/install.sh --from-clusters` once.
   Leave secret handling to the installer. If either copy is unavailable or
   stale, pause BIND recovery. Avoid interactive Infisical retries and browser
   tabs. If a credential is needed, use the secure request_secret form.
2. Confirm the DNS probes before running `router/gatus/install.sh`. It fetches
   the CA from ca.home. If only the Mac still caches a lookup failure, retry
   after the cache expires. If port 5300 works but port 53 fails for .home,
   check the AdGuard upstream in the UI per decision 0039. Never add a wildcard.
3. Run `router/node-exporter/install.sh` independently of local .home resolution.
   It restarts the exporter. If an installer fails, diagnose before retrying
   and continue independent checks. Only these installers may write to the router.

## Verify and record

- Query `dig @192.168.8.1 -p 5300 home SOA` for an authoritative answer.
  Query ca.home, gatus.home and example.com through 192.168.8.1 port 53.
  Require NOERROR and records. Check both external-dns controllers for a
  successful reconciliation after recovery.
- Check HTTP on `http://192.168.8.1:8090` and HTTPS on `https://gatus.home`.
  Compare `/api/v1/endpoints/statuses` with `router/gatus/config.yaml` by
  group and name. Require a fresh successful last result for every configured
  endpoint. Allow the longest configured interval plus a timeout for startup.
  Report missing and failing checks separately.
- Require actual `node_` samples from `http://192.168.8.1:9100/metrics`
  and recheck boot enablement. Report partial recovery explicitly.
- Update verified firmware facts in `docs/hosts/router.yaml`, record new
  failure modes in `docs/traps.yaml`, replace the session per `AGENTS.md`,
  validate YAML and front matter, then commit and push only completed changes
  by path. Report the firmware, service results and any remaining action.
