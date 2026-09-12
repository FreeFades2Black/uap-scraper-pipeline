# Operational Runbook: CelesTrak NORAD Ephemeris Sync Timeout & Cache Stale Triage

**Severity:** P2 / Deconfliction Pipeline Degraded  
**Target Systems:** CelesTrak Ephemeris Scraper, Redis TLE Cache, SGP4 Engine

## Diagnostic Workflow

### 1. Check Age of Local NORAD TLE Cache
```bash
python -m src.collectors --check-tle-cache-age
```
If cache age > 24 hours:

### 2. Test Outbound Connectivity to CelesTrak Endpoints
```bash
curl -I https://celestrak.org/NORAD/elements/gp.php?GROUP=active&FORMAT=tle
```

### 3. Step-by-Step Remediation
1. If CelesTrak throttles IP, failover to Space-Track.org secondary mirror:
   ```bash
   python -m src.collectors --sync-tle --mirror space-track
   ```
2. Re-run pipeline test harness:
   ```bash
   python -m pytest tests/test_collectors.py -v
   ```
