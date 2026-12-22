# ai-delivery-orchestrator-blueprint

## Project overview

Specification history and working instructions of the AI Delivery Orchestrator blueprint

Specification history of the AI Delivery Orchestrator blueprint, mostly in Polish: repository architecture
specifications v1.6 to v1.8, orchestrator specifications v4 to v6.1 with an audit, start and index notes,
instruction packages as ZIP files, early logic auditor specifications, project instructions, and archived
`ai-project-blueprint` ZIP releases v4 to v4.25 with an audit document. The note that came with the files names two
current instruction tracks: `WYKONAWCZE_INSTRUKCJE_AKTUALNA_v1.0.1.md` (execution) and
`META_INSTRUKCJE_AKTUALNA_v1.0.0.md` (methodology), both in `sources/original/_AKTUALNE_INSTRUKCJE/`.

The 38 original files are in `sources/original/`, unchanged, and indexed in
[SOURCES.md](SOURCES.md). No version of the orchestrator specifications has been approved yet. The approved shared
Git/GitHub procedure is [deliverables/git-github.md](deliverables/git-github.md), currently v0.2; its frozen
snapshots are in `versions/`.

Created from AI Chat Blueprint 0.4.0.

## Target LLM compatibility

This project depends on no particular model or vendor. If your AI assistant does not load
`AGENTS.md` automatically, ask it to read that file first. No model is tested yet: record tested
models in each `VERSION_NOTES.md` and summarize them here.

## Usage guide

1. Add raw inputs to `sources/` and index them in `SOURCES.md`.
2. Draft in `drafts/`, starting from `templates/SPEC_TEMPLATE.md`.
3. After your approval, freeze the version in `versions/`, update `CHANGELOG.md` and copy the
   documents to `deliverables/`.

## Supported assistants

The rules are in `AGENTS.md`. Codex reads it directly; `CLAUDE.md` imports it for Claude Code and
`.gemini/settings.json` points Gemini CLI to it. With any other assistant, ask it to read `AGENTS.md` first.

## Install a delivered ZIP

Ask an AI assistant with local filesystem and terminal access to follow the ZIP installation
section of `AGENTS.md` directly from the archive, before extraction, acting as the agent delivered
inside the ZIP. The project is installed
beside the ZIP; after successful verification the original ZIP is moved to the local `release/`
directory. Each project has its own Git repository. The mandatory Environment and GitHub
preflight in [the approved procedure](deliverables/git-github.md) covers missing tools, authentication and the mandatory
Gitleaks CLI history scan before any push. The scanner requires no license key.

## Push guard

From v0.2 the approved procedure also requires the owner's push guard before every push: a local program that
stops the owner's personal data, other people's data and secrets. It is a separate project,
[push-guard](https://github.com/ai-in-practice-linkedin-project/push-guard), kept as a sibling folder of this
project. When you download or update this project, the AI assistant asks whether to download or update the guard
too. While the guard has no approved version, the assistant stops before each push and asks you whether to push
without it that one time.

## Save a copy to GitHub

Ask the AI assistant to **save a copy to GitHub**. It follows `AGENTS.md` and merges into `main` when
CI is green, unless you ask to review first. The project needs a GitHub remote first.

## Development

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/check-structure.ps1
```

See `AGENTS.md` for the rules AI assistants follow in this repository.

## Directory map

```text
agents/           github-agent
.gemini/          points Gemini CLI to AGENTS.md
.github/          CI (secret scan, checks) and pull request template
docs/adr/         decision records
templates/        SPEC_TEMPLATE.md, VERSION_NOTES.md
sources/          raw inputs, never edited
drafts/           working drafts of the next version
versions/         frozen vX.Y snapshots with notes
deliverables/     current approved documents
examples/         verified outputs
scripts/          check-structure.ps1
AGENTS.md  CLAUDE.md  README.md  CHANGELOG.md  SOURCES.md  LICENSE  TEMPLATE_VERSION
```
