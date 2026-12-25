# Bela Via Fashion — security status

## Current state
This repository is a front-end scaffold and design-system base. It does not currently implement a product catalogue, cart, account system, payment provider or checkout. The public page now says this explicitly.

## Controls
- Vite development and preview servers bind to loopback (127.0.0.1).
- Vercel headers set CSP, frame denial, nosniff, referrer and permissions policies.
- No API credentials, payment tokens or customer data are required by the current scaffold.
- The browser bundle must never contain Supabase service-role keys, private payment tokens or other backend secrets.

## Before e-commerce launch
- Implement server-side checkout with a vetted provider; verify webhook signatures and idempotency.
- Store only the minimum customer data and enforce authorization for every order/customer object.
- Use HTTPS, provider-hosted payment fields/checkout and never handle raw card data in the app.
- Add tests for product price integrity, order ownership and payment state transitions.
- Publish privacy, returns, supplier and support information before accepting orders.

This is a starter-project security baseline, not a production-store approval.
