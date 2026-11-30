# Rho skills

Skills that let an AI agent run a finance job in Rho for you — work out which bills to
pay and set up the payments, keep an account above its floor, clean up last week's card
expenses.

A skill is a set of instructions you add to Claude, ChatGPT or another AI tool. The tool
reads it and uses your Rho connection to do the work.

What an agent can do on its own depends on how you connect. Through the Rho connector it
never moves money by itself: it sets up the transfer, the vendor payment or the card, and
a person approves it in Rho. With an API token your own approval rules apply instead, so
some actions go through without a separate approval step. Every skill says which one it
was built for.

## Install

```
npx skills add rho-public/skills
```

Connecting Rho to your AI tool is a one-time step that comes first. See
https://rho.co/skills for the walkthrough and a page per skill.

## What's here

Each skill is a directory under `skills/`, holding a `SKILL.md` and anything it ships
with. Read a skill before you install it — it tells you what it reads, what it changes,
and where you approve.

## Contributions

Skill content is published from Rho's internal repository, where every change is security
reviewed before it reaches this repo. Pull requests against `skills/` can't be merged
here. If a skill is wrong, missing something, or you want a new one, open an issue — that
is the channel we act on. See CONTRIBUTING.md.

## Security

Do not report a vulnerability in a public issue. Use GitHub's private vulnerability
reporting on this repository, or the address in SECURITY.md.

## License

MIT. See LICENSE.
