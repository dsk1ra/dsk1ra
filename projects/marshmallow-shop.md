# marshmallow-shop

A production e-commerce platform for a small bakery, built around request-based
ordering. I designed and built it, and I maintain it.

TypeScript · Astro · Cloudflare Workers · D1 (SQLite) · GitHub Actions\
Private repository

## Overview

The bakery has limited weekly capacity, so a standard checkout would take payment
for dates it might not be able to meet. Here a customer builds a basket, picks a
date and submits a request. The owner reviews it, and approval generates a payment
link on the provider's hosted checkout. Nothing is charged before approval, and
card details never reach the shop.

An admin dashboard covers the order queue, product catalogue, stock and sales.

## Architecture

![Order states: requested, then approved or declined by the owner. An approved order becomes paid once payment is confirmed, or cancelled when the deadline passes. A paid order is fulfilled when collected or posted.](../assets/marshmallow-shop.svg)

Most public pages are prerendered and served as static assets from Cloudflare's
network. A Worker handles orders, payments and the dashboard, and runs an hourly
reconciliation job. Orders and stock are stored in D1. The product catalogue lives
in the repository.

## Design decisions

### Idempotent state transitions

Every transition is a conditional SQL update that names the state it expects to
leave. A double click, a stale browser tab or a repeated event matches no row and
changes nothing.

This matters most for payments, which can be confirmed by the provider's webhook,
the customer returning to the shop, the hourly job or the owner. All four use the
same transition. The first one to commit wins, so confirmation emails are
triggered once.

### Payment verification

The provider's webhooks are unsigned, so the payload is treated as untrusted. The
Worker fetches the checkout from the provider's API and marks the order as paid
only if the status, currency and exact amount match.

The hourly job covers missed webhooks. It checks the provider before cancelling an
overdue order, and if the API is unreachable the order is left for the next run.

### Server-side pricing

Pricing, date and availability rules live in one pure TypeScript module that takes
the clock, stock and catalogue as arguments. The browser runs it for instant
feedback, and the server runs it again on submission. If the totals differ, the
request is rejected and the customer is asked to review the new price.

### Git-backed catalogue

Product edits in the dashboard are validated against the build's own rules and
committed to the repository through the GitHub API. GitHub Actions then checks,
builds and deploys the site. Concurrent edits are detected when the branch is
updated, and the second one is reapplied to the latest version.

This keeps public pages static and gives each change an audit trail and a
rollback path. The cost is a publishing delay of about three minutes, so stock
levels are kept in D1, where changes apply immediately.

## Testing

Every push runs type checking and a build that verifies the pricing and date rules
against worked examples from the specification. A failure blocks the deployment.
Browser tests of the order flow, accessibility and performance checks run locally
with Playwright, axe and Lighthouse.
