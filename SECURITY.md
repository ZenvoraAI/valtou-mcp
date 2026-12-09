# Security policy

## Reporting a vulnerability

Please report security problems in the Valtou MCP connector privately, through
GitHub's private vulnerability reporting:

<https://github.com/ZenvoraAI/valtou-mcp/security/advisories/new>

(or **Security → Report a vulnerability** on this repository's page).

Do not open a public issue, pull request or discussion for a vulnerability.
Please include:

- the connector version (`node valtou-mcp-<version>.mjs --version`) and your
  Node.js version (`node -v`);
- what you found, and the steps or a proof of concept to reproduce it;
- the impact you expect (for example, which secret or item could leak, and to
  whom).

Never include a real AI access token, password or vault content in a report.
If a token may have leaked, revoke it in Valtou first (**Settings → AI access
tokens**).

We will confirm receipt, keep you informed while we investigate, and credit you
in the advisory if you wish.

## Supported versions

Only the newest release receives security fixes. Check
<https://github.com/ZenvoraAI/valtou-mcp/releases> and update as described in
the README.
