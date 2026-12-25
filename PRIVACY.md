# Privacy policy — Ledger

**Last updated: 25 December 2026**

Ledger is a personal money-tracking application used by one person: its
author, who is also the only data subject. It runs on that person's own
computer. There is no hosted service, no other user, and no customer.

## Who is responsible

Ivan Kojocaru — <kojocaru.ivan@gmail.com>

Use that address for any question about data protection, including requests
for access, correction or erasure.

## What data the application handles

- **Account information** from the account holder's own bank accounts: account
  name, currency, balances, and booked transactions with their dates, amounts,
  descriptions and counterparties.
- **Account identifiers**: only the last four characters of an IBAN are stored,
  alongside a salted one-way hash used to recognise transfers between the
  holder's own accounts. Full IBANs are not written to the database.
- **A password hash and session record** for the single local login.

No data about any other person is collected deliberately. Where a counterparty
name appears in a transaction, it does so because the bank printed it on the
statement; it is stored unchanged and used only to display and categorise that
transaction.

## Where the data is stored

In a PostgreSQL database on the account holder's own machine. Nothing is
uploaded to a server operated by the author, because there is no such server.

## How bank access works

Access is obtained through Enable Banking under PSD2, and is **read-only**: the
application is registered for account information only, and contains no code
able to initiate a payment.

The application never sees bank credentials. Authorisation happens on the
bank's own website or app; the application only ever holds a read-only session
token, which expires according to the consent granted and must be renewed by
the account holder.

## Sharing

Data is not sold, shared or transferred to anyone.

The one exception is optional and off by default: an AI feature that can be
enabled to improve the wording of spending suggestions. When it is switched on,
only pseudonymised tokens (for example "Merchant #12") and already-computed
totals are sent to the AI provider. Names, IBANs and account numbers are never
included, and the map between a token and a real name stays on the local
machine. With the feature off — the default — nothing leaves the machine.

## Retention

Data is kept until the account holder deletes it, by removing transactions in
the application or deleting the local database. Bank consent expires on the
schedule set by the bank and is not renewed automatically.

## Cookies and tracking

A single session cookie is set by the local server to keep the user signed in.
There is no analytics, no advertising, and no third-party tracking of any kind.

## Rights

As the only data subject is also the controller, rights of access, rectification,
erasure, restriction and portability are exercised directly against the local
database. Requests or complaints can be sent to the address above.
