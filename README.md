# zka-accounting

**Double-entry bookkeeping where the company running the books cannot read them.**

## What this is

A library for building accounting software that keeps the books accurate while keeping the numbers private from the server, the SaaS provider, and anyone who breaches them.

## What is broken today

Accounting software stores every number in plain text. One database breach exposes every dollar of every business that uses it. Bookkeepers, accountants, and the SaaS providers behind them all become surveillance targets they never signed up to be. Customers have no real choice. "Trust us" is the only product on the shelf.

## How we fix it

Numbers and labels are locked on the user's device before they ever leave. The server stores only the locked versions. The math behind double-entry bookkeeping (debits, credits, balances) still works on the locked data, so reports and statements still come out right. The server runs the books without ever seeing them.

The user holds the only key. Lose it, and even the company hosting the software cannot read the books.

## Status

In development. Design notes land in `docs/` first.

## Get involved

We are looking for cryptographic engineers, accountants, and Bitcoin business operators who feel the pain of this trade-off. Open an issue, or follow [@morningrevo](https://twitter.com/morningrevo).

## License

Apache License 2.0.
