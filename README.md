# Learning Garden Seed

A Markdown-first starter garden for turning AI-mediated learning into trusted, human-touched knowledge.

This repository is a public seed, not a lived private garden. It contains the protocol, schemas, agent instructions, prompt templates, starter concepts, and synthetic examples needed to start your own garden.

## Core Idea

```text
curiosity
-> sources
-> AI-mediated learning
-> human-contact artifact
-> promotion review
-> trusted Markdown wiki
-> better future context
```

The garden can use tools such as Obsidian, NotebookLM, Codex, GitHub Copilot, or another LLM, but none of those tools owns the protocol. The durable system of record is Markdown.

## Start Here

1. Open this folder as an Obsidian vault or plain Markdown repository.
2. Read [[AGENTS]], [[index]], [[CONTEXT]], [[schema/README]], and [[docs/adr/README]].
3. Put new external outputs in `learning/inbox/`.
4. Normalize them into learning packets under `learning/packets/`.
5. Do not promote anything into `wiki/` until the human-contact gate and promotion review pass.

## Public And Private Gardens

Use this seed as an upstream starter kit. Do your actual private learning in a separate private repository or folder.

```text
learning-garden-seed/       public starter protocol
private-learning-garden/    your lived learning garden
work-learning-garden/       restricted downstream work garden
```

Do not rely on branches, frontmatter, or `.gitignore` as the privacy boundary. Keep private learning material out of the public seed by default.

## What Is Included

- `schema/` - packet anatomy, operations, prompts, templates, and validation conventions
- `docs/adr/` - architectural decisions behind the protocol
- `AGENTS.md` and `.github/` - portable agent instructions
- `wiki/` - small starter wiki for the garden protocol itself
- `learning/examples/` - synthetic examples showing the packet flow without private material

## What You Should Add Privately

- your packet exports and raw learning sources
- human-contact reflections
- reading ledgers and personal context
- work material or restricted knowledge
- personal logs and unfinished drafts

