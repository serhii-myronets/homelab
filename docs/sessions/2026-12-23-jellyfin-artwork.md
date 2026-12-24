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

Flux applied 9694da3 with no active playback. The running container no
longer sees /cache/metadata. Verified the image-only refresh on Joker
first (HTTP 200 for its poster), then ran it on Movies and TV.

After both jobs finished, Primary tags matched files on disk for all 126
movies, 42 series and 1,381 episodes, plus 109 of 110 season records.
The remaining record, Season Unknown under Task S01, has no episodes or
remote poster. Left it alone. Task's actual first season has its poster
and all seven episodes.
