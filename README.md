# Sage Buko Juice

A fresh buko juice storefront and private order manager built with Next.js, PostgreSQL, and Drizzle ORM.

## Products

- 12oz Buko Cup — ₱20
- 16oz Buko Cup — ₱30
- Bottled Buko Juice — ₱30
- Whole Coconut — ₱35 each

Customers can choose serving preferences, add special instructions, save a bag, choose pickup or local delivery, request delivery as soon as possible or at a preferred Philippine-time date and time, and view their own order history. Prices are calculated on the server. Customers choose cash on handoff, GCash, or Maya at checkout. No payment is processed on this website.

## Setup

Set these server environment variables (do not expose them with `NEXT_PUBLIC_`):

- `DATABASE_URL` — PostgreSQL connection string (already configured in the provided sandbox).
- `OWNER_EMAIL` — private email address to use for the store owner.
- `OWNER_PASSWORD` — a strong, unique owner password.

The owner account is created automatically on the first successful owner sign-in with those credentials. Use the **Owner portal** link in the footer, or sign in normally and visit `/owner`. No default owner password is included in the application.

For a new database, run `npx drizzle-kit push` to create the tables. Then run `npm run dev` for development or `npm run build` for a production build.

## Payment and delivery

GCash and Maya are **manual payment choices**, not integrated payment gateways. The owner contacts the customer with verified transfer details after confirming the order, then marks the payment as received in the private owner dashboard. Do not ask customers to send money before sharing verified details. Cash is collected on handoff. The order history shows the chosen method and whether payment has been marked as received.

Local delivery requests require an address. Customers can request ASAP delivery or a preferred date and time (Philippine time, at least 30 minutes ahead and within 60 days). The owner confirms availability and any delivery fee before fulfillment. Displayed order totals are **item subtotals** and do not include an unquoted delivery fee.

## Privacy

Customer passwords use salted scrypt hashes. Login sessions use random tokens stored as hashes in PostgreSQL and sent as HTTP-only cookies. A customer can retrieve only orders linked to their own account; owner-only endpoints require the owner role. Customer names, phone numbers, addresses, and notes are never rendered on the public storefront.
