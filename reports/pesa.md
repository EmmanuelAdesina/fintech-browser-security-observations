# Pesa — Browser Security Posture Observation

## Overview

Observation of browser security controls on Pesa's public surfaces.

---

## Observations

- CSP partially implemented with gaps in directive coverage
- HSTS present but configuration could be strengthened
- X-Frame-Options present on core application
- Permissions-Policy not implemented

---

## Evidence (Sample)

- HSTS: present with moderate max-age
- CSP: basic directives present, advanced restrictions missing
- Frame protection: consistent on application routes

---

## Interpretation

For a cross-border payment platform, browser security consistency supports:
- remittance flow integrity
- wallet security
- partner integration trust

---

## Status

Passive observation only — no exploitation performed.
