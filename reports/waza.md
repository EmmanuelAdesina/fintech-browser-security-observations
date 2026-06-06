# Waza — Browser Security Posture Observation

## Overview

Observation of browser security controls on Waza's public-facing infrastructure.

---

## Observations

- HSTS present with reasonable configuration
- CSP partially implemented with room for tightening
- X-Frame-Options present on core application
- Referrer-Policy set to limited value

---

## Evidence (Sample)

- HSTS: max-age adequate, includeSubDomains present
- CSP: basic directives present but advanced restrictions missing
- Frame protection: consistent on primary application routes

---

## Interpretation

For a cross-border payment platform, browser security consistency supports:
- multi-jurisdiction compliance
- partner integration security
- user trust boundary maintenance

---

## Status

Passive observation only — no exploitation performed.
