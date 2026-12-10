# Connecting a coding agent

Two ways to give a coding agent (Claude Code, Cursor, VS Code, Codex, OpenCode, Windsurf, Gemini CLI) a
Geniffy memory. Path 1 is a person's own memory, with a sign-in. Path 2 is a key limited to one space, for a
teammate, a shared agent or a machine with no browser.

## Path 1: your own memory, with a sign-in

```bash
npx geniffy-cli setup
```

`setup` only writes each app's config: it adds Geniffy's memory server (`https://api.geniffy.com/mcp`) to every
coding agent it finds on the computer, says what it will change and asks first (`--dry-run` shows the change
and makes none, `--only claude-code,cursor` limits it). An app that already has it reports `already set`.

`setup` does not sign in. The sign-in happens next, inside each app, and that is where the **Allow** page opens:

| App | Sign in |
| --- | --- |
| Claude Code | `/mcp`, then sign in to `geniffy` |
| Cursor | Settings, MCP, connect `geniffy` |
| VS Code | The MCP servers list: start `geniffy` and sign in |
| Codex | `codex mcp login geniffy` |
| OpenCode | `opencode mcp auth geniffy` |
| Windsurf | Refresh the MCP servers and sign in to `geniffy` |
| Gemini CLI | `/mcp auth geniffy` |

Press **Allow** on the page that opens. To check, ask the agent "What do you remember about this project?". It
answers from memory, or, on a new account, says nothing is known yet instead of guessing. `npx geniffy-cli
whoami` says who the terminal is signed in as; the terminal has its own sign-in, `npx geniffy-cli login`.

## Path 2: a key limited to one space

For anyone who should reach one space and nothing else. Make the key with the account key, on a server:

```bash
curl -s https://api.geniffy.com/v1/keys \
  -H "Authorization: Bearer $GENIFFY_API_KEY" -H "Content-Type: application/json" \
  -d '{"space": "team_test", "name": "me", "expires_at": "2026-12-12"}'
```

The reply carries the key once (only a hash is kept) and its `id`. Check it is limited:

```bash
curl -s https://api.geniffy.com/v1/me -H "Authorization: Bearer $TEAM_KEY"
# {"name":null,"memory":"team_test","space":"team_test","limited":true}
```

Asking for any other space is refused with `403 out_of_scope`:

```bash
curl -s https://api.geniffy.com/v1/memories -H "Authorization: Bearer $TEAM_KEY" -H "X-Geniffy-Space: some_other_space"
# {"error":{"code":"out_of_scope","message":"This key is limited to the space \"team_test\"."}}
```

Connect the agent with the key in a header instead of a sign-in:

```bash
claude mcp add --transport http geniffy https://api.geniffy.com/mcp --header "Authorization: Bearer $TEAM_KEY"
```

With a limited key, the memory tools take no `space` argument: every call goes to the key's space.

To revoke the key, name its space too, or the call is refused with `422 bad_space`:

```bash
curl -s -X DELETE https://api.geniffy.com/v1/keys/<id> \
  -H "Authorization: Bearer $GENIFFY_API_KEY" -H "X-Geniffy-Space: team_test"
# {"id":<id>,"space":"team_test","revoked":true}
```

Or revoke it in the Geniffy app under **API keys**. `GET /v1/keys` with the same header lists the space's keys.

## In the Geniffy app

- **Skills, Review** has the **Approve before agents use them** switch, for skills that agents learn.
- **API, End users** lists the spaces of the account's end users.
