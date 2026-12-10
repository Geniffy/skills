# The REST API

For any language without an SDK. Plain HTTPS with a bearer key; the Python and TypeScript SDKs are thin
layers over these calls. Full reference: https://docs.geniffy.com/api.md. The spec, for generating a
client: https://api.geniffy.com/v1/openapi.json.

## Base address and key

```text
https://api.geniffy.com
Authorization: Bearer <the GENIFFY_API_KEY value>
```

Keys are made in the Geniffy app under **API keys**. A key reaches its owner's memory and every space
beneath it: keep it on the server.

## Spaces

Name the end user in the `X-Geniffy-Space` header, or as `space` in the body or query string. What a request
spells out beats the header. Leave both out only for the account owner's own memory; a blank space is
refused with `bad_space`. `POST /v1/keys` with a space makes a key limited to that one user, for their own
app or device; `GET /v1/me` with it says `"limited": true`, and any other space is refused with
`out_of_scope`. Revoking one, `DELETE /v1/keys/{id}`, also names its space, or it is refused with `bad_space`.
For connecting a coding agent with such a key, see [agents.md](agents.md).

## The calls an integration needs

| Call | What it does |
| --- | --- |
| `POST /v1/memories` with `{"text": ...}`, `{"url": ...}` or `{"messages": [...]}` | Save a note, a web page, or a conversation as the framework holds it, tool calls and results included (`title` optional; `external_id` to update the same record later; `labels`, such as `{"channel": "email"}`, to filter recall by). Returns `201` with `source` |
| `POST /v1/memories` with `{"messages": [...], "session": "<your id>"}` | An agent's or a chat's next turns: each call adds its messages to one memory for the whole session, so send only what is new since the last call |
| `POST /v1/briefing` with `{"project": ..., "cue": ...}` | `briefing`: put it in an agent's system prompt at the start of a session or a task. Where things stand, what is due, the rules that apply, what happened, then the memories, each dated |
| `POST /v1/memories/file` (multipart, field `file`) | Save a file: PDF, Word `.docx`, PowerPoint `.pptx`, Excel `.xlsx`, or text (`.txt`, `.md`, `.csv`, `.html`) |
| `POST /v1/context` with `{"question": ...}` | `context`: put it above the user's message, as it is. Never empty; `empty: true` when nothing bears on the question |
| `POST /v1/ask` with `{"question": ...}` | An answer from memory only, or `answer: null` with a message saying why |
| `POST /v1/search` with `{"q": ..., "limit": 5}` | `memories`: the best matches, ranked, without judging relevance |
| `labels` on context, ask and search (`label=name:value` on a GET) | Keep to what sources carrying those labels said: every name must match, a list of values is any one of them |
| `DELETE /v1/sources?label=channel:gmail` | Delete every source carrying the labels, with what only they taught; up to 100 a call, `more: true` says call again |
| `GET /v1/sources/{id}` | Whether learning from a source has finished |
| `GET /v1/export` (with the user's space) | Everything held for one end user, as their own copy |
| `DELETE /v1/spaces/{space}` | Forget everything held for one end user |
| `POST /v1/skills/match` with `{"text": "<the error>
$ <the command>"}` | Skills: the fixes a coding session proved that bear on an error the moment it appears, best first, each with a `card` for the prompt; an unrelated error brings none |
| `GET /v1/skills` | Every skill, with its steps, how to check it, its proof and the errors it fixed |

## Responses and errors

JSON. Every response carries an `X-Request-ID` header: log it for any failed call, as it finds the call on
the Requests page of the Geniffy app. An error carries a code to branch on and a sentence written for a
person: https://docs.geniffy.com/errors.md. Retry `408`, `429` and `5xx` with backoff; retry a write only
when it never reached the API, or on `429`, so a note is never saved twice. Never retry `402`
(`allowance_used`): this month's use is up, saving resumes when the month resets (`GET /v1/usage` says when),
and search and recall keep working.
