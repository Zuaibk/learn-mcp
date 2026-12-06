# Step 00: Readiness check notes

## Tool versions

Checked on 2026-12-05.

| Tool | Version |
| --- | --- |
| Node.js | v26.14.0 |
| npm | 11.21.3 |
| Git | 2.53.0.windows.1 |
| Wrangler (`npx wrangler`) | 4.171.0 |

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Yes | None |
| 2. The terminal | Yes | None |
| 3. Reading TypeScript | Yes | None |
| 4. HTTP, JSON and APIs | Yes | None |
| 5. SQL basics | Yes | None |
| 6. Keeping secrets safe | Yes | None |
| 7. Working with Claude in a Claude project | Yes | None |

## Reflection

- What I learned:  A rule in a prompt doesn't count as permission. Claude's threads are technically capable of pushing, so I have to refuse any commit or push myself

- What was hard and how I got past it: Adding the local folder needed Remote Control. I found it after a few tries.

- What I'll learn next on my own: How an MCP server works (tools, resources and prompts), and the Wrangler workflow (wrangler login, dev and deploy) to run and ship it on Cloudflare.
