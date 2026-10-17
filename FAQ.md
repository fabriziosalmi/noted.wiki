# FAQ

### Where are my notes stored?

As files on your disk, in Markdown or HTML. There is no database to export from and no account to close. That is the point of the design, and it also means your backup strategy is whatever you already do for files, plus the Git integration if you want history.

### Does anything get sent anywhere?

Only three things, all opt-in: a cloud AI provider if you choose one; Git and GitHub if you set them up (a push, a pull request, a gist); and a web page you ask to make a note from. Separately, an update check on launch asks GitHub whether a newer release exists and downloads nothing without your approval. No telemetry. See [What leaves your machine](What-Leaves-Your-Machine).

### Can I use AI without sending my notes to anyone?

Yes. Choose LM Studio or Ollama as the provider and everything stays on the machine. Leave the model blank and Noted auto-detects one.

### Does PII masking make it safe to use a cloud model on confidential notes?

No. It is a best-effort filter over common patterns, and the documentation says so. It catches an email address; it does not catch a client name or a sentence that is sensitive because of what it says. For confidential content, use a local provider.

### The Windows installer warns me it is untrusted

Windows and Linux builds are not code-signed yet, so a SmartScreen or Gatekeeper prompt on first launch is expected. The macOS builds **are** signed and notarised by Apple and open cleanly.

### Can I open my existing Markdown folder?

Noted works on a folder of files, so yes in principle. A Notion export is a different matter: the importer that handles the flattening, filename de-collision and link rewriting is being built now, tracked as issues #8 to #17. See [What is being built](Roadmap).

### Does it have databases, like Notion?

Yes, as views over frontmatter: tables and boards, filtered and sorted, with cells you edit that write back to the note. They work on plain Markdown files, so the notes stay readable outside Noted. See [Views](https://fabriziosalmi.github.io/noted/guide/views).

### What can an MCP client do to my notes?

Read, search, create, overwrite and **delete**. `delete_note` removes the file directly and does not go through the trash. Keep the vault in Git and commit before an agent session. See [Letting an agent into your notes](Agents-And-MCP).

### Is the MCP server reachable from outside my machine?

Not by default. The local SSE server rejects non-local Host and Origin requests, and remote access is a deliberate setting under Settings → MCP → Remote access. Turning it on makes every note tool reachable wherever the tunnel ends.

### How do wikilinks and backlinks work?

`[[Note name]]` creates a link, and the target note shows what points at it, with a per-note connections panel. Combined with full-text search and quick open, that is the navigation model: no folders required, though folders exist.

### Which keyboard shortcut opens the switcher?

`⌘K` opens Quick Open (`⌘P` prints). With text selected in a note, `⌘K` links it instead. The full list is in the [keyboard shortcuts reference](https://fabriziosalmi.github.io/noted/reference/keyboard-shortcuts).

### Can I export?

HTML, Markdown, PDF and DOCX, plus a quick-capture window for getting something down without opening the app properly.

### How do I report a problem, or help?

[Issues](https://github.com/fabriziosalmi/noted/issues), with `good first issue` labelled for contributors. Security vulnerabilities go through [SECURITY.md](https://github.com/fabriziosalmi/noted/blob/main/SECURITY.md) rather than a public issue.
