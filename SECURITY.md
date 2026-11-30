# Security policy

## Reporting a vulnerability

Do not open a public issue — a public issue is a public disclosure.

Use GitHub's private vulnerability reporting on this repository (Security → Report a
vulnerability), or email security@rho.co.

We will acknowledge your report and tell you what we're doing with it.

## What counts

These are instructions an AI agent reads and acts on, so the bugs that matter here are not
the usual ones:

- A skill whose instructions could lead an agent to move money, create or change a card,
  or expose account data in a way the person running it would not expect.
- A skill that can be steered by content it reads — a bill PDF, an invoice, a transaction
  note — into acting outside what the person asked for.
- Anything here that leaks credentials or internal Rho systems.
