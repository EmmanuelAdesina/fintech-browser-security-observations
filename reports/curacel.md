# Curacel — Browser Security Posture Observation

## Overview

Observation of browser security controls on Curacel's public surfaces and API documentation.

---

## Observations

- CSP header absent on primary landing surfaces
- HSTS not consistently enforced
- X-Frame-Options missing on documentation pages
- Permissions-Policy not present

---

## Evidence (Sample)

- CSP: not observed on analyzed endpoints
- HSTS: intermittent presence across routes
- Frame protection: absent on public documentation

---

## Interpretation

As an insurance infrastructure platform, browser security consistency is relevant for:
- partner portal integrations
- embedded insurance flows
- API consumer trust boundaries

---

## Status

Passive observation only — no exploitation performed.
