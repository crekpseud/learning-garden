# NotebookLM Copy-Text Example

This synthetic example shows the three-text setup for asking NotebookLM to produce a packet export.

Use this as tutorial material only. In a private working garden, prepare topic-specific copies for each notebook.

## Text 1: Learning Packet Export Contract

Copy the reusable contract source from [[schema/prompts/notebooklm-contract-source]] into NotebookLM as copied text.

## Text 2: Vault Context Slice

Copy [[learning/examples/notebooklm-copy-text/vault-context-slice]] into NotebookLM as copied text.

## Text 3: Run Prompt

Paste [[learning/examples/notebooklm-copy-text/run-prompt]] into the NotebookLM chat after the sources are loaded.

The run prompt refers to the copied text by `GARDEN_META_SOURCE_ID` markers rather than NotebookLM-generated filenames.
