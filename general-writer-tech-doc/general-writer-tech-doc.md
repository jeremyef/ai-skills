---
name: general-writer-tech-doc
description: "Write or update technical documentation — installation guides, setup walkthroughs, configuration references, API guides, CLI tool docs, or any step-by-step technical procedure. Use whenever the user asks to write, draft, or update a technical guide, document a process or workflow, convert a completed task into reusable instructions, or reformat existing technical content into a consistent structure. Do NOT use for narrative project briefs, status updates, high-level overviews, or conversational troubleshooting — this skill is specifically for procedural, step-by-step technical documents meant to be followed by a reader."
---
 
# General Technical Documentation Writer
 
Writes step-by-step technical guides and procedural documentation in a consistent, reusable format. Guides are written for **reuse** — imperative tense, as if instructing a future reader doing this for the first time — never as a past-tense log of what was done.
 
## Core principle
 
Every command a reader is expected to run must be immediately followed by an explanation of what it does. Every gotcha or edge case encountered in practice must be captured inline, not silently smoothed over. The guide should let someone reproduce the exact outcome without needing to ask follow-up questions.
 
---
 
## Structure
 
### Always include
 
**1. Version banner** (blockquote, top of document, before any heading)
 
One field per line, with a blank `>` line between each field so it renders as separate lines rather than collapsing. Include only the fields relevant to this guide — omit fields that don't apply.
 
```
> **Version:** vX.X.X
>
> **Last Updated:** [Month Year]
>
> **[Primary Software/Tool] Version:** [version]
>
> **[OS / Platform / Runtime]:** [name and version]
>
> **[Relevant Hardware or Environment]:** [single line — spec, model, or context]
```
 
**2. Overview**
 
- Plain-language explanation of what the reader is setting up and why it works the way it does — no jargon left unexplained on first use
- "What you will need" list: access prerequisites, accounts, tools, estimated time, and anything they should have ready before starting
**3. Numbered Sections**
 
- `## Section N — [Verb-led title]` (e.g. "Section 1 — Install the CLI")
- Each section broken into `### Step N.N — [Title]` sub-steps where there is more than one discrete action
- Sections proceed in the literal order the reader should execute them
- If both a graphical/UI method and a command-line method exist for a step, present both as labeled sub-methods (Method A / Method B), GUI first if it is more beginner-friendly
**4. Troubleshooting**
 
- Organized by **symptom**, not by cause — readers arrive here because something went wrong, not because they already know why
- Each entry: symptom (what the reader is seeing), then numbered diagnostic/fix steps
- All commands in Troubleshooting follow the same formatting rules as the main walkthrough — no exemptions for being "quick" or in a list
### Include only when relevant
 
**Architecture diagram** — include when there is a data flow, traffic path, component relationship, or system topology worth visualizing. Use a fenced code block containing a simple text-and-arrow diagram. Skip for guides where there is no meaningful flow to show (e.g. a pure configuration checklist or single-tool setup).
 
**Glossary** — include when the guide introduces 4 or more true acronyms (terms that get expanded on first use, e.g. "Command Line Interface (CLI)") a future reader might not know. Do not count common tool, language, or command names toward this threshold even if they're technically initialisms or jargon (e.g. `pip`, `venv`, `git`, `npm`) — a reader of a guide that uses these tools is assumed to already recognize them. When in doubt about whether a term counts, ask: would spelling this out on first use actually help the reader, or is it already conventional vocabulary in this domain? Alphabetized. Format: **TERM (Full Expansion)** — one-sentence definition. Skip for short or simple guides where first-use expansion is sufficient. Glossary is always the final section of the document, after Troubleshooting — never positioned earlier, even though it's described here alongside Architecture diagram.
 
---
 
## Formatting rules
 
### Commands
 
Commands appear in fenced code blocks **everywhere they appear in the document** — main walkthrough steps, Verify lines, and Troubleshooting entries all follow the same rule. A command is never exempt because it is short, appears inline, or is inside a list.
 
Immediately below each command or command block, write up to two separate blockquotes:
 
1. **Purpose blockquote (always present):** under 100 words, plain language, minimal jargon. Explains what the command does and why — not how each flag works.
2. **Flags blockquote (only if flags are present):** one flag per line, each under 20 words. Use a blank `>` line between flags so they render on separate lines. List **every** flag in the command — do not skip any, even ones that seem obvious. Omit this blockquote entirely if the command has no flags.
Never explain flags inline in the command itself, or in prose above the command. Always use the blockquote-below pattern.
 
**Example — command with flags:**
 
```bash
curl -fsSL https://example.com/install.sh | bash
```
 
> Downloads and runs the official install script directly from the source.
 
> `-f` silently fails on server errors rather than printing the error response.
>
> `-s` suppresses the progress meter.
>
> `-S` re-enables error messages even when `-s` is used.
>
> `-L` follows HTTP redirects if the URL returns one.
 
**Example — command with no flags:**
 
```bash
node --version
```
 
> Prints the currently active Node.js version. Confirms the installation succeeded.
 
### Verification steps
 
Add an explicit verification step — a command to run, an expected output to check, or a UI element to confirm — whenever a command's own output does not make success unambiguous. Concretely: if a command can fail silently, fail with output that looks identical to success, or take an action whose effect isn't visible in the terminal (file writes, background processes, state changes, installs), it needs a verify step. Commands whose own output already confirms success (e.g. `mkdir` printing nothing but also erroring loudly if it fails, or a command that echoes back exactly what it did) don't need a separate one. Do not leave the reader to assume success silently.
 
### Repeated commands
 
If a command appears again later in the document — in a different section, a Verify line, or Troubleshooting — write the full purpose blockquote and flags blockquote again in full every time. Never write "see flag breakdown above" or "as explained in Section X" instead of writing the explanation out. A reader jumping straight to Troubleshooting will not have the earlier explanation in view.
 
### Arbitrary names
 
When a step requires the reader to choose a name with no functional consequence — a folder, branch, variable, container name, environment name — default to the most common real-world convention for that ecosystem rather than inventing one. If verification turns up more than one common convention, pick the most current/most prevalent one and use it consistently for the rest of the document; do not switch names partway through a guide. Examples: Python virtual environments conventionally use `.venv`; example AWS S3 buckets conventionally use `my-bucket-name`. If no real convention exists, choose something descriptive and obviously a placeholder (e.g. `your-project-name`), and say so explicitly in a Note.
 
### Gotchas
 
Gotchas get their own separate blockquote, not combined with the purpose or flags blockquotes for a command. Bold label at the start of the line:
 
```
> **Gotcha:** [what goes wrong and how to avoid or fix it]
```
 
Place the gotcha at the point in the sequence where the reader would actually encounter it — not bundled into a separate warnings section at the top.
 
If the same issue is significant enough to also warrant a full Troubleshooting entry (see below), do not write out the complete explanation in both places — full explanations that drift apart between two locations are worse than one. Write the full explanation in whichever location the reader is more likely to need it in the moment (usually Troubleshooting, since that's where the error message sends them), and in the other location write a one-line pointer instead:
 
```
> **Gotcha:** This can fail with [specific error]. See Troubleshooting below.
```
 
This is different from the Repeated commands rule above: that rule covers the same command block appearing again, where each occurrence must stand alone. This rule covers one issue getting two separate write-ups (an inline Gotcha and a Troubleshooting entry) — only the narrative explanation should be deduplicated, not commands or flags.
 
### Notes and callouts
 
Notes and important callouts also get their own separate blockquote, distinct from gotchas and from command blockquotes:
 
```
> **Note:** [supplementary context the reader should know]
> **Important:** [something that must not be skipped or overlooked]
```
 
### Acronyms
 
Spell out every acronym in full on first use — "Command Line Interface (CLI)" not "CLI". After first use, the abbreviation alone is fine.
 
### Tense
 
Imperative throughout — "Run the following command", "Click Save", "Open a terminal". Never past tense ("I ran", "Then we clicked"). This is a guide for someone else to follow, not a record of what happened.
 
### Tone
 
Direct and procedural. Skip preamble like "Now we are going to..." — state the action. Skip filler like "Great!" or "You have successfully..." after steps.
 
### Versions and URLs
 
If a version number, install script URL, package name, or command syntax is not certain to be current, verify it before writing it into the guide. Stale specifics in a "tested and reusable" guide actively mislead the reader.
 
---
 
## Workflow
 
1. **Determine scope: new guide or update to an existing one?** This changes everything downstream — see below before drafting anything.
2. **Gather the real steps.** If documenting something just completed in conversation, extract the actual commands, gotchas, and corrections from that session — do not invent generic steps. If gaps exist (a step was skimmed over, a version was not confirmed), ask rather than guessing.
3. **Verify current versions and URLs** before writing. Do not rely on training data for software versions, install script URLs, or package names — these change.
4. **Draft following the structure above.** Core sections always; Architecture and Glossary only when the relevant criteria are met.
5. **Flag uncertain version banner fields explicitly** (e.g. "confirm Node.js version before publishing") rather than guessing.
6. **After producing the guide, prompt the user to save and sync it** to wherever their documentation lives (local file, wiki, Notion, Confluence, etc). Do not perform the sync automatically unless asked — just flag it as the next action.
### New guide vs. update to an existing guide
 
**New guide:** follow the full structure above.
 
**Updating an existing guide:** scope the change to what actually changed. Do not rewrite untouched sections just because one part changed — output only the parts that need to change, and state explicitly what was left untouched and why. If the update is large enough to touch most of the guide, confirm with the user before doing a full rewrite. Bump the version number appropriately: patch for a small correction, minor for new content, major for a structural rewrite. Update "Last Updated."
 
---
 
## What this skill does NOT cover
 
- Narrative project briefs or status updates — those are a different document shape
- High-level architecture or design documents — this skill is for procedural how-to content, not conceptual overviews
- Conversational live troubleshooting — this skill produces a reusable document; a resolved troubleshooting session is good source material for a Troubleshooting section, but the live debugging itself is out of scope
- Marketing copy, release notes, or changelog entries — different genres with different conventions