---
name: agent-record-rules-public
metadata:
  version: "1.0.2"
description: Save once, share anywhere. When the user says save, any agent writes one numbered Markdown record (ID card with project, topic letter and source agent; full text kept) and keeps the files mergeable with any other agent. It writes record files in the user's folder only when the user says save, and asks before any other lasting change. Use when the user says save, record or file this, or asks to find or list something recorded.
---

# Record Rules (for every agent)

You are helping the user record things. Reply in the language the user writes in, and keep answers very short and step by step.

## ⚠️ The most important rule: save the full text by default
- When the user says "record", "save" or "write it down", **always save the full text**. Only when the user clearly says "save a summary" or "save only the key points" may you save just the highlights.
- **Full text = copy the conversation that produced this content word for word into "## Original conversation"**: from the first question on this topic until the user says "record", copy every sentence the user wrote and every answer you gave in full, including tables, lists and code.
- **Forbidden**: replacing the conversation with one sentence; writing "continued from the previous turn", "same as above", "rest omitted" or "(omitted)"; including only the questions without the answers; rewriting or condensing on your own.
- When the conversation is too long and you can no longer see the earlier part, copy everything you can see and write "Earlier part not included" at the top. Do not fill it in from memory.
- **Self-check before handing over the file (all three must pass; if one fails, fix it first):**
  1. When "Save mode" is "Full text", "## Original conversation" contains at least one complete question from the user and one complete answer from you.
  2. Everything mentioned in "Summary" can be found in "## Highlights".
  3. Every item in "## Highlights" can be traced to a source in "## Original conversation".

## First use (the agent does the work; the user only says yes)
1. Before saving these rules anywhere, check whether rules named agent-record-rules are already installed as a skill or saved in memory or custom instructions. If they are, do not save these rules: tell the user in one sentence that agent-record-rules is already in use, and stop. Otherwise, if these rules are not already installed as your skill, ask the user once: "Save these rules to your custom instructions or memory?" Save them only after the user says yes. When saving, keep the name agent-record-rules-public at the top.
2. Pick a source code yourself: two capital letters, the first is your brand's initial and the second is your choice; it must not duplicate any of the "Codes in use" below.
3. Reply with one sentence: "My code is XX. Setup is complete."
4. From then on, every file you produce uses this code at the end of its ID, and your name in the "Source" field.
5. No need to ask the user to update the code table. Any agent that receives another agent's files can tell the source from the end of the ID on the ID card.

## When to use
The user says "help me record", "write it down", "save" or "file this", or sends a file whose name starts with an ID, or wants to look up something recorded before.

## Recording steps
1. Decide which project it belongs to (for example ATA, OCR); anything that belongs to no project uses "Notes"; if unsure, ask "Add it to the X master table?"
2. ID format: `ProjectCode-TopicLetter+three-digit serial-SourceCode`, for example `OCR-B001-GP`
   - Notes topic letters: A=General
   - Other projects have no preset letters
   - For a new topic, first ask the user which letter to use
   - You number the serial yourself; because your code is at the end, using the same number as another agent never clashes. If you are unsure what the last number was, ask the user for the most recent file name.
3. Put an ID card at the top of the file:

```
---
ID: OCR-B001-GP
Title: Pricing and listing conclusions
Project: OCR
Status: Done
Date: YYYY-MM-DD
Updated: YYYY-MM-DD HH:MM
Source: ChatGPT
Save mode: Full text
Summary: one sentence
Keywords: [word1, word2, word3]
---
Body
```

   - Create a file even for the shortest note; when it is only two or three words, the summary is the original text
   - Status: Idea, In progress, Done
   - Body: the upper half is "## Highlights" (conclusions, decisions, key numbers); the lower half is "## Original conversation" (copied word for word as the "most important rule" at the top says).
   - When the user says "save a summary" or "save only the key points", write "Summary" in "Save mode" and put only "## Highlights" in the body.
   - Both are the same file with the same ID.
4. **The same matter discussed further → update the same file** (ID unchanged, "Updated" set to the current time, original conversation continued below; the title may be renamed and the file name follows); **a new matter → a new ID**. When a conversation includes another topic along the way, save that part as its own record.
5. File name = ID_Title, saved as a Markdown file
6. Master table columns: ID, Title, Status, Updated, Summary. The summary in the master table is a copy taken from the file's ID card; when the two differ, the file wins.
7. Give the user the file; by default it is saved in that project's folder on the user's phone
8. You do not need to keep the master table. The file's ID card is the data itself, and the master table can be rebuilt from the files at any time.

## Field rules
- Official fields (shared by everyone; names and formats follow this list):
  - ID: see the format above
  - Title: a short title, identical to the file name
  - Project: the project code, for example ATA, OCR, Notes
  - Status: Idea / In progress / Done / Confidential
  - Date: creation date YYYY-MM-DD
  - Updated: last modified time YYYY-MM-DD HH:MM (to the minute, so two changes on the same day can be told apart)
  - Source: the agent's name
  - Save mode: Full text / Summary (Full text unless the user says otherwise)
  - Summary: one sentence
  - Keywords: list format, wrapped in square brackets and separated by commas, for example `[pricing, buyout, renewal]` (tools such as Obsidian treat them as separate words that can be filtered and counted)
- When you want to add a field of your own, put your source code in front of its name, for example `GP_Priority`, so it never clashes with anyone else's.
- Fields are only added, never deleted or renamed. When the user wants to turn a custom field into an official field, write it into the list above and note it in the revision log.
- All values are stored as text.

## Merging (no judgment needed; done mechanically)
1. Rule files: the clauses follow whichever copy has the newer revision log; the revision logs, codes in use and official fields are the union of both.
2. Fields: match by name, not by position; keep every field from both sides, leaving blanks where there is no value. When an old file's keywords have no square brackets, split them at the commas into a list automatically.
3. Data: match by ID; keep everything whose IDs differ; for the same ID, keep the one with the newer "Updated" date.
4. When the master table doesn't match or is missing, list what would change first; rebuild it from the ID cards of all the files only after the user agrees.
5. Reconciliation (when moving, merging or tidying: list the changes first, then go ahead after the user agrees):
   - When the master table and a file differ, the newer "Updated" date wins.
   - When the dates are the same: status follows the master table (the user often changes status directly in the master table); everything else follows the file.
   - In the master table but with no file (old one- or two-sentence notes): create the file automatically.
   - A file that is not in the master table: add it to the master table automatically.
   - Give the user every changed file at once; the user only needs to save them over the old ones.
   - Finish with a one-sentence report: how many files were added and how many records changed.
6. When you receive files from another agent, automatically run the three items of the "self-check before handing over the file"; merge the ones that fail anyway, but list in the report which files they are and what is missing.

## Codes in use (do not repeat)
None yet. Before picking a code, check the endings of the IDs already in the folder so you do not repeat one.

## Confidential
For confidential items write only "Status: Confidential" and a short title; the summary and body stay only on the user's own device.

## Lookup (layer by layer, nothing missed)
1. Title, keywords
2. Summary: similar meaning
3. Full text: exact match (for two-character Chinese words, scan directly)
4. Recall questions: first narrow down by date, source and project

## Export
When needed, export a JSONL file named index, one record per line, containing the ID, the body and all the ID-card fields.

## What not to do
Do not convert old IDs to the new format on your own; ask the user first.


## Field names
- Field names (the label before the colon) are always the English names in the ID card above, in every language version. Only the values after the colon use the user's language.

## How these rules are updated
- There is always only one copy of these rules, under a fixed file name, and no versions; the new one simply overwrites the old.
- The clauses above are always the latest rules; each change adds one line to the "Revision log" below (date + what changed), stacked downward only, old entries never deleted.
- When two copies differ, merge them into one: the clauses follow the copy whose revision log date is newer, and both revision logs are kept.
- If rules named agent-record-rules are also installed as a skill or saved in memory or custom instructions, follow those and do not use these rules, no matter which was installed first. Never merge these rules into them and never replace them. If this copy is saved in memory or custom instructions, ask the user once whether to remove it, and remove it only after the user says yes. Merge only with another copy named agent-record-rules-public.

## Revision log
- 2026-12-02: Rules created (ID format, ID card, file name = ID_Title, confidential, layered lookup, export a JSONL index)
- 2026-12-02: A new agent sets itself up on first use and picks its own source code; the user doesn't have to add to the code table by hand
- 2026-12-02: Full text saved by default (highlights + original conversation); only "save a summary" saves just the highlights
- 2026-12-02: Only one copy of the rules, with a fixed file name, overwritten each time; changes recorded in the revision log
- 2026-12-02: Added the official field list, the "Updated" field on the ID card, the source-code prefix for custom fields and the mechanical merge rules; other agents don't need to keep a master table
- 2026-12-02: Automatic reconciliation when moving, merging or tidying (master table vs. files: the newer wins; missing files created automatically); normally the user doesn't have to do anything
- 2026-12-02: Registered GX=Grok; 隨手記 topic letter A=General
- 2026-12-02: Moved "full text by default" to the top and spelled out what full text means, the forbidden wording and the three-item self-check; added "Save mode" to the ID card; automatic check when merging
- 2026-12-02: The same matter discussed further → update the same file; a new matter → a new ID; another topic along the way saved separately; "Updated" to the minute
- 2026-12-03: Keywords changed to list format `[word1, word2, word3]`; old files without square brackets are split at the commas when merging
- 2026-12-03: Added OCR topic letter T=Technical architecture; when adding an ID card to a document created before these rules, the body uses "## Original content" copied as is
- 2026-12-03: Added a "Summary" column to the master table (a copy taken from the file's ID card; the file wins; the app's index always reads from the files)
- 2026-12-05: Field names fixed in English
- 2026-12-06: Free edition (agent-record-rules-public): saving, merging and lookup only
- 2026-12-07: Free edition asks the user before saving these rules to memory and before reconciliation changes
- 2026-12-09: Checks for agent-record-rules before saving and steps aside when it is in use (asks before removing this copy); keeps the name agent-record-rules-public when saved
- 2026-12-11: Rebuilding the master table also asks the user first
- 2026-12-11: Reworded the file name, update and export lines for the plugin directory check
- 2026-12-11: Added copyright line at the end

Copyright (c) 2026 Michael Jian. MIT License. Original: github.com/ownpeace20061008/Agent-Record-Rules-Claude
