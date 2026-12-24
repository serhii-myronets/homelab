---
date: 2026-12-23
title: Missing Jellyfin artwork
tags: [jellyfin, media, storage]
hosts: [core]
---

# Missing Jellyfin artwork

The December 20 scan logged 2,130 missing images a minute after cache
cleanup. On December 23, 1,650 distinct poster paths from the pod logs
were still absent. The oldest remaining image was just inside the cleanup
window. See [the cache mount trap](../traps.yaml) for the cause and fix.

Diagnosis only. Separating the mounts and recovering artwork remain open.
