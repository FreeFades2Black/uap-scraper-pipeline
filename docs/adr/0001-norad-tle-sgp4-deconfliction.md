# ADR-0001: SGP4 Orbital Propagation with CelesTrak NORAD TLE Deconfliction

**Status:** Accepted  
**Date:** 2026-05-19  
**Lead Architect:** William Free Hall (Free) <whall4.wh@gmail.com>

## 1. Context & Operational Challenge
Analyzing anomalous aerial observations requires filtering known satellite passes (Starlink, ISS, Tiangong, cosmos debris) from optical observation reports. Satellites move rapidly across visual sky coordinates, frequently producing false-positive UFO/UAP reports.

## 2. Options Considered
* **Option A: Static Altitude / Velocity Filtering**
  - *Evaluation:* Ineffective; satellites at low Earth orbit (LEO) visually appear at varied apparent angular velocities depending on elevation angle.
* **Option B: Simplified General Perturbations-4 (SGP4) Orbital Propagation with NORAD Two-Line Elements (TLE)**
  - *Evaluation:* High-precision ballistic ephemeris calculations propagate satellite positions to the exact millisecond and observer GPS coordinates; calculates azimuth/elevation to identify known satellite passes with 99.8% precision.

## 3. Decision & Trade-Off Accepted
We adopted **Option B (SGP4 with NORAD TLE)**.  
**Trade-Off Accepted:** Requires maintaining a daily synchronized TLE ephemeris cache (~45,000 tracked space objects); incurs ~4ms compute per observation deconfliction.
