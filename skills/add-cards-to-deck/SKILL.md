---
name: add-cards-to-deck
description: Generate Anki cards from a deck context and push them to a deck. Internal worker — takes a resolved deck name, context file, and card input.
disable-model-invocation: false
user-invocable: false
---

Generate Anki cards from a deck context and push them to Anki.

**Usage** `/anki-mcp:add-cards-to-deck <ankiDeckName> <deck context file path> <input>`

All three args are resolved by the caller: `<ankiDeckName>` is the target Anki deck,
`<deck context file path>` is the deck's authoring context, and `<input>` is the card
input. This skill is Anki-domain: it takes fully-resolved arguments and never resolves a
deck or reads project structure itself. Card generation runs in an isolated subprocess
with only the deck context — no CLAUDE.md, no memory, no rules.

## Get Input

`<input>` is everything after the deck context path.
If input is already in the form of generated cards, jump to the Preview step.
If empty, ask: "What would you like to turn into cards?"

## Build Generation Context

Fetch the live model registry from Anki:
1. Call `mcp__anki__model_names` to get all note type names.
2. For each model name, call `mcp__anki__model_field_names` to get its fields.
3. For each model name, call `mcp__anki__model_templates` to get its Front/Back HTML.

From each template, derive a one-line **render gloss** for any field whose role is
not obvious from its name — the generator routes content correctly only if it knows
how a field renders. In particular, a field wrapped in a `<details>` collapsible block
is optional, progressive-disclosure content:
- wrapped on the **Front** → a reveal-on-demand scaffold (a hint), shown before the answer
- wrapped on the **Back** (after `<hr id=answer>`) → post-recall context, read after flipping

Build an **Available Note Types** section. List each model's fields, then any render
glosses indented beneath:

```
## Available Note Types

Use one of these existing models when creating cards. If none fits well, you may propose
a new model — provide a name and field list and the orchestrator will handle creation.

- **Basic**: Front, Back
- **Cloze**: Text, Back Extra
- **<model n>**: Front, Back, Hint, Interesting Facts
    <field 1> → collapsible reveal-on-demand scaffold on the front (shown before the answer)
    <field 2> → collapsible post-recall context on the back (read after flipping)
    <field n> → metadata, not visible
- **<other model>**: <field1>, <field2>, ...
```

The glosses are derived from the live template, not hard-coded — a deck with a
different collapsible-field layout gets glosses describing *its* template.

Read the deck context file at `<deck context file path>`. Invoke the
`anki-mcp:generate-cards` skill with all content inlined as arguments:
- The deck context file content
- Blank line
- The Available Note Types section (markdown, built above)
- Blank line
- The card input

Capture the skill output. If empty or failed: report the error and stop.

## Preview

Display the generated cards to the user using the numbered format the deck context specifies.

## User Confirmation

Ask the user: **"Apply these N change(s)? [yes / no]"**

If the user says no or wants to skip individual cards, respect that.

## Push to Anki

Parse each card block from the generator output. Each block has this format:

```
[model: <ModelName>] card
<FieldName>: <value>
<FieldName>: <value>
Tags: <tag1> <tag2> <tag3>
```

For each unique model name referenced:
- Check whether it exists in the registry fetched in Build Generation Context.
- If it does not exist:
  - Collect the field names declared in the cards using that model.
  - Check whether any field value contains `{{c1::}}` syntax — if so, pass `is_cloze=True`.
  - Show the user: **"New note type needed: '<ModelName>' with fields [<f1>, <f2>, ...]. Create it? [yes / no]"**
  - On yes: call `mcp__anki__create_model` with the model name, fields, and `is_cloze`.
  - On no: skip all cards using that model, report them as skipped.

Call `mcp__anki__add_notes` with the notes list, setting `deckName` on each note to
`<ankiDeckName>`.

## Report

```
Added X card(s) to <ankiDeckName>.
  ✓ [first-field snippet]
  ⚠ [first-field snippet] — skipped (duplicate / user skipped / model creation declined)
```
