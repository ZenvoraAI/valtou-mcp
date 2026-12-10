# Valtou MCP connector

A local [MCP](https://modelcontextprotocol.io) server that lets Claude Code use
the Valtou vaults an AI access token was granted. It runs on your own machine
over stdio and talks only to Valtou's agent API.

**Zero-knowledge.** The connector encrypts and decrypts items locally, so the
Valtou server never sees plaintext. The token's secret is never sent to Valtou
either: only a key derived from it is. The token itself does sit in Claude
Code's local configuration (see "Security" below).

This repository holds the connector's releases. Each release is one
JavaScript file with its dependencies built in; it needs nothing but Node.js,
runs no install scripts and fetches nothing at runtime except Valtou's API. It
is not published to npm.

## What it can do

| Tool          | What it does                                                                    |
| ------------- | ------------------------------------------------------------------------------- |
| `list_vaults` | The token's vaults (uuid, name, read/write).                                    |
| `list_items`  | Item titles only, optionally filtered by a title substring.                     |
| `get_item`    | Decrypts one item and returns **all** its fields, including secrets, to the AI. |
| `create_item` | Creates a `password`, `api_key` or `secure_note` item.                          |
| `update_item` | Changes fields of one of those three types; the old version stays in the trash. |
| `delete_item` | Moves an item to the vault's trash (restorable in Valtou for 30 days).          |

## Requirements

- Node.js 24 or 26: `node -v` must print `v24.x` or `v26.x`. On any other
  version the connector refuses to start with:
  `The Valtou connector needs Node.js 24 or 26 (node -v should print v24.x or v26.x).`
- Linux, macOS or Windows (on Windows, the state folder must be on an NTFS
  drive; see "State file" below).
- Claude Code, and a Valtou account where you can create an AI access token.

## Download and verify

Every release on <https://github.com/ZenvoraAI/valtou-mcp/releases> (tags
`v<version>`) carries three files:

- `valtou-mcp-<version>.mjs`: the connector;
- `THIRD_PARTY_LICENSES`: the licenses of the open-source packages built into
  it;
- `SHA256SUMS`: the SHA-256 checksums of both.

1. Download all three files from the newest release into one folder you keep,
   for example `~/valtou-mcp/`.
2. Check them in that folder:

   ```sh
   cd ~/valtou-mcp
   shasum -a 256 -c SHA256SUMS   # Linux: sha256sum -c SHA256SUMS
   ```

   It must print `valtou-mcp-<version>.mjs: OK` and `THIRD_PARTY_LICENSES: OK`.
   On Windows, run `certutil -hashfile valtou-mcp-<version>.mjs SHA256` and
   `certutil -hashfile THIRD_PARTY_LICENSES SHA256` in that folder instead,
   and compare each hash with its line in `SHA256SUMS` (case does not matter).
   Anything else means a file is not the one that was released: delete it and
   download it again. Do not run it.

3. Optionally check that it runs:
   `node ~/valtou-mcp/valtou-mcp-<version>.mjs --version` prints
   `valtou-mcp <version>`.

## Connect it to Claude Code

1. In Valtou, open **Settings → AI access tokens** and create a token. Grant
   only the vaults the AI needs.
2. Copy the `claude mcp add …` command that Valtou shows once with the token.
   It looks like this:

   ```sh
   claude mcp add valtou -e VALTOU_TOKEN=svt_… -e VALTOU_URL=https://… -- node /path/to/valtou-mcp.mjs
   ```

3. Replace `/path/to/valtou-mcp.mjs` with the full path of the file you
   downloaded, for example `~/valtou-mcp/valtou-mcp-0.1.1.mjs` written out in
   full.
4. Run the command **in the project directory** where you use Claude Code. It
   adds the connector for that project only; do not add `--scope user`.
5. In Claude Code, `/mcp` should list `valtou` as connected.

## Update

1. Download the new release's three files into the same folder and check them
   with `shasum -a 256 -c SHA256SUMS` as above.
2. In the project directory, run `claude mcp remove valtou`, then the
   `claude mcp add …` command again with the new file's path. The command
   needs the token; if you no longer have it, create a new token in Valtou and
   revoke the old one.
3. Reconnect in Claude Code with `/mcp`, then delete the old `.mjs` file.

The connector's state file is kept across updates.

## State file

`~/.config/valtou-mcp/state.json` (on Windows,
`%USERPROFILE%\.config\valtou-mcp\state.json`; set `VALTOU_STATE_DIR` to put
it elsewhere) records the highest vault key version this machine has seen, so
a server cannot hand back an older key. It holds no secrets. The connector
creates the folder itself and refuses to start if anyone else can access it:
on Linux and macOS it must be yours with mode 0700 (the file 0600); on
Windows only you, SYSTEM and Administrators may have access. If it refuses a
folder, delete the folder (or point `VALTOU_STATE_DIR` at a new one) and let
the connector create it again. Deleting it loses the record, so do that only
when the connector asks.

On Windows the connector checks who can access the folder, not who owns it.
Keep it inside your own user profile (the default). Do not point
`VALTOU_STATE_DIR` at a folder another user could have created first, such as
one at the top of a drive: its owner could change its permissions later and
undo the record.

## Security

- **The token is stored in your local Claude Code configuration.** An AI that
  can read your files, or that is prompt-injected, may take the whole token.
  Grant only the vaults the AI needs, keep the token's lifetime short, and
  revoke it in Valtou when you are done.
- **The `claude mcp add` command also lands in your shell history.** Start
  the line with a space if your shell is set to skip such lines, or clear that
  history entry afterwards.
- **`SHA256SUMS` proves the download is intact, not who made it.** It comes
  from the same release page, so only download from
  `github.com/ZenvoraAI/valtou-mcp/releases`.
- **`get_item` hands secrets to the AI.** Only ask for an item's contents when
  you mean to.
- **If you suspect a leak,** revoke the token in Valtou and keep "also change
  these vaults' keys" ticked, then change any passwords or keys the AI read at
  their own services.
- Vault names and item titles come from the server and other vault members;
  treat them as untrusted text.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

MIT, see [LICENSE](LICENSE). The open-source packages built into the release
file keep their own licenses, listed in full in each release's
`THIRD_PARTY_LICENSES`.
