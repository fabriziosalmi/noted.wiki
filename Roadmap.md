# What is being built

Read from the [issue tracker](https://github.com/fabriziosalmi/noted/issues) and its [milestones](https://github.com/fabriziosalmi/noted/milestones). Last brought up to date after release 1.7.1 (2026-10-17).

## Done

- **Views** ([Frontmatter views](https://github.com/fabriziosalmi/noted/milestone/2), #18 to #27): table and board views over frontmatter, with filter and sort and cells you edit that write back to the note. A database layer over plain Markdown files, which is the feature that separates a note app from a note **system**. See [Views](https://fabriziosalmi.github.io/noted/guide/views).
- **Localising the main process** (#34): the native menu and the update dialogs, and since 1.7.1 the messages from the app's background process, follow the language of the app.
- **Editor essentials** ([1.6.2 to 1.7.1](https://github.com/fabriziosalmi/noted/milestone/11)): find and replace, a right-click menu with spelling suggestions, zoom, Back and Forward between notes, the caret and the scroll kept when you return to a note, the window reopening where you left it, a formatting bar that stays on one row in a narrow window, text contrast raised to the WCAG AA ratio where it fell short, and keyboard and screen-reader access to the formatting bar and the menus.

## Open

### Notion import

Issues [#8](https://github.com/fabriziosalmi/noted/issues/8) to [#17](https://github.com/fabriziosalmi/noted/issues/17): a real importer rather than a file copy.

Everything hard about a Notion export gets its own issue: accepting and unzipping it (#9), **flattening the page tree** to Noted's one-level-subfolder model (#10), stripping the hash suffixes Notion appends to filenames and de-colliding what remains (#11), **rewriting intra-export links** after all that renaming (#12), converting Notion-flavoured Markdown blocks (#13), turning **database CSVs into Markdown tables** (#14), bringing attachments over and fixing media paths (#15), then a summary and progress UI (#16) and tests and docs (#17).

Anyone who has migrated out of Notion recognises that list: the export is technically complete and structurally hostile, and #11 and #12 together are where naive importers produce a vault full of broken links.

### Capture and interop

- [#91](https://github.com/fabriziosalmi/noted/issues/91): importers. Evernote shipped in 1.6.1; Logseq is next
- [#92](https://github.com/fabriziosalmi/noted/issues/92): an in-app PDF and attachment viewer, with links to a page
- [#182](https://github.com/fabriziosalmi/noted/issues/182): reading PDFs as sources for a note, which needs the viewer's PDF library

### To be confirmed

Postponed until decided: publishing the MCP server to a registry with a one-click bundle ([#89](https://github.com/fabriziosalmi/noted/issues/89)), a web clipper ([#90](https://github.com/fabriziosalmi/noted/issues/90)), publishing a note or folder as a static site ([#93](https://github.com/fabriziosalmi/noted/issues/93)), and signing the Windows builds and publishing to winget, Homebrew and Flathub ([#96](https://github.com/fabriziosalmi/noted/issues/96)).

### Platform

- [#33](https://github.com/fabriziosalmi/noted/issues/33): validating the window controls on real Windows and Linux machines, beyond the CI runners

## What this tells you

The tracker has no open bug report at the time of writing: the last one, an app that did not always quit on Windows ([#178](https://github.com/fabriziosalmi/noted/issues/178)), was traced to its cause and fixed in 1.7.0. What is open is a build list, in order, with the unglamorous prerequisites written down as their own issues rather than assumed. For evaluating whether a young project is being built carefully, that is a better signal than a feature list.
