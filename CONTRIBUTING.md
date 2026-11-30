# Contributing

## Skills are published, not developed, here

Every skill in this repository tells an AI agent how to operate on real money in a real
Rho account. Each change is reviewed by Rho's security team before it is published, and
that review happens in an internal repository — partly because the review itself discusses
unreleased product surface.

The practical consequence: pull requests are turned off on this repository, and `main` is
written only by Rho's publishing automation. Each publish replaces the whole tree, so a
change committed here directly would be replaced by the next one. That
is a limit of how we publish, not a judgement on any change.

## What to open instead

**An issue.** It is the channel we act on, and it reaches the same people who write the
skills.

- A skill does the wrong thing, or its instructions don't match what Rho does → bug issue.
- You want a skill that doesn't exist → request issue. Describe the job you want done, in
  your words; we work out which API calls it needs.

Issues about README or docs wording are welcome too.

## Security

Never open a public issue for a vulnerability. See SECURITY.md.

## If you were going to send a patch

Say so in the issue. Contributions aren't open today, and we would rather know that
someone wanted to send one than not.
