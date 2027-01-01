# Lab- Exploiting a Mass Assignment Vulnerability

## Lab: PortSwigger Web Security Academy — Practitioner
## Goal: Buy a Lightweight l33t Leather Jacket by exploiting a mass assignment vulnerability.

# Vulnerability

The checkout API endpoint binds every field in the request body to an internal object without filtering. Fields not exposed in the frontend (like discount) are still accepted and processed by the backend.
Exploitation Steps

- Logged in as wiener:peter and added the Leather Jacket to the cart.
- Proxied the checkout request (POST /api/checkout) through Burp Suite.
- Inspected the response body — it revealed a discount field in the internal object model that wasn't present in the original request.
- Added "discount": 100 (or "chosen_discount": {"percentage": 100}) to the JSON request body.
- Server accepted the injected field, applied a 100% discount, and the order completed for free.

## Root Cause

The server mass-assigns all client-supplied fields to its internal model without an allowlist. The frontend only sends intended fields, but the backend trusts the entire request body.
Impact

- Financial loss (free purchases via price/discount manipulation)
- Potential privilege escalation if fields like role, is_admin, or verified are similarly exposed
- General bypass of business logic controls

## Remediation

- Use an allowlist of accepted fields per endpoint (e.g., DTOs with explicit properties)
- Never bind request bodies directly to internal/domain objects
- Ignore or reject unknown fields
- Apply server-side validation and pricing logic independent of client input

## Key Takeaway

    The request body is an attack surface. Compare what you send vs. what the response echoes back to find hidden fields — then try adding them. Mass assignment is additive: keep the request valid and append the privileged field.
