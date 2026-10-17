# Noted Wiki

A local-first desktop notes app: Markdown and HTML, wikilinks and backlinks, full-text search, Git integration, an MCP server, and AI from the provider you choose, in the cloud or on your own computer. Your notes are files on your disk, there is no account and no telemetry.

The [documentation site](https://fabriziosalmi.github.io/noted/) is the reference: installation, the editor, organising notes, search, Git, AI, export, settings, keyboard shortcuts, the MCP server and agent workflows. This wiki covers three things that sit across those pages.

## Pages

- **[What leaves your machine](What-Leaves-Your-Machine)**: local-first is true, and it has exactly three exceptions. Worth knowing which, and how to have none
- **[Letting an agent into your notes](Agents-And-MCP)**: the MCP server gives a client read **and write** access to your vault, including a delete that does not go through the trash
- **[What is being built](Roadmap)**: what is done and what is open, read from the issue tracker
- **[FAQ](FAQ)**

## Reference

[Installation](https://fabriziosalmi.github.io/noted/guide/installation) · [First run](https://fabriziosalmi.github.io/noted/guide/first-run) · [Editor](https://fabriziosalmi.github.io/noted/guide/editor) · [Organising notes](https://fabriziosalmi.github.io/noted/guide/organizing-notes) · [Search](https://fabriziosalmi.github.io/noted/guide/search) · [Git](https://fabriziosalmi.github.io/noted/guide/git) · [AI](https://fabriziosalmi.github.io/noted/guide/ai) · [Settings](https://fabriziosalmi.github.io/noted/reference/settings) · [Keyboard shortcuts](https://fabriziosalmi.github.io/noted/reference/keyboard-shortcuts) · [MCP server](https://fabriziosalmi.github.io/noted/reference/mcp-server) · [Agent workflows](https://fabriziosalmi.github.io/noted/reference/agent-workflows)

## Downloads, and what is signed

From the [releases page](https://github.com/fabriziosalmi/noted/releases/latest): a DMG per macOS architecture, a Windows installer, and an AppImage or `.deb` for Linux.

**The macOS builds are signed and notarised by Apple**, so they open without the unidentified-developer warning. **Windows and Linux are not code-signed yet**, so expect a SmartScreen or Gatekeeper prompt on first launch. That is stated in the README rather than left to be discovered, and it is the sort of thing worth checking before telling colleagues to install something.

The app checks for updates on launch and offers a one-click update. Nothing downloads without your say-so.
