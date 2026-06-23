# NotebookLM Run Prompt - Digital Garden Seed Example

Before generating, silently check whether you can access these required garden meta-sources by content marker:

- `GARDEN_META_SOURCE_ID: learning-packet-export-contract`
- `GARDEN_META_SOURCE_ID: vault-context-slice::digital-garden-seed-example`

If either source is missing, reply only:

`MISSING_META_SOURCE: <missing marker>`

If both are present, use the learning packet export contract and the vault context slice to create a strict Markdown packet export for this notebook.

Required topic title:

Digital Garden Seed Example

Rules:

- Output only Markdown.
- Do not wrap the whole answer in a code block.
- Use the exact required headings from the contract.
- Use wikilinks only for trusted notes explicitly listed in the vault context slice.
- Mark new concepts as `NEW CANDIDATE: <title>` instead of inventing wikilinks.
- If no human-contact artifact was supplied, use the exact missing-human-contact marker from the contract.
