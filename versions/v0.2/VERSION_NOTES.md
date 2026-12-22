# Version v0.2

Date: 2026-12-22
Files in this snapshot: git-github.md
Models tested: no model compatibility claim.

## Version delta

Adds the mandatory push guard to the shared Git/GitHub procedure: it runs after the Gitleaks history scan and
before every push, and the procedure names the `push-guard` repository and when to ask the owner to download or
update it.

## Architectural rationale

The guard stays in its own project; the procedure only names the repository, the approved version and the
pre-push command to use, so the guard can change without a new procedure version.

## Resolved issues

The procedure ran only the Gitleaks scan before a push, so no assistant following it ran the push guard.

## Approval
Approved by the owner on 2026-12-22.

## Known limits

On 2026-12-22 the push-guard project holds a draft prototype without an approved version or a pre-push command.
Until it has both, the procedure stops before each push and needs the owner's yes for that one push.
Publication of a protected tag requires effective remote rules.
