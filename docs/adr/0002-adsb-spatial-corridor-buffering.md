# ADR-0002: 5-Nautical-Mile 3D Cylindrical Spatial Corridor Buffering for Commercial ADS-B Flights

**Status:** Accepted  
**Date:** 2026-06-12  
**Lead Architect:** William Free Hall (Free) <whall4.wh@gmail.com>

## 1. Context & Operational Challenge
Commercial airliners, private charter aircraft, and high-altitude drones emit ADS-B flight telemetry. Nocturnal aircraft lights and contrails generate aerial observation reports that must be deconflicted automatically.

## 2. Options Considered
* **Option A: 2D Horizontal Proximity Check**
  - *Evaluation:* Ignores flight altitude; an aircraft cruising at 35,000 feet directly overhead might be falsely attributed to a low-altitude drone event.
* **Option B: 3D Cylindrical Spatial Buffer (5 NM Radius, +/- 3,000 ft Vertical Window)**
  - *Evaluation:* Projects line-of-sight vector from ground observer coordinates through time-interpolated ADS-B flight tracks; automatically filters correlated commercial aircraft.

## 3. Decision & Trade-Off Accepted
We adopted **Option B (3D Cylindrical Corridor Buffering)**.  
**Trade-Off Accepted:** Requires ingesting high-volume ADS-B state vectors (~500k flights/day); indexed using spatial R-trees for sub-millisecond lookups.
