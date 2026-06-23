# Public Seed Maintenance Plan

This public seed is a clean starter kit. It should remain reusable by people who are beginning their own learning gardens, not a mirror of any one private working garden.

## Purpose

The seed contains:

- protocol files
- schema and prompt templates
- portable agent instructions
- public-safe ADRs
- starter wiki notes
- public source records
- synthetic examples

The seed should not contain:

- real private packet exports
- human-contact reflections from a real learner
- reading ledgers
- personal profiles
- work-specific material
- raw private source dumps
- local machine paths or private repository metadata

## Maintenance Rules

Use allowlists when promoting material from a private garden into this public seed.

Typical public-safe targets are:

- `schema/`
- `docs/adr/`
- `docs/planning/`
- public-safe `CONTEXT.md`
- `AGENTS.md` and portable agent instructions
- reusable prompt templates
- synthetic examples under `learning/examples/`
- starter wiki notes that are broadly useful
- source records for public sources

Do not copy private files and then redact by best effort. Prepare public-safe patches intentionally.

## Seed Promotion Flow

```text
private garden observation
-> public-safe seed proposal
-> human approval
-> patch applied in public seed checkout
-> public seed commit
-> downstream gardens pull or apply the update
```

## Privacy Audit Checklist

Before publishing a seed change, search for:

- personal names, handles, and local machine paths
- private packet exports
- real `learning/packets/**/human-contact.md` content
- real `learning/inbox/**` output
- Goodreads or reading-ledger material
- work references
- hidden personal context

Also run a wikilink audit so the public graph opens cleanly in Obsidian.

## Folder Boundary

Use separate folders and repositories, not branches:

```text
learning-garden-seed/       public starter kit
private-learning-garden/    lived private garden
work-learning-garden/       restricted downstream work garden
```

Branches share history and object storage, so they are not a privacy boundary.
