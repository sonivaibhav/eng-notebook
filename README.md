# eng-notebook

My engineering notebook: an Obsidian vault kept in git. The notes are plain Markdown files, so they stay readable in VS Code, in Bitbucket, and in whatever comes after Obsidian.

The structure follows the approach Steph Ango describes at https://stephango.com/vault, trimmed for work: a handful of folders, properties in place of deep nesting, and tables (Bases) that build themselves from those properties.

## Layout

```
eng-notebook/
├── Home.md          Start page: active projects, recent notes, unfiled notes, tags
├── Projects/        One folder per project, each with a one-page overview
├── Tools/           One page per tool (Splunk, Dynatrace, internal tools)
├── Docs/            Knowledge base: how things work and why
├── Guides/          How-to guides: one task, step by step
├── Meetings/        Dated meeting and 1:1 notes
├── Decisions/       Short decision records
├── Daily/           Daily log, one note per day
├── Templates/       Note templates, plus Bases/ (the table definitions)
├── Attachments/     Images and files dropped into notes
├── AGENTS.md        Conventions, for me and for AI assistants
└── CLAUDE.md        Points Claude Code at AGENTS.md
```

Three rules keep it tidy:

1. **One level of folders.** Only `Projects/` has a subfolder per item. Everything else is flat.
2. **The folder says what kind of note it is. Links and properties say what it is about.** A meeting note lives in `Meetings/` and points at its project; the project page lists it without any filing on my part.
3. **A note in the vault root has not been filed yet.** New notes land there, and Home lists them until they are moved.

`Projects`, `Tools`, `Docs`, `Guides`, `Meetings` and `Decisions` each have a hub note named after the folder (`Projects/Projects.md`) that says what belongs there and shows a table of everything in it. Full conventions are in `AGENTS.md`.

## First-time setup

1. Clone this repo next to `ai-workspace`, so the two folders are siblings.
2. Run `git remote -v`. Before any work notes go in, `origin` must be the company Bitbucket repo, not a personal GitHub. If it is not, fix it with `git remote set-url origin <bitbucket-url>`.
3. In Obsidian choose **Open folder as vault** and pick `eng-notebook`. Templates, daily notes and Bases are already configured. Only core plugins are used.
4. In **Settings → Hotkeys**, give these three commands a shortcut:
   - `Daily notes: Open today's daily note`
   - `Unique note creator: Create new unique note` (this is "new meeting note")
   - `Templates: Insert template`
5. Open `Home` and pin the tab.
6. In VS Code, open `eng-notebook.code-workspace` to get both repos in one window.

## Everyday use

| To | Do this |
| --- | --- |
| Log the day | Open today's daily note and write under **Log**. Notes created or dated that day, and notes that link to it, appear under **From this day**. |
| Take meeting notes | Create a unique note. It lands in `Meetings/` with the template applied. Add a title after the timestamp, then fill in `people` and `project`. |
| Start a project | New folder `Projects/<Name>`, new note `<Name>` inside it, insert **Project Template**. |
| Document a tool | New note in `Tools/`, insert **Tool Template**. |
| Explain how something works | New note in `Docs/`, insert **Doc Template**. |
| Write a how-to | New note in `Guides/` titled `How to ...`, insert **Guide Template**. |
| Record a decision | New note in `Decisions/` titled as the decision, insert **Decision Template**. |
| Save the day's work | Commit and push from VS Code or the terminal. |

Dates in properties are clickable: the `date` on a meeting or decision opens that day's daily note.

Bitbucket is the backup and the history. Links between notes only work inside Obsidian; Bitbucket shows `[[links]]` as plain text.

## ai-workspace

AI-written research lives in the sibling repo `../ai-workspace`, not here, so this vault stays my own writing.

- **VS Code** sees both repos through `eng-notebook.code-workspace`.
- **Claude Code**, started from either repo's root, can read the other one. `.claude/settings.json` lists the sibling as an additional directory; accept the trust prompt the first time.
- **Notes cite research** in the `source` property, as a path from the folder that holds both repos: `ai-workspace/research/2026-12-24-topic.md`.

Obsidian only sees files inside the vault, so those paths are not clickable there. Two ways to get closer, if wanted:

- **Second vault.** Open `ai-workspace` as its own vault to read research in Obsidian. The command **Copy Obsidian URL** in that vault gives a clickable link to paste into a note here.
- **Symlink.** From this folder run `ln -s ../ai-workspace/research Research`. Research files then show up inside this vault and work with `[[links]]`, backlinks and search. `Research` is already git-ignored. The trade-off: Obsidian's help strongly advises against symlinks in a vault and warns they can cause data loss or crashes. This one points at a folder with its own git history, which limits the damage. Undo it with `rm Research` (no trailing slash).

## What stays out

No passwords, tokens or keys. No customer data. No performance or HR notes about people. This is a git repo on a company server, so write as if a colleague may read it.

## Optional extras

- Obsidian publishes agent skills that teach Claude Code and other assistants its file formats (properties, links, Bases): https://github.com/obsidianmd/obsidian-skills. Worth installing if outside plugins are allowed.
- Community plugins are not needed. If they are allowed on this machine, the two worth a look are Templater, which can apply a template to every new note in a folder, and Obsidian Git, which commits from inside Obsidian.
