---
name: rho-get-started
description: Connect Rho to an AI tool and check the connection works. Use when someone wants to set up or connect Rho, try Rho on sample data, sees Rho tools missing or failing with 401/403, or asks what the Rho skills can do.
---

# Get started with Rho

## Check the connection

1. If Rho tools are available, call getBusiness and listAccounts in one step. Reply with the business's legal name (and DBA), then each account with its type, last four digits and balance. That reply is the proof the connection works.
2. One connection reaches one business. If the person expected another business, they reconnect and pick it when Rho asks.
3. If the calls fail, match the error:
   - 401: on the Claude connector, reconnect Rho. With a token, the token is missing, malformed, revoked or expired. Tokens expire after 45 days without use.
   - 403: the token lacks the scope the tool needs, or the request came from an IP outside the token's allowlist. If listAccounts works and only getBusiness returns 403, the connection works and the token just lacks `businesses:read`.
   - No Rho tools at all: the Rho server is off in the client. Turn it on and restart the client.

## Connect

4. In Claude (web or desktop), add Rho from the connector directory and sign in with your Rho login. Rho asks which business to connect. No token is needed.
5. For Claude Code, Codex, Cursor or Gemini CLI, follow the client's tab at https://docs.rho.co/docs/v1/mcp. Those connections use an API Access Token, which only Account Owners and Admins can create in Rho. The token lives in the `RHO_API_TOKEN` environment variable, set in the shell that launches the client.
6. Never ask for the token, and never put it in a file, a prompt or this chat. If the person pastes one, tell them to revoke it in Rho and create a new one.
7. Give a token only the scopes the skills need. Each Rho skill lists its scopes at the bottom. A token with any write scope needs an IP allowlist.

## Try it on sample data

8. To try the skills without a Rho account, connect the sandbox. It serves one fixed set of fictional data to everyone. Writes return success but save nothing, so a later read still shows the original data. In Claude Code:

   ```
   claude mcp add --transport http rho-sandbox https://rhoapi-sandbox.rho.co/mcp/v1 --header "Authorization: Bearer sandbox"
   ```

   Other clients use the same URL with any non-empty bearer token (see https://docs.rho.co/docs/v1/mcp).
9. The sandbox business is Acme Corporation. When getBusiness returns it, say the data is sample data, and that nothing is approved or moved there. If the sandbox and a real Rho connection are both connected, ask which one to use before any change.

## What the skills do

10. When the person asks what they can do next, show this list and offer to run one:

| Skill | Example ask |
| --- | --- |
| rho-weekly-finance-review | "How are we doing this week?" |
| rho-review-bills | "What should we pay this week?" |
| rho-keep-accounts-funded | "Is Operating going to run low this week?" |
| rho-clean-up-expenses | "Clean up last week's card expenses." |
| rho-set-up-cards | "Put each subscription on its own card." |
| rho-fix-declined-card | "Why was the card declined at AWS this morning?" |
| rho-manage-cards | "Lock the cards nobody used this quarter." |
| rho-collect-receivables | "Who owes us money, and who just paid?" |
| rho-month-end-close | "Get us ready to close November." |
| rho-onboard-vendor | "Add Acme as a vendor and get them set up to be paid." |

11. Tell them how changes work:
    - Through Rho's MCP server, the agent never moves money on its own. Transfers, new cards, limit changes, card reissues, new vendors and vendor invitations wait until a person approves them in Rho.
    - Locking, unlocking and terminating a card, and transaction notes and fields, happen at once, after the agent confirms with them in chat. Terminating a card can't be undone.
    - An agent that calls the REST API directly skips the approval step. There, the company's own permissions and approval rules apply.

## Connection

Scopes for an API token: `businesses:read`, `accounts:read`.

Built against Rho API v1 (spec 1.0.0) and checked on the Rho sandbox on Dec 10, 2026. Reference: https://docs.rho.co
