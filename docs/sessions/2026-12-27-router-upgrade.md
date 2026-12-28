---
date: 2026-12-27
title: Router services after the firmware upgrade
tags: [router, dns, gatus, infisical]
hosts: [router]
---

# Router services after the firmware upgrade

Public DNS worked but gatus.home returned SERVFAIL. The zone and journal
survived. The first BIND install wrote invalid keys after a failed CLI login.
The installer now validates both inputs before contacting the router.
Used the synced copies from core and lab for recovery (see
[the Infisical login trap](../traps.yaml)).

Both external-dns controllers reported current records. The Mac briefly
cached the failed ca.home lookup, so the Gatus install used the address
returned by the router for that request. Normal resolution recovered.
All 33 checks passed through https://gatus.home, the exporter served node
metrics and all three services were enabled at boot.

Added the repository [router-post-upgrade skill](../../.agents/skills/router-post-upgrade/SKILL.md)
for the next upgrade. It uses the existing installers and checks both
clusters before restoring BIND from their synced copies.
