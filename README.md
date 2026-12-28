# 5W+H document review

A skill for Claude that tells you what each section of a document contains, without you having to read it all first.

It works through a document section by section and answers six questions about each one: **What, Who, When, Where, Why and How** (5W+H).

## What you get

| Output | What it is | Good for |
|---|---|---|
| **Reading tables** | One short table per section, with up to 20 words per answer | Understanding a document quickly |
| **Index** (optional) | One spreadsheet with a row per section, plus topic tags and key terms | Searching and comparing several documents |

The skill describes what a document says. It does not critique it or suggest changes unless you ask.

## Example

This is a made-up section.

**Section 3: Data retention.** Sets out how long customer records are kept.

| Question | Answer |
|---|---|
| **What** | Retention periods for customer records |
| **Who** | Data owners; Records team |
| **When** | 7 years after account closure |
| **Where** | CRM and archive systems |
| **Why** | To meet legal obligations |
| **How** | Not stated |

## How it works

```
Read document -> List sections -> You check -> First 3 sections -> You check -> The rest -> Final check
```

Claude stops twice so you can correct things early:

1. **After listing the sections**, to agree what gets a table. If you are building an index, you also agree the tags and standard names here.
2. **After the first three sections**, to check the format.

## Install

### Claude Code

Copy this folder to one of these places, keeping the name `5wh-document-review`:

- **All your projects:** `~/.claude/skills/5wh-document-review/`
- **One project:** `.claude/skills/5wh-document-review/` inside that project

### Claude on the web or desktop

1. Put `SKILL.md` in a folder called `5wh-document-review` and zip the folder.
2. In Claude, go to **Plugins > Add > Upload plugin**.
3. Choose the ZIP file.

Uploading makes a separate copy. If `SKILL.md` changes here, upload it again.

## Use

Attach a document and ask for what you need:

- **One document:** "Use the 5wh-document-review skill on this document. I only need the reading tables."
- **Several documents:** "Use the 5wh-document-review skill on these documents and build an index so I can compare them."
- **Adding to an index:** "Use the 5wh-document-review skill to add this document to my existing index." Attach the index too.

## Reading the results

| You see | It means |
|---|---|
| **Not stated** | The section does not say |
| **Not captured: [topic]** | The section covers this, but it did not fit in the table |

## Limits

- **The tables are summaries.** Use them to find the right section, then check the original for exact wording.
- **Claude can make mistakes.** Check names, dates and figures before relying on them.
- **Tags need to stay consistent.** Reuse the same tag list for every document, or comparisons will not line up.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The instructions Claude follows |
| `README.md` | This guide |
| `LICENSE` | The MIT licence |

Keep reviewed documents and their tables out of this repository if they contain private or internal information.

## Licence

Released under the [MIT Licence](LICENSE).

## Acknowledgements

Written by Edafe Onerhime with help from Claude.
