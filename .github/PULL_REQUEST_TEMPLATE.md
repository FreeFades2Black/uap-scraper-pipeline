## Aerospace Telemetry Operational Overview
*Describe modifications to orbital deconfliction, ADS-B corridors, or data collectors.*

- [ ] SGP4 Orbital Deconfliction & CelesTrak TLE
- [ ] ADS-B 3D Flight Corridor Buffer
- [ ] Collector Module & API Ingestion
- [ ] Helm Chart & Kubernetes Deployment

## Mathematical & Aerospace Verification
- **SGP4 Propagation Validated:** Verified satellite coordinate accuracy against known ISS pass.
- **ADS-B Buffer Tested:** Confirmed 3D cylindrical corridor filters commercial flights cleanly.

## Verification Checklist
- [ ] Test suite passed (25/25 tests): `python -m pytest tests/ -v`
- [ ] Helm chart lint clean: `helm lint charts/uap-scraper`
