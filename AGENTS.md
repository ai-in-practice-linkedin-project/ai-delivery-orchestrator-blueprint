# Working rules for AI assistants

These rules apply to every AI assistant, whatever its model or vendor. An assistant that does not load this
file automatically must read it before doing any work here.

`CLAUDE.md` and `.gemini/settings.json` only point those tools to this file. Keep all rules here, never in them.

This project's product is text: system instructions, multi-agent specifications, manuals, frameworks and prompt
chains.

## Directory rules

| Path | Holds | Rule |
|---|---|---|
| `sources/` | Raw inputs given to the LLM | Never edit; index each one in `SOURCES.md` |
| `drafts/` | Working drafts of the next version | The only place to draft |
| `versions/vX.Y/` | Frozen snapshot plus `VERSION_NOTES.md` | Never edit after creation |
| `deliverables/` | Current approved documents only | Only copies of an approved version |
| `examples/` | Verified outputs | Each names the version that produced it |
| `templates/` | `SPEC_TEMPLATE.md`, `VERSION_NOTES.md` | Copy, then fill in |
| `docs/adr/` | Decision records | One file per decision |

## Versioning protocol

1. Write drafts in `drafts/`.
2. A version is approved when the owner approves it.
3. Numbering starts at v0.1. Each further approved version raises the minor number. The major number rises (v1.0)
   only when the owner declares a release.
4. After approval: copy the drafts to `versions/vX.Y/`, add `VERSION_NOTES.md` there, record the version in
   `CHANGELOG.md`, then place the documents in `deliverables/`.

## Checks

This is the one list of checks. Run them from the project root, in this order, and stop at the first failure:

1. `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/check-structure.ps1`
2. Only when `scripts/test_bootstrap_ci.py` is present: `py -3 scripts/test_bootstrap_ci.py` (needs Python 3.11 or
   newer; writes temporary files only in the system temporary folder).

CI runs the secret scan and then the same checks.

## Local Git procedure settings

Use PowerShell and Git. The generator and the optional bootstrap CI test require Python 3.11 or newer. The required GitHub Actions workflow is `ci.yml`; the PR template is `.github/PULL_REQUEST_TEMPLATE.md`. Read and follow `deliverables/git-github.md` for all Git and GitHub work. All repository text must be in English.

## Agents

- `agents/github-agent.md`: Git and GitHub work under the shared procedure.

## Push guard

`deliverables/git-github.md` requires the owner's push guard before every push. The guard is a separate project:
repository `https://github.com/ai-in-practice-linkedin-project/push-guard`, kept as the sibling folder `push-guard`
beside this project. Whenever this project is cloned or updated (`git clone`, `git pull`), look for that folder.
If it is missing, ask the owner once whether to download it there. If it is present, ask the owner once whether to
update it with `git pull --ff-only`. On no, do not ask again in that session. Never download or update it without
the owner's yes.

## Use orchestrator in every project

When the owner asks for Git or GitHub work in another project, for example "save a copy to GitHub"
("Zapisz kopię na GitHub"), and that project has no `deliverables/git-github.md` of its own, the assistant follows
`deliverables/git-github.md` of this project and acts as `agents/github-agent.md` of this project. Run
`git pull --ff-only` here first so the newest procedure is used. A project with its own pinned copy keeps using it.

At the start of every work session in Claude Code, check whether `~/.claude/CLAUDE.md` contains the line
`For Git or GitHub work, follow the section "Use orchestrator in every project" of <absolute path of this project>\AGENTS.md.`
If it is missing, ask the owner once whether to add it. On yes, append it with the absolute path filled in, so the
orchestrator works in every project. On no, do not ask again in that session.

## Install a delivered project from a ZIP (AI-assisted)

One sentence from the owner is enough, for example "Install the project from this ZIP". It is the authorization
for a local-only installation, including every local operation listed under One authorization in the shared procedure; it never
authorizes publication. Do not ask for anything the archive answers.

When the owner asks to install a project from a ZIP, perform the following steps on the machine that holds the archive. Read this section directly from the ZIP before extracting it, and perform the installation as the agent delivered inside that ZIP: `agents/project-generator-agent.md` when the archive contains it, otherwise `agents/github-agent.md`. Read that definition and the complete `deliverables/git-github.md` from the archive before extraction; never use an agent definition from outside the ZIP. Do not run the project generator to install an already delivered project.

1. Identify the exact source ZIP, project name and release version. The project name is the single enclosing folder in the ZIP, or without one the ZIP file name without its version suffix. The release version is the content of `TEMPLATE_VERSION`, or without that file the version in the ZIP file name. Ask the owner only if these are missing or contradict each other, or if it is unclear which ZIP is meant. Use the project name without the release suffix as the directory name. The destination is a direct sibling of the ZIP, not a subdirectory of another project.
2. Establish the installation authorization described in the shared procedure before extracting or changing the system. Test ZIP integrity and validate all entries before extracting: reject absolute paths, traversal, links, unsafe Windows paths and conflicting names (names that differ only by letter case, or a file and a folder with the same path). Record the original ZIP's SHA-256. Reject an existing destination (even if empty) and a parent that is inside a Git working tree. Never overwrite an installed project. Extract only into the newly created destination; strip a single enclosing project directory if present so that the project files are at the destination root. Verify that the extracted files match the ZIP's file list byte for byte, and read the project's instructions.
3. Execute the mandatory Environment and GitHub preflight in the shared procedure, then run every check listed under Checks, without skipping any. Initialize an independent Git repository on `main` in the project directory and create the initial commit only after the checks pass, with the message `chore: initialize <project name> from delivered ZIP v<version>`. Verify that `/release/` is ignored before staging any files. Use the project's own GitHub repository, never a shared monorepo. If remote publication is in scope, follow every step of Initial publication in the shared procedure; never overwrite a populated remote. Verify the CI run for the exact published commit and workflow before declaring remote success.
4. Only after all checks and operations required for the authorized installation scope have succeeded, create the project's local `release/` directory and move the original ZIP into it, retaining its original filename. Verify that Git ignores the planned archive path before moving the ZIP. Do not replace an existing archive. Verify that the destination ZIP has the recorded SHA-256, that the source ZIP is no longer present, and that Git ignores the archive. Keep the directory out of commits. Report the resulting project path, archive path, checks and remote status. A local-only installation does not imply remote verification.
5. On failure, stop and report the failed step, actual state and next recovery action. Do not archive the ZIP before successful verification; preserve the original archive (or its verified copy if the move has already occurred). Do not delete or overwrite an existing project or archive to recover. If local gates or required remote checks are not verified, do not report the installation as complete.
