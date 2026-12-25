# ParcelForward

A web app for a network of parcel agencies in Vietnam that consolidate customers' goods and forward them abroad. Each handover is recorded, so it is always clear who holds a parcel.

This repository is an overview. Source code: [nowornever1206/parcelforward-source](https://github.com/nowornever1206/parcelforward-source).

## Screenshots

Demo data, Vietnamese interface, phone width.

| Customer declaration | Create order | Consolidation trips | Code scanning |
| --- | --- | --- | --- |
| <img src="docs/customer-declaration.jpg" width="200" alt="Customer parcel declaration with tracking steps"> | <img src="docs/create-order.jpg" width="200" alt="New order with a QR link for the customer"> | <img src="docs/trips.jpg" width="200" alt="Form to create a consolidation trip"> | <img src="docs/scan.jpg" width="200" alt="Parcel code scanning screen"> |

## Features

- Separate screens for owner, agency manager, warehouse staff, drivers, transit partner and customer
- Customers declare parcels and accept a quote from a link
- Two-party scan for handovers, blind count check, packing video and seal photos
- Consolidation trips across agencies, ledgers and reports

## Engineering

- Agency data is isolated twice: in the service layer and with PostgreSQL row-level security
- Own session auth, scrypt password hashing, two-factor login for privileged roles
- Append-only audit log
- Unit, integration and end-to-end tests

## Stack

Next.js · React · TypeScript · PostgreSQL · Vitest · Playwright
