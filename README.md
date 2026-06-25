# Learning Garden Seed

A Markdown-first starter garden for turning AI-mediated learning into trusted, human-touched knowledge.

This repository is a public seed, not a lived private garden. It contains the protocol, schemas, agent instructions, prompt templates, starter concepts, and synthetic examples needed to start your own garden.

## Kick Start With Any Agent

1. Clone or fork this repository.
2. Open the folder in your editor, Obsidian, or agent workspace.
3. Start a new chat with the agent of your choice.
4. Paste this prompt:

```text
You are helping me start a Markdown-first Learning Garden from this repository.

First, read these files:

- AGENTS.md
- index.md
- CONTEXT.md
- schema/README.md
- docs/adr/README.md

Treat Markdown files as the durable system of record. Treat wiki/ as trusted reviewed knowledge, learning/ as untrusted learning packet space, raw/ as source/provenance space, schema/ as protocol, and docs/adr/ as decision history.

Help me create my first private learning packet. Ask me for:

1. the topic I want to learn
2. the sources or AI output I already have
3. what human-contact artifact I can provide after I engage with the material

Do not promote anything into wiki/ until the human-contact gate and promotion review pass. If you suggest changes to existing trusted notes, write them as reviewable patches first.
```

For a low-friction first run, ask the agent to walk you through [[learning/examples/digital-garden-seed/packet|Digital Garden Seed Example]] and then help create a real packet in a private copy of the garden.

## Optional Session Capture Skill

The seed includes a reusable agent skill for capturing insights while you work:

- [[skills/learning-garden-capture/SKILL|Learning Garden Capture]]

Use it when an agent notices a reusable pattern, domain lesson, architecture insight, debugging lesson, or protocol improvement during an AI-assisted session. The skill writes an approved packet export to `learning/inbox/agent-captures/` so you can review and normalize it later.

It does not promote anything into `wiki/`; the human-contact gate and promotion review still apply.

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
- `skills/` - optional reusable agent skills
- `wiki/` - small starter wiki for the garden protocol itself
- `learning/examples/` - synthetic examples showing the packet flow without private material

## What You Should Add Privately

- your packet exports and raw learning sources
- human-contact reflections
- reading ledgers and personal context
- work material or restricted knowledge
- personal logs and unfinished drafts
