# What is being built

Read from the [issue tracker](https://github.com/fabriziosalmi/noted/issues), which is unusually legible: the open issues are two coherent epics plus two platform items, rather than a pile of unrelated requests.

## Views

Issues [#18](https://github.com/fabriziosalmi/noted/issues/18) to [#27](https://github.com/fabriziosalmi/noted/issues/27): structured views over the vault, built on frontmatter.

The sequence is the interesting part, because it is in dependency order rather than in order of visibility:

1. **A frontmatter field index across the vault** (#18), then **schema inference** for field types (#20). You cannot offer a table until you know what the columns are
2. **A view data model and persistence** (#19)
3. **A read-only table view** (#21), then **filter and sort** (#22)
4. **Inline cell edit writing back to frontmatter** (#23). The point at which a view stops being a report and becomes an interface
5. **A board view grouped by a select field** (#24)
6. **Create-note-into-view** (#25), the **Views section and switcher** (#26), then **tests and docs** (#27)

That is the shape of a database layer over plain Markdown files, which is the feature that separates a note app from a note **system**. Worth knowing if you are choosing between tools today: it is not there yet, and it is being built deliberately.

## Notion import

Issues [#8](https://github.com/fabriziosalmi/noted/issues/8) to [#17](https://github.com/fabriziosalmi/noted/issues/17): a real importer rather than a file copy.

Everything hard about a Notion export gets its own issue: accepting and unzipping it (#9), **flattening the page tree** to Noted's one-level-subfolder model (#10), stripping the hash suffixes Notion appends to filenames and de-colliding what remains (#11), **rewriting intra-export links** after all that renaming (#12), converting Notion-flavoured Markdown blocks (#13), turning **database CSVs into Markdown tables** (#14), bringing attachments over and fixing media paths (#15), then a summary and progress UI (#16) and tests and docs (#17).

Anyone who has migrated out of Notion recognises that list: the export is technically complete and structurally hostile, and #11 and #12 together are where naive importers produce a vault full of broken links.

## Platform

- [#33](https://github.com/fabriziosalmi/noted/issues/33): validating cross-platform window controls on real Windows and Linux
- [#34](https://github.com/fabriziosalmi/noted/issues/34): localising the main process, meaning the auto-update dialogs, the native menu and error toasts

The second is a good marker of how far localisation has gone: the app already ships six locales with a **locale-parity test that fails CI if any of them is missing a key**, and what remains is the native chrome outside the renderer.

## What this tells you

The tracker has no open bug reports. It is a build list, in order, with the unglamorous prerequisites written down as their own issues rather than assumed. For evaluating whether a young project is being built carefully, that is a better signal than a feature list.
