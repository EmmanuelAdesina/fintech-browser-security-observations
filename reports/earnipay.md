# Earnipay — Browser Security Posture Observation

## Overview

Observation of browser security controls on Earnipay's public surfaces.

---

## Observations

- CSP not consistently present across all observed routes
- HSTS configured but with gaps in subdomain coverage
- X-Frame-Options absent on some public pages
- Permissions-Policy not implemented

---

## Evidence (Sample)

- HSTS: present on main domain, gaps on subdomains
- CSP: absent on marketing pages
- Frame protection: missing on landing surfaces

---

## Interpretation

For an earned wage access platform, browser security gaps may affect:
- employee portal security
- employer dashboard integrity
- payment flow protection

---

## Status

Passive observation only — no exploitation performed.
