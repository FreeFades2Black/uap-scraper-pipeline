# Incident Post-Mortem: Newly Launched Starlink Satellite Train Causing Anomaly False Alarm Surge

**Incident Date:** 2026-08-02  
**Impact Duration:** 2 hours  
**Severity:** SEV-3  
**Root Cause:** SpaceX launched 22 Starlink satellites at 02:00 UTC. The satellites formed a visible "train" in low orbit before deploying solar arrays. Because the CelesTrak TLE ephemeris updates every 12 hours, the newly launched orbital elements were missing from cache, triggering 420 false-positive anomaly alerts.

## Timeline
* **02:00 UTC:** Falcon 9 launched Starlink Group 8-3.
* **03:15 UTC:** Multiple ground sky cameras reported linear formation of luminous objects.
* **03:18 UTC:** SGP4 engine deconfliction failed to correlate objects due to unlisted NORAD IDs.
* **03:40 UTC:** High-severity anomaly alert paged on-call telemetry analyst.
* **04:15 UTC:** Analyst verified launch manifest and manually ingested preliminary TLE sets from Space-Track launch bulletin.
* **05:15 UTC:** Cache updated; all 420 events marked "Starlink Group 8-3 Pre-Deployment".

## Corrective Actions
1. Integrated real-time space launch manifest API (Spaceflight News / Launch Library 2) to flag observation corridors following orbital launches.
2. Tuned TLE cache refresh cadence to 4 hours.
