# eng-notebook

A personal engineering notebook: an Obsidian vault of plain Markdown files, kept in git. The owner writes the notes. These are the house rules, for the owner and for any AI assistant working here.

## For AI assistants

- Read anything here for context. Create, edit, move or delete notes only when asked.
- When you write, follow the conventions below and say which files you touched.
- Long AI-written material (research, comparisons, drafts) does not belong in this vault. Put it in the sibling repo at `../ai-workspace/research/`, following `../ai-workspace/AGENTS.md`, and point to it from a note here with the `source` property.
- Never write passwords, tokens, keys, customer data, or performance and HR details about people.
- Leave `.obsidian/` and `Templates/` alone unless asked.
- Renaming or moving a note breaks every `[[link]]` to it. Update those links in the same change, or ask the owner to rename it inside Obsidian, which updates them.

## Layout

| Folder | What goes in it | File name |
| --- | --- | --- |
| `Projects/<Name>/` | One folder per project: an overview note plus working notes for that project | Overview is `<Name>.md`, same as the folder |
| `Tools/` | One page per tool | `<Tool name>.md` |
| `Docs/` | Knowledge base: how things work and why | A plain title |
| `Guides/` | How-to guides: one task, step by step | `How to <do the thing>.md` |
| `Meetings/` | Meeting and 1:1 notes | `YYYY-MM-DD HHmm <Title>.md` |
| `Decisions/` | Decision records | The decision as a short sentence |
| `Daily/` | Daily log | `YYYY-MM-DD.md` |
| `Templates/` | Note templates. `Templates/Bases/` holds the `.base` table definitions | |
| `Attachments/` | Images and other files embedded in notes | |
| vault root | `Home.md`, this file, and notes that have not been filed yet | |

One level of folders. `Projects/` is the only place with a subfolder per item. `Projects`, `Tools`, `Docs`, `Guides`, `Meetings` and `Decisions` each have a hub note named after the folder (`Projects/Projects.md`) that explains the folder and embeds its table.

Choosing a folder:

- Named after a product or system → `Tools/`
- Title starts with "How to" → `Guides/`
- Happened at a time, with people → `Meetings/`
- A choice between options → `Decisions/`
- Only matters to one project → that project's folder
- Anything else worth keeping → `Docs/`

## Note types

Start every note from its template in `Templates/`. The template supplies the properties.

| Type | Template | Properties |
| --- | --- | --- |
| Project | `Project Template` | `categories`, `status`, `start`, `end`, `people`, `url`, `tags`, `created` |
| Tool | `Tool Template` | `categories`, `url`, `tags`, `created` |
| Doc | `Doc Template` | `categories`, `tags`, `source`, `created` |
| Guide | `Guide Template` | `categories`, `tool`, `tags`, `created` |
| Meeting | `Meeting Template` | `categories`, `type`, `date`, `people`, `project`, `tags` |
| Decision | `Decision Template` | `categories`, `date`, `status`, `project`, `people`, `tags` |
| Daily | `Daily Note Template` | `tags` (always `daily`) |

Templates contain `{{date}}`, which Obsidian fills in. When creating a note outside Obsidian, replace it with today's date as `YYYY-MM-DD`.

## Properties

| Property | Type | Meaning |
| --- | --- | --- |
| `categories` | list of links | The hub note for the note's type, for example `"[[Projects]]"`. The tables filter on this, so never drop it |
| `status` | text | Projects: `planned`, `active`, `paused`, `done`. Decisions: `proposed`, `accepted`, `superseded` |
| `start`, `end` | date | Project start, and target or actual finish |
| `date` | date | When the meeting happened or the decision was made |
| `created` | date | When the note was created |
| `type` | list | Kind of meeting: `1-1`, `standup`, `planning`, `review` |
| `people` | list of links | People involved, for example `"[[Jane Doe]]"` |
| `project` | list of links | The project overview note or notes this belongs to |
| `tool` | list of links | The tool page or pages this is about |
| `source` | list | Where the content came from: a URL, or a path in the sibling repo such as `ai-workspace/research/2026-12-24-topic.md` |
| `url` | text | The one main link: the Jira epic, the tool's home page |
| `tags` | tags | Cross-cutting topics |

- Reuse these names before inventing a new property. Keep names short and lowercase.
- Dates are always `YYYY-MM-DD`.
- Quote links inside properties: `"[[Splunk]]"`.

## Links and tags

- Link with `[[Note name]]`. Link the first mention of a project, tool, person or concept in a note.
- A link to a note that does not exist yet is fine. It marks something worth writing later.
- Tags are lowercase, hyphenated, and plural when they name countable things. Use one for a topic that cuts across folders and does not need its own note. The starter list is on `Home.md`; add new tags there.
- Prefer a link over a tag whenever the thing could be a note.
- Otherwise write standard Markdown. The only Obsidian-specific syntax in use is `[[links]]`, `![[embeds]]` and properties.
- No `/ \ : # ^ [ ] |` in file names.

## Common requests

- **New project "X":** create `Projects/X/X.md` from `Project Template`. Fill in `status`, `start` and `created`.
- **Meeting note:** create `Meetings/YYYY-MM-DD HHmm Title.md` from `Meeting Template`. Fill in `date`, `type`, `people` and `project`.
- **Decision:** create `Decisions/<decision as a sentence>.md` from `Decision Template`. Fill in `date`, `status` and `project`.
- **Keep a research finding:** write the takeaway in the owner's words in a `Docs/` note or the relevant project folder, and set `source` to the research file's path.

## The sibling repo

`../ai-workspace` holds AI-written research (`research/`), prompts, skills in development and prototypes. Read it freely. Research goes there, not here.
