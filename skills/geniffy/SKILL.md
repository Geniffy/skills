---
name: geniffy
description: Add long-term memory to an app or AI agent with Geniffy (Python and TypeScript SDKs named geniffy, or the REST API). Use when the user wants their app or agent to remember each of its users across sessions, asks to integrate Geniffy, or the code uses GENIFFY_API_KEY, client.space(), wrap(), context(), ask(), briefing(), session() or memories.add().
---

# Building with Geniffy

Geniffy gives an app a memory of each of its users. The app saves what a user says, and before its model
answers, it asks Geniffy what is known that bears on the question. Every memory keeps the sentence it came
from, and when nothing is known, Geniffy says so in words instead of returning nothing. An agent opens each
session with a briefing (where things stand, what is due, the rules that apply, what happened) and saves every
turn, tool calls included, into one memory for the session.

Docs: https://docs.geniffy.com (every page has a Markdown copy: add `.md` to its address).

## The integration, in eight steps

Do these in order, keep the change small, and match the project's own style.

1. **Install the SDK** for the project's language: `pip install geniffy` (Python 3.9+) or `npm install
   geniffy` (Node 18+, Deno, Bun, edge). Any other language uses the REST API: see
   [references/rest.md](references/rest.md). Read the key from the `GENIFFY_API_KEY` environment variable
   only: never hard-code it, never send it to a browser, never log it.
2. **One client per process**, reused: `Geniffy()` in Python (`AsyncGeniffy()` in async code), `new
   Geniffy()` in TypeScript. Both read `GENIFFY_API_KEY` themselves.
3. **One space per end user.** Where the code knows which user a request is for, bind a client to them
   once and use only that below: `mem = client.space(f"user_{user_id}")` /
   ``const mem = client.space(`user_${userId}`)``. A space exists from its first write. Never call memory
   methods on the unbound client for an end user's data: that writes to the account owner's own memory,
   with every user mixed together. `space()` refuses a blank or missing id, so where a request can arrive
   without a signed-in user, skip memory for it rather than binding.
4. **Save what is worth remembering.** After a user tells the app something about themselves, their work
   or their plans: `mem.memories.add(text)`. A whole conversation, as the framework already holds it:
   `mem.memories.add(messages=history)` / `mem.memories.add({ messages: history })`. An agent or a chat that
   keeps going saves every turn into one memory for the session, tool calls and results included: make
   `run = mem.session(session_id)` once, then call `run.save(messages)` with the whole conversation after each
   turn; only what is new is sent. Files (PDF, Word .docx): `add_file` / `addFile`. Web pages: `add(url=...)` /
   `add({ url })`.
5. **Recall before the model answers.** Where the app calls the Anthropic or OpenAI SDK itself, wrap that
   client for the user and the conversation, and use what comes back the same way: `claude =
   mem.wrap(Anthropic(), session=chat_id)` / `const claude = mem.wrap(new Anthropic(), { session: chatId })`.
   Before each reply the user's briefing goes in the system prompt, after the app's own; after the final answer
   the run is saved, tool calls included. Those calls then need no `context()` or `memories.add()` of their
   own. Streaming goes through `create` with streaming on: see the references for the exact calls. Otherwise,
   put `mem.context(question)` above the user's message in the prompt, as it is. It is never empty: when nothing is known it returns a sentence telling the model to say so,
   so add no fallback of your own. For a direct answer instead, `mem.ask(question)`; when its `answer` is
   null, say nothing is known. An agent opens each session, and each new task, with
   `mem.briefing(project=..., cue=task)` in its system prompt instead: where things stand, what is due, the
   rules that apply, what happened, then the memories that bear on the task.
6. **Let users be forgotten.** Wherever the app deletes a user or their data, also call
   `client.forget_space(f"user_{user_id}")` / ``client.forgetSpace(`user_${userId}`)``.
7. **Handle errors.** Catch `AuthenticationError` (a wrong or revoked key), `UnreadableError` (a file or
   page that could not be read; `error.source.error` says why) and `UsageLimitError` on saves (this month's
   use is up; search and recall keep working, so let the reply go on). The SDKs already retry busy and network
   errors, and never save a note twice. Log the request id of any failed call (`error.request_id` /
   `error.requestId`): it finds the call on the Requests page of the Geniffy app.
8. **One small test** that writes a note to a test space, waits with `mem.sources.wait(id)`, checks
   `mem.context(...)` mentions it, then erases the test space with `forget_space`.

## Choosing the call

| The app needs | Use |
| --- | --- |
| Replies from the Anthropic or OpenAI SDK with memory in, and each run saved (most apps) | `space(id).wrap(model_client, session=chat_id)` |
| Memory in a prompt the app builds itself | `context(question)` |
| An agent's start of a session or a new task: where things stand, what is due, the rules, what happened | `briefing(project=..., cue=task)` |
| An agent's or a chat's turns, saved as they go into one memory | `session(session_id).save(messages)` |
| An answer in words, or a plain "nothing known" | `ask(question)` |
| The memories themselves, ranked, to filter or show | `search(query, limit=...)` (it ranks, it does not judge relevance) |
| What is lastingly true about a person, and what is going on now | `profile(name)` |
| What to read before talking to someone | `brief(name)` |

Learning takes a few seconds after a write. In a request that writes then immediately reads, wait on the
source first: `mem.sources.wait(source.id)`.

## Frameworks

Every framework integration is the same two calls: `context()` before the model, `memories.add()` after.
Four frameworks have a package that does more, opening with the briefing and saving each run whole, tool calls
included, into one memory for the conversation; when the project already uses one of them, use it:

| Framework | Install | The change |
| --- | --- | --- |
| Vercel AI SDK | `npm install geniffy-ai-sdk` | ``model: withGeniffy(model, { space: `user_${userId}`, session: chatId })`` |
| LangChain | `pip install langchain-geniffy` | `middleware=[GeniffyMemory(space=lambda runtime: f"user_{runtime.context.id}")]` with a checkpointer, run with `{"configurable": {"thread_id": chat_id}}` |
| LlamaIndex | `pip install llama-index-memory-geniffy` | `GeniffyMemoryBlock(space=f"user_{user_id}")` in `Memory.from_defaults(session_id=chat_id, memory_blocks=[block])`, then `await block.save(memory)` after `agent.run` |
| OpenAI Agents SDK | `pip install openai-agents-geniffy` | `Runner.run(..., context=user, run_config=memory.run_config())` with `memory = GeniffyMemory(space=lambda u: f"user_{u.id}")`, then `await memory.save(user, result, session=chat_id)` |

For LangGraph, Pydantic AI, AutoGen, CrewAI, Agno, Mastra, Google ADK, Microsoft Agent Framework, Strands Agents, Haystack,
LiveKit, Pipecat, Vapi, Retell, Bolna, WhatsApp, Telegram, Slack, Twilio, Amazon S3, Confluence, GitHub, Gmail, Google Calendar, Google Drive, Linear, Notion, OneDrive, website and Zendesk syncs, the Anthropic, OpenAI and Gemini SDKs, n8n, Zapier and Make, and for the four above without their package, see
[references/frameworks.md](references/frameworks.md): each has a tested page.

## Skills: what worked, at the moment it is needed

An agent that saves its runs with their tool calls (`session().save()`, `wrap()`, or a coding tool with a Geniffy
plugin: Claude Code, Cursor, Codex, OpenCode) gets skills: a fix a run proved, with its steps, kept and handed back
the moment the same error appears. When one of the agent's tools fails, ask for the skills that bear on the error and
put each `card` into its next prompt; afterwards, say whether the work then passed:

```python
found = mem.skills.match(error, command=command, project="billing")   # [] when nothing fits
hint = "\n\n".join(s["card"] for s in found)
mem.skills.outcome(found[0]["id"], helped=True)                     # False when the same error came back
```

In TypeScript, `mem.skills.match(error, { command, project })` and `mem.skills.outcome(id, { helped })`; over REST,
`POST /v1/skills/match` with `{"text": "<the error>\n$ <the command>"}`. An unrelated error brings an empty list.
`skills.report(month)` tells a month in numbers. Guide: https://docs.geniffy.com/recall/skills.md

## References

- [references/python.md](references/python.md): the Python SDK, every call.
- [references/typescript.md](references/typescript.md): the TypeScript SDK, every call.
- [references/rest.md](references/rest.md): the REST API, for any other language.
- [references/frameworks.md](references/frameworks.md): where each framework puts the two calls.
- [references/agents.md](references/agents.md): connecting a coding agent, with a sign-in or a key limited to one space.

## Never

- Put the key in client-side code, a repository, or a log line. A user's own app gets a key limited to
  that user (`client.space(id).keys.create()`), never yours.
- Write an end user's data without a space, or reuse one user's space for another.
- Add a fallback when `context()` says nothing is known: pass its sentence through.
- Save passwords, API keys or other secrets as memories.
