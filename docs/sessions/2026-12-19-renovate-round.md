---
date: 2026-12-19
title: Every open Renovate pull request merged or closed, platform applied
tags: [renovate, helmfile, cilium, loki, agentgateway, gatus, radarr, flux]
hosts: [core, router]
---

# Every open Renovate pull request merged or closed, platform applied

## Done

- Loki 22 (#33, merged earlier the same day) had failed on the chart's closed
  values schema: `minio` and `clusterLabelOverride` were gone. Both removed;
  the latter had done nothing since chart 18, vmagent's `externalLabels`
  already give `cluster=core`. The StatefulSet kept its selector and volume
  claim, so the upgrade was in place.
- Helmfile: Cilium 1.20.6, External Secrets 2.15.0, Flux Operator 0.65.0,
  Gateway API 1.7.1, applied. Cilium was found running 1.20.2 while the file
  said 1.20.4 - earlier pull requests had been merged and never applied.
- Radarr 7 (#32): .NET 10, its database migrated on start.
- The grouped GitOps update (#24), after Renovate rebased it: Immich 3.4.3,
  restic 0.20 and rest-server 0.15, VictoriaMetrics stack 0.100, cert-manager
  1.22, agentgateway 1.8.1 and the rest. Every chart with values rendered
  locally before merge.
- #29 and #30, agentgateway "v2.2.1", closed: that chart is February 2026's,
  from when the project was kgateway's. `renovate.json5` caps it below 2.
- Gatus 5.38 on the router through `install.sh restart`. It had been stopped
  - gatus.home answered 503 - most likely since firmware 4.11.4.

## Seen, not ours

intel-device-plugins went to 0.37.3 with #24 and was set back to 0.37.1 in a
parallel commit; jellyfin's pods created in between were refused with
"no healthy devices" for `gpu.intel.com/i915`, and the failed ones deleted.

## Open

- After a firmware upgrade, check `/etc/init.d/gatus status` on the router;
  4.11.3's loss of it is in `traps.yaml`, and 4.11.4 left it stopped.
- Renovate will offer intel-device-plugins 0.37.3 again.
