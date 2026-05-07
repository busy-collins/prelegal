# Legal document templates

This directory holds the seed dataset of legal document templates that the
prelegal system will read, fill in, and modify on behalf of users.

## Structure

Each template lives in its own directory:

```
templates/
  <template-id>/
    template.md     # the document body, with {{placeholders}}
    meta.json       # title, category, jurisdiction, variables schema, tags
  index.json        # machine-readable list of all templates
```

`index.json` is a flat list of every template in this directory and is the
recommended entry point for programmatic consumers. Each entry mirrors the
top-level fields of `meta.json` plus the relative paths to the body and
metadata files.

## Placeholder convention

Variables in `template.md` use double curly braces:

```
This Agreement is entered into on {{effective_date}} by and between
{{disclosing_party}} ("Disclosing Party") and {{receiving_party}}
("Receiving Party").
```

Every placeholder that appears in `template.md` must be declared in the
`variables` array of the corresponding `meta.json`. Each variable entry has:

| field         | type     | notes                                                       |
| ------------- | -------- | ----------------------------------------------------------- |
| `name`        | string   | The placeholder key. Matches `{{name}}` in `template.md`.   |
| `label`       | string   | Human-readable label.                                       |
| `type`        | string   | `string`, `date`, `number`, `currency`, `enum`, `multiline` |
| `required`    | boolean  | Whether the document is invalid without it.                 |
| `description` | string   | Short note on what to put here.                             |
| `enum`        | string[] | Only present when `type` is `enum`.                         |

Optional blocks of body text use a fenced syntax so the system can include or
omit a whole paragraph based on user choice:

```
{{#if has_arbitration_clause}}
Any dispute arising under this Agreement shall be resolved by binding
arbitration in {{arbitration_venue}}.
{{/if}}
```

`{{#if <flag>}}...{{/if}}` blocks reference a boolean variable declared in
`meta.json` exactly the same way as a regular variable (with `type: "boolean"`).

## Adding a new template

1. Pick a kebab-case `<template-id>` (e.g. `consulting-agreement`).
2. Create `templates/<template-id>/template.md` and `meta.json`.
3. Make sure every `{{placeholder}}` in the body is declared in
   `meta.json -> variables`.
4. Add an entry to `templates/index.json`.

## Disclaimer

These templates are provided as **starting points only**. They are not legal
advice, are not jurisdiction-specific guarantees, and do not create an
attorney-client relationship. Anyone using a generated document for a real
matter should have it reviewed by a licensed attorney in the relevant
jurisdiction.
