# Omnia House

An operating system I built for **Omnia Stores**, a Dubai luxury jewellery retailer. It is their system, not my store — this repository presents the work; the source is private.

The problem was ordinary and expensive. The business sold through more than one storefront and through WhatsApp, took payment through Stripe, and ran the day from several places at once. Every channel knew part of the truth about an order, about stock, and about what had been paid. The team reconciled the rest by hand.

Omnia House connects those pieces into one manageable system, so the team works in one place and each channel stays what it is good at.

---

## What it connects

| Piece | Role in the system |
|---|---|
| **WooCommerce** | One storefront, read into the system |
| **Shopify** | The second storefront, read into the system |
| **WhatsApp** | Orders that arrive as conversations, structured into real orders |
| **Stripe** | Payments, matched back to the order they belong to |

It does not replace either storefront. It reads from both, structures WhatsApp orders, and writes back as draft orders, so nothing is retyped and nothing is lost between channels.

## What the team gets

- **One place to work.** Orders, inventory and payments from every channel in a single system, instead of four tabs and a spreadsheet.
- **Roles for the whole team.** Each person sees and can change only what their role allows, with an audit trail behind it.
- **Inventory that agrees with itself.** Stock held in one view across channels, so the same piece is not sold twice.
- **Payments that explain themselves.** Revenue and payment breakdowns matched to orders, not totals that have to be taken on trust.
- **AI where it earns its place.** Assistance inside the workflow, bounded by the same roles and audit as everyone else. Infrastructure, never the interface.

## How it is built

A Next.js application with a Postgres database, row-level security policies per role, forward-only migrations, and a bridge plugin on the WordPress side. Authentication and session security sit in middleware; every material action is audited.

The design rule is the same one I use everywhere: nobody should have to chase their right. What each person can see, approve and change is defined before the work starts, and the system executes it that way by construction.

## Status

Built for Omnia Stores as their internal operating layer. Live example: [omniahouse.ae](https://www.omniahouse.ae/).

Source is private. This repository holds the architecture and the reasoning.

---

Built by Mahmoud Ezz · [Entrestate](https://github.com/ezz-ae/entrestate-os) · [Profile](https://github.com/ezz-ae)

All rights reserved.
