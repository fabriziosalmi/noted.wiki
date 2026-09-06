# Letting an agent into your notes

Noted ships an MCP server, so an assistant or agent can work with your vault directly. It is genuinely useful and it is **read and write** access to your notes. Worth understanding before you connect one.

## What a connected client can do

| Tool | Effect |
| --- | --- |
| `list_notes` | Lists notes, newest first, optionally by folder |
| `read_note` | Returns a note's text and raw HTML |
| `search_notes` | BM25 full-text search with excerpts |
| `create_note` | Creates a note, failing if it exists |
| `update_note` | **Overwrites** a note, or appends when asked |
| `delete_note` | **Deletes the file. Permanently** |

Two of those deserve attention.

**`update_note` overwrites by default.** Appending is a parameter. A client that means to add a line and omits it replaces the note.

**`delete_note` does not use the trash.** The documentation flags it explicitly: the file is removed directly and it cannot be undone from within Noted. If your vault is a Git repository, that is your undo, which is one more argument for the Git integration being on.

## Building and running it

```bash
npm run build:mcp
node dist-mcp/index.cjs --notes-dir /path/to/notes
```

Without `--notes-dir`, the server tries Noted's standard macOS paths. **Pass it explicitly** when you have more than one vault, or when you want an agent limited to a subset of your notes. The directory you pass is the boundary, and it is the only boundary there is.

## Agent workflows

A Noted folder can act as an agentic workspace. The server scaffolds flat notes for workflows, tasks and subtasks, runs, reviews and output checks, and a shared runtime engine enforces the state machine, the approval gates and the task dependencies through `create_agent_workflow`, `append_agent_event`, `advance_agent_state`, `approve_agent_gate` and `reject_agent_gate`.

The design worth noticing: **the state machine is enforced by the engine, not by the agent's good behaviour.** An agent cannot skip a gate by deciding to, because advancing is a call that the engine either permits or refuses. That is the right way round, and it is what makes the approval gates mean something.

The schema, states and gate model are documented under [Agent workflows](https://fabriziosalmi.github.io/noted/reference/agent-workflows).

## Security around the server

- The local SSE server **rejects non-local Host and Origin requests**
- Remote access is a deliberate setting under **Settings → MCP → Remote access**, with a `cloudflared` helper if you want it
- HTML is sanitised through a shared DOMPurify policy across the renderer, the main process and the MCP server, so content arriving through a tool goes through the same filter as content you type

Turning on remote access makes your notes reachable from outside the machine. That is a decision with a blast radius, not a convenience toggle: everything in the tool table above becomes available wherever the tunnel ends.

## Working with it sensibly

1. **Keep the vault in Git**, and commit before an agent session. It is the only undo for `delete_note`
2. **Point `--notes-dir` at what the agent needs**, not at everything you have
3. **Leave remote access off** unless you have a specific reason and a specific endpoint
4. **Watch for `update_note` without `append`** in an agent that is supposed to be adding to a running document
5. **Read what it wrote.** An agent that files notes for you is only useful if the notes are right, and nobody else is checking
