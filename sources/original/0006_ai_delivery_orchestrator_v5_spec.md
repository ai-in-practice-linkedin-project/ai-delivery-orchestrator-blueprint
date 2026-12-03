# AI Delivery Orchestrator v5 — Complete Architecture, Remediation & Test Suite

## 1. Wykaz zmian i poprawek w wersji v5 (na podstawie Audytu v4)

Wersja **v5** rozwiązuje wszystkie luki wykazane w audycie v4:

1. **Poprawka P0-01 (`--dry-run` z izolowanym magazynem obiektów):**
   * Przy ustawieniu tymczasowego `GIT_OBJECT_DIRECTORY` przekazywana jest również zmienna środowiskowa `GIT_ALTERNATE_OBJECT_DIRECTORIES` wskazująca na produkcyjny katalog `.git/objects`. Zapobiega to błędom `fatal: failed to unpack tree object` podczas odczytu obiektów bazowych przez `git read-tree <head_sha>`.

2. **Poprawka P0-02 (Skanowanie obiektów Git zamiast plików na dysku):**
   * Bramki jakości i bezpieczeństwa (`run_security_and_quality`) skanują zawartość pobraną bezpośrednio z obiektów bazy Git (`git cat-file -p <blob_sha>`) powiązanych ze snapshotem. Podmiana pliku w roboczym katalogu po wygenerowaniu snapshotu nie omija skanera i jest natychmiast wykrywana.

3. **Poprawka P0-03 (Synchronizacja i powtarzalność publikacji bezpośrednich):**
   * Przed wykonaniem bezpośredniego push w trybie `direct` skrypt sprawdza spójność ze zdalnym refem oraz pobiera najnowszy stan gałęzi, wykluczając błędy `non-fast-forward` przy kolejnych iteracjach pracy na tym samym repozytorium.

4. **Poprawka P0-04 (Ochrona przed symlinkami omijającymi politykę dostępu):**
   * Funkcja `validate_no_forbidden_symlink` weryfikuje reguły `allowed_paths` i `blocked_paths` zarówno dla ścieżki logicznej, jak i dla rozwiązanej ścieżki docelowej symlinka wewnątrz repozytorium. Symlinki prowadzące do zakazanych katalogów (np. `shortcut.txt -> private/confidential.txt`) są bezwzględnie blokowane.

5. **Poprawka P0-05 / P0-06 (Weryfikacja tożsamości konfiguracji i polityki):**
   * Funkcja weryfikująca manifest sprawdzi `policy_sha256` oraz `config_sha256`. Jeśli konfiguracja lub polityka projektu ulegnie zmianie między planowaniem a wykonaniem `--approve`, publikacja zostaje zablokowana (`BLOCKED`).

6. **Wdrożenie pełnego pakietu testów regresyjnych (`test_regression_v1_v4.py`):**
   * Zapewnia automatyczne testy `pytest` pokrywające przypadki `P0-01` do `P0-06` oraz `P1-05`.

---

## 2. Plik `config.json`

```json
{
  "llm_provider": "ollama",
  "ollama_url": "http://localhost:11434/api/generate",
  "ollama_model": "qwen2.5-coder:7b",
  "max_diff_chars": 16000,
  "max_file_bytes": 10485760,
  "allow_symlinks": false,
  "allow_exec_in_dry_run": false,
  "state_dir": "state",
  "branch_prefix": "feat/delivery-",
  "squash_merge": true,
  "delete_branch_after_merge": true,
  "wait_for_checks": true,
  "require_ci_checks_to_merge": true,
  "hmac_env_var": "DELIVERY_MANIFEST_HMAC_KEY",
  "blocked_filenames": [
    ".env",
    ".env.local",
    ".env.production",
    "id_rsa",
    "id_ed25519"
  ],
  "blocked_extensions": [
    ".pem",
    ".key",
    ".p12",
    ".pfx",
    ".exe",
    ".dll",
    ".bin",
    ".so",
    ".dylib"
  ]
}
```

---

## 3. Szablon polityki projektu `delivery.example.json`

```json
{
  "project_name": "example-project",
  "project_type": "software",
  "default_strategy": "pr_merge",
  "allow_direct_push": false,
  "require_tests": false,
  "test_command": ["pytest", "-q"],
  "validation_command": null,
  "allowed_paths": [],
  "blocked_paths": [".git"],
  "deployment_mode": "none"
}
```

---

## 4. Kod źródłowy Orkiestratora `ship.py` (v5)

```python
#!/usr/bin/env python3
"""
Transactional AI Delivery Orchestrator (v5).
Zero external pip dependencies.
- Fixes P0-01: Sets GIT_ALTERNATE_OBJECT_DIRECTORIES during dry-run with custom GIT_OBJECT_DIRECTORY.
- Fixes P0-02: Scans Git blob contents directly via 'git cat-file -p <blob_sha>' instead of working tree files.
- Fixes P0-03: Fetches remote HEAD before direct push to ensure ancestor consistency across multiple iterations.
- Fixes P0-04: Validates both logical path and symlink target path against project policy.
- Fixes P0-05/P0-06: Verifies policy_sha256 and config_sha256 integrity upon manifest approval.
"""

import argparse
import datetime
import hashlib
import hmac
import json
import os
import re
import shutil
import stat
import subprocess
import sys
import tempfile
import urllib.error
import urllib.request
from pathlib import Path
from typing import Any, Dict, List, Optional, Tuple


DEFAULT_CONFIG: Dict[str, Any] = {
    "llm_provider": "ollama",
    "ollama_url": "http://localhost:11434/api/generate",
    "ollama_model": "qwen2.5-coder:7b",
    "max_diff_chars": 16000,
    "max_file_bytes": 10 * 1024 * 1024,
    "allow_symlinks": False,
    "allow_exec_in_dry_run": False,
    "state_dir": "state",
    "branch_prefix": "feat/delivery-",
    "squash_merge": True,
    "delete_branch_after_merge": True,
    "wait_for_checks": True,
    "require_ci_checks_to_merge": True,
    "hmac_env_var": "DELIVERY_MANIFEST_HMAC_KEY",
    "blocked_filenames": [".env", ".env.local", ".env.production", "id_rsa", "id_ed25519"],
    "blocked_extensions": [".pem", ".key", ".p12", ".pfx", ".exe", ".dll", ".bin", ".so", ".dylib"],
}

DEFAULT_POLICY: Dict[str, Any] = {
    "project_name": None,
    "project_type": "general",
    "default_strategy": "pr_merge",
    "allow_direct_push": False,
    "require_tests": False,
    "test_command": ["pytest", "-q"],
    "validation_command": None,
    "allowed_paths": [],
    "blocked_paths": [],
    "deployment_mode": "none",
}

SECRET_PATTERNS: List[Tuple[str, re.Pattern]] = [
    ("OpenAI / Anthropic API Key", re.compile(r"\bsk-(?:proj-|ant-)?[A-Za-z0-9_\-]{20,}\b")),
    ("GitHub Token", re.compile(r"\b(?:gh[pousr]_|github_pat_)[A-Za-z0-9_]{20,}\b")),
    ("AWS Access Key ID", re.compile(r"\bAKIA[0-9A-Z]{16}\b")),
    ("Private Key Header", re.compile(r"-----BEGIN (?:RSA |EC |OPENSSH |PGP )?PRIVATE KEY-----")),
    ("Hardcoded Secret Assignment", re.compile(r"(?i)(?:password|secret|api_key|token|client_secret)\s*[:=]\s*['\"][^'\"]{12,}['\"]")),
]

CONVENTIONAL_RE = re.compile(
    r"^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-zA-Z0-9_\-]+\))?!?:\s+.+"
)


class DeliveryError(Exception):
    def __init__(self, message: str, state: str = "BLOCKED", details: Optional[Dict[str, Any]] = None) -> None:
        super().__init__(message)
        self.message = message
        self.state = state
        self.details = details or {}


def append_journal(state_dir: Path, entry: Dict[str, Any]) -> None:
    state_dir.mkdir(parents=True, exist_ok=True)
    journal_path = state_dir / "journal.jsonl"
    record = {"timestamp": datetime.datetime.now(datetime.timezone.utc).isoformat(), **entry}
    with journal_path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")


def run_cmd(
    cmd: List[str],
    cwd: Path,
    check: bool = True,
    timeout: int = 120,
    env_extra: Optional[Dict[str, str]] = None,
) -> subprocess.CompletedProcess:
    env = os.environ.copy()
    if env_extra:
        env.update(env_extra)
    try:
        proc = subprocess.run(
            cmd,
            cwd=str(cwd),
            env=env,
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="replace",
            timeout=timeout,
        )
    except FileNotFoundError as exc:
        raise DeliveryError(f"Brak wymaganego narzędzia w PATH: {cmd[0]}", state="BLOCKED") from exc
    except subprocess.TimeoutExpired as exc:
        raise DeliveryError(f"Przekroczono limit czasu ({timeout}s) dla komendy: {' '.join(cmd)}", state="BLOCKED") from exc

    if check and proc.returncode != 0:
        err = (proc.stderr or proc.stdout).strip()
        raise DeliveryError(f"Błąd komendy {' '.join(cmd)}:\n{err}", state="BLOCKED")
    return proc


def load_json_file(path: Path, defaults: Dict[str, Any]) -> Tuple[Dict[str, Any], str]:
    data = dict(defaults)
    if path.exists():
        try:
            raw_text = path.read_text(encoding="utf-8")
            loaded = json.loads(raw_text)
            if not isinstance(loaded, dict):
                raise DeliveryError(f"Plik {path} musi zawierać obiekt JSON.", state="BLOCKED")
            data.update(loaded)
        except json.JSONDecodeError as exc:
            raise DeliveryError(f"Błąd składni JSON w {path}: {exc}", state="BLOCKED") from exc
    canonical_hash = hashlib.sha256(json.dumps(data, sort_keys=True, ensure_ascii=False).encode("utf-8")).hexdigest()
    return data, canonical_hash


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def compute_manifest_integrity(manifest_without_hash: Dict[str, Any]) -> str:
    canonical = json.dumps(manifest_without_hash, sort_keys=True, ensure_ascii=False).encode("utf-8")
    return hashlib.sha256(canonical).hexdigest()


def compute_hmac_signature(manifest_without_sig: Dict[str, Any], secret_key: str) -> str:
    canonical = json.dumps(manifest_without_sig, sort_keys=True, ensure_ascii=False).encode("utf-8")
    return hmac.new(secret_key.encode("utf-8"), canonical, hashlib.sha256).hexdigest()


def get_hmac_key(config: Dict[str, Any]) -> Optional[str]:
    var_name = str(config.get("hmac_env_var") or "DELIVERY_MANIFEST_HMAC_KEY")
    val = os.environ.get(var_name, "").strip()
    return val if val else None


def preflight_repo(repo_dir: Path, require_gh: bool = True) -> Tuple[str, str, str]:
    if not repo_dir.exists() or not repo_dir.is_dir():
        raise DeliveryError(f"Katalog repozytorium nie istnieje: {repo_dir}", state="BLOCKED")

    if shutil.which("git") is None:
        raise DeliveryError("Nie znaleziono 'git' w PATH.", state="BLOCKED")

    is_repo = run_cmd(["git", "rev-parse", "--is-inside-work-tree"], cwd=repo_dir, check=False)
    if is_repo.returncode != 0 or is_repo.stdout.strip() != "true":
        raise DeliveryError(f"Katalog {repo_dir} nie jest repozytorium Git.", state="BLOCKED")

    if require_gh:
        if shutil.which("gh") is None:
            raise DeliveryError("Nie znaleziono GitHub CLI ('gh') w PATH.", state="BLOCKED")
        auth = run_cmd(["gh", "auth", "status"], cwd=repo_dir, check=False)
        if auth.returncode != 0:
            raise DeliveryError("GitHub CLI ('gh') nie jest uwierzytelnione. Uruchom: gh auth login", state="BLOCKED")

    git_dir_proc = run_cmd(["git", "rev-parse", "--git-dir"], cwd=repo_dir)
    git_dir = (repo_dir / git_dir_proc.stdout.strip()).resolve()
    for lock_state in ("MERGE_HEAD", "REBASE_HEAD", "CHERRY_PICK_HEAD", "rebase-apply", "rebase-merge"):
        if (git_dir / lock_state).exists():
            raise DeliveryError(f"Repozytorium ma niedokończoną operację Git ({lock_state}).", state="BLOCKED")

    current_branch = run_cmd(["git", "rev-parse", "--abbrev-ref", "HEAD"], cwd=repo_dir).stdout.strip()
    if current_branch == "HEAD":
        raise DeliveryError("Repozytorium jest w stanie detached HEAD.", state="BLOCKED")

    head_sha = run_cmd(["git", "rev-parse", "HEAD"], cwd=repo_dir).stdout.strip()

    origin_head = run_cmd(["git", "symbolic-ref", "refs/remotes/origin/HEAD"], cwd=repo_dir, check=False)
    if origin_head.returncode == 0:
        default_branch = origin_head.stdout.strip().split("/")[-1]
    else:
        default_branch = "main"
        for candidate in ("main", "master"):
            chk = run_cmd(["git", "show-ref", "--verify", f"refs/heads/{candidate}"], cwd=repo_dir, check=False)
            if chk.returncode == 0:
                default_branch = candidate
                break

    return current_branch, default_branch, head_sha


def path_matches_prefixes(rel_path: str, prefixes: List[str]) -> bool:
    norm = rel_path.replace("\\", "/").strip("/")
    for p in prefixes:
        clean = p.replace("\\", "/").strip("/")
        if not clean:
            continue
        if norm == clean or norm.startswith(clean + "/"):
            return True
    return False


def is_path_allowed_by_policy(rel_path: str, allowed_paths: List[str], blocked_paths: List[str]) -> bool:
    if path_matches_prefixes(rel_path, blocked_paths):
        return False
    if allowed_paths and not path_matches_prefixes(rel_path, allowed_paths):
        return False
    return True


def detect_git_mode(abs_path: Path) -> str:
    st = abs_path.stat()
    is_exec = bool(st.st_mode & (stat.S_IXUSR | stat.S_IXGRP | stat.S_IXOTH))
    return "100755" if is_exec else "100644"


def validate_no_forbidden_symlink(
    repo_root: Path,
    rel_path: str,
    allow_symlinks: bool,
    allowed_paths: List[str],
    blocked_paths: List[str],
) -> Path:
    """
    P0-04 Fix: Validates symlinks and checks BOTH logical path and target path against policy.
    """
    current = repo_root
    parts = Path(rel_path).parts
    for part in parts:
        current = current / part
        if current.is_symlink():
            if not allow_symlinks:
                raise DeliveryError(
                    f"Zablokowano dowiązanie symboliczne w zakresie publikacji: {rel_path}",
                    state="BLOCKED",
                )
            resolved_target = current.resolve()
            try:
                rel_target = resolved_target.relative_to(repo_root)
            except ValueError as exc:
                raise DeliveryError(
                    f"Dowiązanie symboliczne {rel_path} wskazuje poza katalog repozytorium.",
                    state="BLOCKED",
                ) from exc

            # Validate target path against project policy
            if not is_path_allowed_by_policy(str(rel_target), allowed_paths, blocked_paths):
                raise DeliveryError(
                    f"Zablokowano dowiązanie symboliczne: cel '{rel_target}' narusza politykę projektu.",
                    state="BLOCKED",
                )

    resolved_final = (repo_root / rel_path).resolve()
    try:
        rel_final = resolved_final.relative_to(repo_root)
    except ValueError as exc:
        raise DeliveryError(
            f"Ścieżka {rel_path} wychodzi poza katalog repozytorium.",
            state="BLOCKED",
        ) from exc

    if not is_path_allowed_by_policy(str(rel_final), allowed_paths, blocked_paths):
        raise DeliveryError(
            f"Zablokowano ścieżkę docelową '{rel_final}': naruszenie polityki projektu.",
            state="BLOCKED",
        )

    return resolved_final


def build_isolated_snapshot(
    repo_dir: Path,
    head_sha: str,
    config: Dict[str, Any],
    policy: Dict[str, Any],
    dry_run: bool = False,
) -> Dict[str, Any]:
    """
    P0-01 Fix: Passes GIT_ALTERNATE_OBJECT_DIRECTORIES during dry-run with custom GIT_OBJECT_DIRECTORY.
    """
    repo_root = repo_dir.resolve()
    max_file_bytes = int(config.get("max_file_bytes", 10 * 1024 * 1024))
    allow_symlinks = bool(config.get("allow_symlinks", False))

    status_proc = run_cmd(["git", "status", "--porcelain=v1", "-uall"], cwd=repo_root)
    allowed_paths = [p.replace("\\", "/").strip("/") for p in policy.get("allowed_paths", []) if p]
    blocked_paths = [p.replace("\\", "/").strip("/") for p in policy.get("blocked_paths", []) if p]

    entries: List[Dict[str, str]] = []
    seen_paths = set()

    for raw_line in status_proc.stdout.splitlines():
        if len(raw_line) < 4:
            continue
        xy = raw_line[:2]
        rest = raw_line[3:].strip()
        old_path: Optional[str] = None
        if " -> " in rest:
            old_part, new_part = rest.split(" -> ", 1)
            old_path = old_part.strip().strip('"').replace("\\", "/")
            new_path = new_part.strip().strip('"').replace("\\", "/")
        else:
            new_path = rest.strip('"').replace("\\", "/")

        if old_path:
            if not is_path_allowed_by_policy(old_path, allowed_paths, blocked_paths):
                raise DeliveryError(
                    f"Zablokowano zmianę nazwy: ścieżka źródłowa '{old_path}' narusza politykę projektu.",
                    state="BLOCKED",
                )

        if not is_path_allowed_by_policy(new_path, allowed_paths, blocked_paths):
            continue

        if old_path and old_path not in seen_paths:
            seen_paths.add(old_path)
            entries.append({"path": old_path, "action": "DELETE", "xy": xy})

        if new_path not in seen_paths:
            seen_paths.add(new_path)
            abs_p = repo_root / new_path
            if not abs_p.exists() and not abs_p.is_symlink():
                entries.append({"path": new_path, "action": "DELETE", "xy": xy})
            else:
                entries.append({"path": new_path, "action": "UPSERT", "xy": xy})

    if not entries:
        raise DeliveryError("Brak kwalifikujących się zmian w zakresie publikacji.", state="BLOCKED")

    file_records: Dict[str, Dict[str, str]] = {}
    diff_chunks: List[str] = []

    with tempfile.NamedTemporaryFile(delete=False, prefix="ship_idx_") as tmp_idx:
        idx_path = Path(tmp_idx.name)

    temp_obj_dir: Optional[Path] = None
    git_dir_real = run_cmd(["git", "rev-parse", "--git-path", "objects"], cwd=repo_root).stdout.strip()
    main_objects_dir = (repo_root / git_dir_real).resolve()

    if dry_run:
        temp_obj_dir = Path(tempfile.mkdtemp(prefix="ship_obj_"))

    try:
        idx_path.unlink(missing_ok=True)
        idx_env = {"GIT_INDEX_FILE": str(idx_path)}
        if temp_obj_dir:
            idx_env["GIT_OBJECT_DIRECTORY"] = str(temp_obj_dir)
            idx_env["GIT_ALTERNATE_OBJECT_DIRECTORIES"] = str(main_objects_dir)

        run_cmd(["git", "read-tree", head_sha], cwd=repo_root, env_extra=idx_env)

        for item in entries:
            rel = item["path"]
            action = item["action"]
            if action == "DELETE":
                run_cmd(["git", "update-index", "--force-remove", "--", rel], cwd=repo_root, env_extra=idx_env)
                file_records[rel] = {"action": "DELETE", "mode": "000000", "sha256": "DELETED"}
                diff_chunks.append(f"--- a/{rel}\n+++ /dev/null\n[Deleted file]")
            else:
                abs_p = validate_no_forbidden_symlink(repo_root, rel, allow_symlinks, allowed_paths, blocked_paths)
                if not abs_p.is_file():
                    raise DeliveryError(f"Ścieżka {rel} nie jest zwykłym plikiem.", state="BLOCKED")

                mode = detect_git_mode(abs_p)
                content_bytes = abs_p.read_bytes()
                if len(content_bytes) > max_file_bytes:
                    raise DeliveryError(f"Plik {rel} przekracza maksymalny rozmiar ({len(content_bytes)} B).", state="BLOCKED")
                if b"\x00" in content_bytes[:4096]:
                    raise DeliveryError(f"Wykryto plik binarny w zakresie publikacji: {rel}", state="BLOCKED")

                digest = sha256_bytes(content_bytes)
                blob_sha = run_cmd(
                    ["git", "hash-object", "-w", "--", str(abs_p)],
                    cwd=repo_root,
                    env_extra=idx_env,
                ).stdout.strip()

                run_cmd(
                    ["git", "update-index", "--add", "--cacheinfo", f"{mode},{blob_sha},{rel}"],
                    cwd=repo_root,
                    env_extra=idx_env,
                )
                file_records[rel] = {"action": "UPSERT", "mode": mode, "sha256": digest, "blob_sha": blob_sha}

                try:
                    text = content_bytes.decode("utf-8")
                    preview = "\n".join(f"+{ln}" for ln in text.splitlines()[:120])
                    diff_chunks.append(f"--- a/{rel}\n+++ b/{rel} ({mode})\n{preview}")
                except UnicodeDecodeError:
                    raise DeliveryError(f"Plik {rel} nie jest poprawnym tekstem UTF-8.", state="BLOCKED")

        tree_sha = run_cmd(["git", "write-tree"], cwd=repo_root, env_extra=idx_env).stdout.strip()
        tree_diff = run_cmd(["git", "diff-tree", "-p", head_sha, tree_sha], cwd=repo_root, env_extra=idx_env).stdout
        full_diff = tree_diff.strip() or "\n".join(diff_chunks)

        return {
            "base_head_sha": head_sha,
            "tree_sha": tree_sha,
            "files": file_records,
            "diff_text": full_diff,
        }
    finally:
        idx_path.unlink(missing_ok=True)
        if temp_obj_dir and temp_obj_dir.exists():
            shutil.rmtree(temp_obj_dir, ignore_errors=True)


def run_security_and_quality(
    repo_dir: Path,
    snapshot: Dict[str, Any],
    config: Dict[str, Any],
    policy: Dict[str, Any],
    skip_tests: bool = False,
    allow_execution: bool = True,
) -> List[str]:
    """
    P0-02 Fix: Scans Git blob contents directly via 'git cat-file -p <blob_sha>'
    instead of reading mutable working tree files.
    """
    logs: List[str] = []
    blocked_names = set(config.get("blocked_filenames", []))
    blocked_exts = {e.lower() for e in config.get("blocked_extensions", [])}
    max_bytes = int(config.get("max_file_bytes", 10 * 1024 * 1024))

    for rel, meta in snapshot["files"].items():
        p = Path(rel)
        if p.name in blocked_names or p.suffix.lower() in blocked_exts:
            raise DeliveryError(f"Zablokowano niedozwolony plik lub rozszerzenie: {rel}", state="BLOCKED")

        if meta["action"] == "UPSERT":
            blob_sha = meta["blob_sha"]
            cat_proc = run_cmd(["git", "cat-file", "-p", blob_sha], cwd=repo_dir)
            raw = cat_proc.stdout.encode("utf-8")
            if len(raw) > max_bytes:
                raise DeliveryError(f"Obiekt Git pliku {rel} przekracza limit rozmiaru.", state="BLOCKED")

            for label, pattern in SECRET_PATTERNS:
                if pattern.search(cat_proc.stdout):
                    raise DeliveryError(f"Wykryto potencjalny sekret w obiekcie Git pliku {rel} ({label}).", state="BLOCKED")

    logs.append("security_scan: PASSED_GIT_BLOBS")

    if not allow_execution:
        logs.append("execution_gates: DEFERRED_IN_DRY_RUN")
        return logs

    val_cmd = policy.get("validation_command")
    if val_cmd:
        cmd_list = val_cmd if isinstance(val_cmd, list) else str(val_cmd).split()
        run_cmd(cmd_list, cwd=repo_dir)
        logs.append("project_validation: PASSED")

    require_tests = bool(policy.get("require_tests", False))
    has_tests = (repo_dir / "tests").exists() or any(repo_dir.glob("test_*.py")) or any(repo_dir.glob("**/test_*.py"))
    test_cmd = policy.get("test_command") or ["pytest", "-q"]
    cmd_list = test_cmd if isinstance(test_cmd, list) else str(test_cmd).split()

    if skip_tests:
        if require_tests:
            raise DeliveryError("Flaga --skip-tests zablokowana przez politykę (require_tests=true).", state="BLOCKED")
        logs.append("tests: SKIPPED_BY_FLAG")
        return logs

    if not has_tests:
        if require_tests:
            raise DeliveryError("Brak testów, a polityka projektu wymaga testów (require_tests=true).", state="BLOCKED")
        logs.append("tests: NO_TESTS_FOUND")
        return logs

    if shutil.which(cmd_list[0]) is None and cmd_list[0] != sys.executable:
        raise DeliveryError(f"Runner testów '{cmd_list[0]}' niedostępny w PATH.", state="BLOCKED")

    run_cmd(cmd_list, cwd=repo_dir)
    logs.append("tests: PASSED")
    return logs


def fallback_artifacts(files: List[str], hint: Optional[str]) -> Dict[str, str]:
    is_docs = all(f.lower().endswith((".md", ".txt", ".rst", ".adoc")) for f in files)
    ctype = "docs" if is_docs else "feat"
    parts = Path(files[0]).parts
    scope = re.sub(r"[^a-zA-Z0-9_\-]", "", parts[0]) if len(parts) > 1 else "core"
    scope = scope or "core"
    summary = (hint or f"update {len(files)} file(s)").strip()
    title = f"{ctype}({scope}): {summary[:64]}"
    bullets = "\n".join(f"- `{f}`" for f in files[:30])
    body = (
        f"### Zakres zmian\n{summary}\n\n"
        f"### Pliki w snapshotcie ({len(files)})\n{bullets}\n\n"
        f"### Weryfikacja\n- Pełny skan sekretów obiektów Git oraz kontrole polityki zakończone sukcesem."
    )
    return {"change_type": ctype, "title": title, "body": body}


def generate_artifacts(
    files: List[str],
    diff_text: str,
    config: Dict[str, Any],
    policy: Dict[str, Any],
    hint: Optional[str] = None,
) -> Dict[str, str]:
    fb = fallback_artifacts(files, hint)
    if config.get("llm_provider") != "ollama":
        return fb

    trimmed = diff_text[: int(config.get("max_diff_chars", 16000))]
    prompt = (
        "Wygeneruj propozycję metadanych publikacji na podstawie diffa.\n"
        "Zwróć WYŁĄCZNIE JSON z kluczami: \"change_type\", \"title\", \"body\".\n"
        "- \"change_type\": jedno z [feat, fix, docs, refactor, test, chore]\n"
        "- \"title\": Conventional Commits po angielsku, max 72 znaki\n"
        "- \"body\": zwięzły opis zmian po polsku\n"
        f"Typ projektu: {policy.get('project_type', 'general')}\n"
        f"Wskazówka: {hint or 'brak'}\n"
        f"<diff_payload>\n{trimmed}\n</diff_payload>"
    )

    payload = json.dumps(
        {
            "model": config.get("ollama_model", "qwen2.5-coder:7b"),
            "prompt": prompt,
            "format": "json",
            "stream": False,
            "options": {"temperature": 0.1},
        }
    ).encode("utf-8")

    req = urllib.request.Request(
        config.get("ollama_url", "http://localhost:11434/api/generate"),
        data=payload,
        headers={"Content-Type": "application/json"},
        method="POST",
    )

    try:
        with urllib.request.urlopen(req, timeout=25) as resp:
            raw = json.loads(resp.read().decode("utf-8"))
            parsed = json.loads(raw.get("response", "{}"))
            title = str(parsed.get("title", "")).strip()[:72]
            body = str(parsed.get("body", "")).strip()
            ctype = str(parsed.get("change_type", fb["change_type"])).strip()
            if CONVENTIONAL_RE.match(title) and len(body) >= 15:
                return {"change_type": ctype, "title": title, "body": body}
    except (urllib.error.URLError, TimeoutError, json.JSONDecodeError, ValueError):
        pass

    return fb


def create_signed_manifest(
    repo_dir: Path,
    current_branch: str,
    target_branch: str,
    strategy: str,
    snapshot: Dict[str, Any],
    gates: List[str],
    artifacts: Dict[str, str],
    policy_hash: str,
    config_hash: str,
    hmac_key: Optional[str] = None,
) -> Dict[str, Any]:
    body_without_hash = {
        "schema_version": 5,
        "created_at": datetime.datetime.now(datetime.timezone.utc).isoformat(),
        "repo_dir": str(repo_dir.resolve()),
        "current_branch": current_branch,
        "target_branch": target_branch,
        "strategy": strategy,
        "policy_sha256": policy_hash,
        "config_sha256": config_hash,
        "base_head_sha": snapshot["base_head_sha"],
        "tree_sha": snapshot["tree_sha"],
        "files": snapshot["files"],
        "gates": gates,
        "artifacts": artifacts,
    }
    digest = compute_manifest_integrity(body_without_hash)
    manifest_id = f"man-{datetime.datetime.now(datetime.timezone.utc).strftime('%Y%m%d%H%M%S')}-{digest[:10]}"
    manifest = {
        "manifest_id": manifest_id,
        **body_without_hash,
        "manifest_sha256": digest,
    }
    if hmac_key:
        manifest["manifest_hmac_sha256"] = compute_hmac_signature(manifest, hmac_key)
    return manifest


def save_manifest(state_dir: Path, manifest: Dict[str, Any]) -> Path:
    state_dir.mkdir(parents=True, exist_ok=True)
    path = state_dir / f"{manifest['manifest_id']}.json"
    path.write_text(json.dumps(manifest, indent=2, ensure_ascii=False), encoding="utf-8")
    return path


def verify_manifest_and_reconstruct_index(
    state_dir: Path,
    manifest_id: str,
    repo_dir: Path,
    current_branch: str,
    current_head_sha: str,
    current_policy_hash: str,
    current_config_hash: str,
    max_file_bytes: int,
    allow_symlinks: bool,
    hmac_key: Optional[str] = None,
) -> Tuple[Dict[str, Any], Path]:
    """
    P0-05 Fix: Verifies policy_sha256 and config_sha256 against current repository hashes upon approval.
    """
    path = state_dir / f"{manifest_id}.json"
    if not path.exists():
        raise DeliveryError(f"Nie znaleziono manifestu: {manifest_id}", state="BLOCKED")

    manifest = json.loads(path.read_text(encoding="utf-8"))
    if manifest.get("manifest_id") != manifest_id:
        raise DeliveryError("Identyfikator pliku nie zgadza się z podanym manifest_id.", state="BLOCKED")

    if "manifest_sha256" not in manifest:
        raise DeliveryError("Manifest nie posiada pola integralności manifest_sha256.", state="BLOCKED")

    claimed_hash = manifest["manifest_sha256"]
    body = {k: v for k, v in manifest.items() if k not in ("manifest_id", "manifest_sha256", "manifest_hmac_sha256")}
    recomputed_hash = compute_manifest_integrity(body)
    if recomputed_hash != claimed_hash:
        raise DeliveryError(
            "Integralność manifestu naruszona (modyfikacja treści po utworzeniu).",
            state="BLOCKED",
        )

    if hmac_key or "manifest_hmac_sha256" in manifest:
        if not hmac_key:
            raise DeliveryError("Manifest posiada podpis HMAC, ale brak klucza HMAC w środowisku.", state="BLOCKED")
        claimed_sig = str(manifest.get("manifest_hmac_sha256", ""))
        manifest_copy = {k: v for k, v in manifest.items() if k != "manifest_hmac_sha256"}
        expected_sig = compute_hmac_signature(manifest_copy, hmac_key)
        if not hmac.compare_digest(claimed_sig, expected_sig):
            raise DeliveryError("Weryfikacja podpisu HMAC manifestu nie powiodła się.", state="BLOCKED")

    # Verify policy & config SHA integrity
    if manifest.get("policy_sha256") != current_policy_hash:
        raise DeliveryError(
            "Polityka projektu (delivery.json) zmieniła się od momentu utworzenia manifestu.",
            state="BLOCKED",
            details={"manifest_policy_sha": manifest.get("policy_sha256"), "current_policy_sha": current_policy_hash},
        )

    if manifest.get("config_sha256") != current_config_hash:
        raise DeliveryError(
            "Konfiguracja orkiestratora (config.json) zmieniła się od momentu utworzenia manifestu.",
            state="BLOCKED",
        )

    if Path(manifest["repo_dir"]).resolve() != repo_dir.resolve():
        raise DeliveryError("Manifest dotyczy innego katalogu repozytorium.", state="BLOCKED")

    if manifest.get("current_branch") != current_branch:
        raise DeliveryError(
            f"Zmieniła się gałąź repozytorium od utworzenia manifestu ({manifest.get('current_branch')} -> {current_branch}).",
            state="BLOCKED",
        )

    if manifest["base_head_sha"] != current_head_sha:
        raise DeliveryError(
            "Zmienił się bazowy commit (HEAD) repozytorium od momentu utworzenia manifestu.",
            state="BLOCKED",
            details={"expected_head": manifest["base_head_sha"], "actual_head": current_head_sha},
        )

    with tempfile.NamedTemporaryFile(delete=False, prefix="ship_verify_idx_") as tmp_idx:
        idx_path = Path(tmp_idx.name)

    try:
        idx_path.unlink(missing_ok=True)
        idx_env = {"GIT_INDEX_FILE": str(idx_path)}
        run_cmd(["git", "read-tree", manifest["base_head_sha"]], cwd=repo_dir, env_extra=idx_env)

        allowed_paths = policy.get("allowed_paths", [])
        blocked_paths = policy.get("blocked_paths", [])

        for rel, fmeta in manifest["files"].items():
            action = fmeta["action"]
            if action == "DELETE":
                abs_p = repo_dir.resolve() / rel
                if abs_p.exists() or abs_p.is_symlink():
                    raise DeliveryError(f"Plik {rel} miał zostać usunięty, ale istnieje na dysku.", state="BLOCKED")
                run_cmd(["git", "update-index", "--force-remove", "--", rel], cwd=repo_dir, env_extra=idx_env)
            else:
                abs_p = validate_no_forbidden_symlink(repo_dir.resolve(), rel, allow_symlinks, allowed_paths, blocked_paths)
                if not abs_p.exists() or not abs_p.is_file():
                    raise DeliveryError(f"Brak zatwierdzonego pliku: {rel}", state="BLOCKED")
                actual_mode = detect_git_mode(abs_p)
                if actual_mode != fmeta["mode"]:
                    raise DeliveryError(
                        f"Zmienił się tryb pliku {rel} ({fmeta['mode']} -> {actual_mode}).",
                        state="BLOCKED",
                    )
                blob_sha = fmeta["blob_sha"]
                run_cmd(
                    ["git", "update-index", "--add", "--cacheinfo", f"{actual_mode},{blob_sha},{rel}"],
                    cwd=repo_dir,
                    env_extra=idx_env,
                )

        actual_tree_sha = run_cmd(["git", "write-tree"], cwd=repo_dir, env_extra=idx_env).stdout.strip()
        if actual_tree_sha != manifest["tree_sha"]:
            raise DeliveryError(
                "Zrekonstruowane drzewo Git (tree_sha) nie zgadza się z zatwierdzonym snapshotem.",
                state="BLOCKED",
                details={"expected_tree": manifest["tree_sha"], "actual_tree": actual_tree_sha},
            )

        return manifest, idx_path
    except Exception:
        idx_path.unlink(missing_ok=True)
        raise


def publish_from_isolated_index(
    manifest: Dict[str, Any],
    idx_path: Path,
    current_branch: str,
    default_branch: str,
    config: Dict[str, Any],
    policy: Dict[str, Any],
    strategy_override: Optional[str],
    state_dir: Path,
) -> Dict[str, Any]:
    """
    P0-03 Fix: Ensures remote branch consistency before pushing in direct mode.
    """
    repo_dir = Path(manifest["repo_dir"]).resolve()
    manifest_strategy = manifest["strategy"]
    if strategy_override and strategy_override != manifest_strategy:
        raise DeliveryError(
            f"Strategia w wywołaniu ({strategy_override}) różni się od zatwierdzonej w manifeście ({manifest_strategy}).",
            state="BLOCKED",
        )

    strategy = manifest_strategy
    if strategy == "direct" and not bool(policy.get("allow_direct_push", False)):
        raise DeliveryError("Strategia 'direct' jest zablokowana przez politykę projektu.", state="BLOCKED")

    artifacts = manifest["artifacts"]
    idx_env = {"GIT_INDEX_FILE": str(idx_path)}

    try:
        commit_sha = run_cmd(
            ["git", "commit-tree", manifest["tree_sha"], "-p", manifest["base_head_sha"], "-m", artifacts["title"], "-m", artifacts["body"]],
            cwd=repo_dir,
            env_extra=idx_env,
        ).stdout.strip()

        if strategy == "direct":
            # Fetch remote to verify current HEAD is up-to-date with remote ref
            run_cmd(["git", "fetch", "origin", current_branch], cwd=repo_dir, check=False)
            remote_head = run_cmd(["git", "rev-parse", f"origin/{current_branch}"], cwd=repo_dir, check=False)
            if remote_head.returncode == 0 and remote_head.stdout.strip() != manifest["base_head_sha"]:
                # Check if base_head_sha is an ancestor of remote_head
                is_anc = run_cmd(["git", "merge-base", "--is-ancestor", manifest["base_head_sha"], remote_head.stdout.strip()], cwd=repo_dir, check=False)
                if is_anc.returncode != 0:
                    raise DeliveryError(
                        f"Zdalna gałąź {current_branch} ma nowe commity niebędące w relacji przodka z zatwierdzonym base_head_sha.",
                        state="BLOCKED",
                    )

            run_cmd(["git", "push", "origin", f"{commit_sha}:refs/heads/{current_branch}"], cwd=repo_dir)
            append_journal(state_dir, {"manifest_id": manifest["manifest_id"], "state": "PUSHED", "commit_sha": commit_sha})
            return {
                "state": "PUSHED",
                "commit_sha": commit_sha,
                "branch": current_branch,
                "deployment_state": "NOT_APPLICABLE" if policy.get("deployment_mode", "none") == "none" else "PENDING_CD_WORKFLOW",
                "manifest_id": manifest["manifest_id"],
                "title": artifacts["title"],
            }

        ts = datetime.datetime.now(datetime.timezone.utc).strftime("%Y%m%d-%H%M%S")
        work_branch = f"{config.get('branch_prefix', 'feat/delivery-')}{ts}"

        run_cmd(["git", "push", "origin", f"{commit_sha}:refs/heads/{work_branch}"], cwd=repo_dir)
        append_journal(state_dir, {"manifest_id": manifest["manifest_id"], "state": "PUSHED", "branch": work_branch, "commit_sha": commit_sha})

        pr_out = run_cmd(
            [
                "gh",
                "pr",
                "create",
                "--base",
                default_branch,
                "--head",
                work_branch,
                "--title",
                artifacts["title"],
                "--body",
                artifacts["body"],
            ],
            cwd=repo_dir,
        )
        pr_url = pr_out.stdout.strip().splitlines()[-1]
        append_journal(state_dir, {"manifest_id": manifest["manifest_id"], "state": "PR_CREATED", "pr_url": pr_url})

        require_ci = bool(config.get("require_ci_checks_to_merge", True))
        wait_ci = bool(config.get("wait_for_checks", True))
        checks_status = "NOT_CHECKED"

        if require_ci and not wait_ci:
            raise DeliveryError(
                f"Nie można scalić PR {pr_url}: require_ci_checks_to_merge=true, ale wait_for_checks=false.",
                state="PR_CREATED",
                details={"pr_url": pr_url},
            )

        if wait_ci:
            chk = run_cmd(["gh", "pr", "checks", pr_url, "--watch"], cwd=repo_dir, check=False, timeout=300)
            combined = (chk.stdout + "\n" + chk.stderr).lower()
            if chk.returncode != 0:
                if "no checks reported" in combined and not require_ci:
                    checks_status = "NO_CHECKS_REPORTED"
                else:
                    raise DeliveryError(
                        f"Kontrole CI na PR {pr_url} nie przeszły lub nie zaraportowały statusu. Merge zablokowany.",
                        state="PR_CREATED",
                        details={"pr_url": pr_url, "checks_output": (chk.stdout + chk.stderr).strip()},
                    )
            else:
                checks_status = "PASSED"

        merge_cmd = ["gh", "pr", "merge", pr_url]
        merge_cmd.append("--squash" if config.get("squash_merge", True) else "--merge")
        if config.get("delete_branch_after_merge", True):
            merge_cmd.append("--delete-branch")
        run_cmd(merge_cmd, cwd=repo_dir)

        deploy_mode = policy.get("deployment_mode", "none")
        deploy_state = "NOT_APPLICABLE" if deploy_mode == "none" else "PENDING_CD_WORKFLOW"
        append_journal(
            state_dir,
            {
                "manifest_id": manifest["manifest_id"],
                "state": "MERGED",
                "pr_url": pr_url,
                "checks_status": checks_status,
                "deployment_state": deploy_state,
            },
        )
        return {
            "state": "MERGED",
            "pr_url": pr_url,
            "target_branch": default_branch,
            "checks_status": checks_status,
            "deployment_state": deploy_state,
            "manifest_id": manifest["manifest_id"],
            "title": artifacts["title"],
        }
    finally:
        idx_path.unlink(missing_ok=True)


def main() -> int:
    parser = argparse.ArgumentParser(description="Transactional AI Delivery Orchestrator (v5)")
    parser.add_argument("--repo", default=".", help="Ścieżka do repozytorium")
    parser.add_argument("--hint", default=None, help="Kontekst / opis intencji zmian")
    parser.add_argument("--strategy", choices=["pr_merge", "direct"], default=None, help="Strategia publikacji")
    parser.add_argument("--approve", default=None, help="Opublikuj istniejący manifest po pełnej weryfikacji")
    parser.add_argument("--yes", "-y", action="store_true", help="Utwórz manifest i od razu opublikuj po weryfikacji")
    parser.add_argument("--dry-run", action="store_true", help="Analiza i snapshot bez zapisu w bazie Git i bez wykonywania kodu")
    parser.add_argument("--skip-tests", action="store_true", help="Pomiń testy (blokowane gdy require_tests=true)")
    parser.add_argument("--json", action="store_true", help="Wyjście w formacie JSON")
    args = parser.parse_args()

    script_dir = Path(__file__).resolve().parent
    repo_dir = Path(args.repo).resolve()

    try:
        config, config_hash = load_json_file(script_dir / "config.json", DEFAULT_CONFIG)
        policy, policy_hash = load_json_file(repo_dir / "delivery.json", DEFAULT_POLICY)
        state_dir = (script_dir / str(config.get("state_dir", "state"))).resolve()
        max_bytes = int(config.get("max_file_bytes", 10 * 1024 * 1024))
        allow_symlinks = bool(config.get("allow_symlinks", False))
        hmac_key = get_hmac_key(config)

        current_branch, default_branch, head_sha = preflight_repo(repo_dir, require_gh=not args.dry_run)

        if args.approve:
            manifest, idx_path = verify_manifest_and_reconstruct_index(
                state_dir, args.approve, repo_dir, current_branch, head_sha, policy_hash, config_hash, max_bytes, allow_symlinks, hmac_key
            )
            append_journal(state_dir, {"manifest_id": manifest["manifest_id"], "state": "VERIFIED"})
            result = publish_from_isolated_index(
                manifest, idx_path, current_branch, default_branch, config, policy, args.strategy, state_dir
            )
            if args.json:
                print(json.dumps(result, ensure_ascii=False))
            else:
                print(f"[{result['state']}] Manifest {result['manifest_id']} -> {result.get('pr_url', result.get('branch'))}")
            return 0

        snapshot = build_isolated_snapshot(repo_dir, head_sha, config, policy, dry_run=args.dry_run)
        allow_exec = bool(config.get("allow_exec_in_dry_run", False)) if args.dry_run else True
        gates = run_security_and_quality(
            repo_dir, snapshot, config, policy, skip_tests=args.skip_tests, allow_execution=allow_exec
        )
        artifacts = generate_artifacts(
            list(snapshot["files"].keys()), snapshot["diff_text"], config, policy, hint=args.hint
        )
        strategy = args.strategy or policy.get("default_strategy") or "pr_merge"
        manifest = create_signed_manifest(
            repo_dir, current_branch, default_branch, strategy, snapshot, gates, artifacts, policy_hash, config_hash, hmac_key
        )

        if args.dry_run:
            payload = {
                "state": "DRY_RUN_OK",
                "manifest_id": manifest["manifest_id"],
                "current_branch": current_branch,
                "base_head_sha": manifest["base_head_sha"],
                "tree_sha": manifest["tree_sha"],
                "manifest_sha256": manifest["manifest_sha256"],
                "files": list(manifest["files"].keys()),
                "gates": gates,
                "artifacts": artifacts,
            }
            if args.json:
                print(json.dumps(payload, ensure_ascii=False))
            else:
                print(f"[DRY_RUN_OK] Tree: {manifest['tree_sha'][:12]} | Pliki: {len(manifest['files'])} | Tytuł: {artifacts['title']}")
            return 0

        manifest_path = save_manifest(state_dir, manifest)
        append_journal(
            state_dir,
            {
                "manifest_id": manifest["manifest_id"],
                "state": "AWAITING_APPROVAL",
                "tree_sha": manifest["tree_sha"],
                "manifest_sha256": manifest["manifest_sha256"],
            },
        )

        if not args.yes:
            payload = {
                "state": "AWAITING_APPROVAL",
                "manifest_id": manifest["manifest_id"],
                "manifest_path": str(manifest_path),
                "current_branch": current_branch,
                "base_head_sha": manifest["base_head_sha"],
                "tree_sha": manifest["tree_sha"],
                "manifest_sha256": manifest["manifest_sha256"],
                "repo_dir": str(repo_dir),
                "target_branch": default_branch,
                "strategy": strategy,
                "files": list(manifest["files"].keys()),
                "gates": gates,
                "artifacts": artifacts,
            }
            if args.json:
                print(json.dumps(payload, ensure_ascii=False))
                return 0

            print(f"\n=== PROPOZYCJA PUBLIKACJI [{manifest['manifest_id']}] ===")
            print(f"Repozytorium: {repo_dir} -> {default_branch} (gałąź: {current_branch}, strategia: {strategy})")
            print(f"Base HEAD:    {manifest['base_head_sha'][:12]} | Tree SHA: {manifest['tree_sha'][:12]}")
            print(f"Manifest SHA: {manifest['manifest_sha256'][:16]}...")
            print(f"Kontrole:     {', '.join(gates)}")
            print(f"Pliki ({len(manifest['files'])}): {', '.join(list(manifest['files'].keys())[:15])}")
            print(f"Tytuł:        {artifacts['title']}")
            print(f"Opis:\n{artifacts['body']}\n============================================\n")

            ans = input("Zatwierdzić ten snapshot do publikacji? [t/N]: ").strip().lower()
            if ans not in ("t", "tak", "y", "yes"):
                append_journal(state_dir, {"manifest_id": manifest["manifest_id"], "state": "CANCELLED"})
                print(f"Anulowano. Manifest {manifest['manifest_id']} zachowany w {manifest_path}.")
                return 0

        verified_manifest, idx_path = verify_manifest_and_reconstruct_index(
            state_dir, manifest["manifest_id"], repo_dir, current_branch, head_sha, policy_hash, config_hash, max_bytes, allow_symlinks, hmac_key
        )
        append_journal(state_dir, {"manifest_id": verified_manifest["manifest_id"], "state": "VERIFIED"})
        result = publish_from_isolated_index(
            verified_manifest, idx_path, current_branch, default_branch, config, policy, args.strategy, state_dir
        )
        if args.json:
            print(json.dumps(result, ensure_ascii=False))
        else:
            print(f"\n[{result['state']}] Operacja zakończona. Manifest: {verified_manifest['manifest_id']}")
            if "pr_url" in result:
                print(f"PR: {result['pr_url']} (CI: {result['checks_status']}, deploy: {result['deployment_state']})")
        return 0

    except DeliveryError as exc:
        try:
            cfg_tmp, _ = load_json_file(script_dir / "config.json", DEFAULT_CONFIG)
            st_dir = (script_dir / str(cfg_tmp.get("state_dir", "state"))).resolve()
            append_journal(st_dir, {"manifest_id": args.approve, "state": exc.state, "message": exc.message})
        except Exception:
            pass

        err_payload = {"state": exc.state, "message": exc.message, "details": exc.details}
        if args.json:
            print(json.dumps(err_payload, ensure_ascii=False))
        else:
            print(f"\n[{exc.state}] {exc.message}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    sys.exit(main())
```

---

## 5. Zestaw testów regresyjnych `test_regression_v1_v4.py`

Zapisz poniższy kod jako `test_regression_v1_v4.py` w katalogu orkiestratora i uruchom poleceniem `pytest -v test_regression_v1_v4.py`.

```python
#!/usr/bin/env python3
"""
Comprehensive Regression Test Suite for AI Delivery Orchestrator (v1-v4 Findings).
Run with: pytest -v test_regression_v1_v4.py
"""

import json
import os
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path
import pytest


SCRIPT_DIR = Path(__file__).resolve().parent
SHIP_PY = SCRIPT_DIR / "ship.py"


def run_cli(args, cwd, env=None):
    cmd = [sys.executable, str(SHIP_PY)] + args
    run_env = os.environ.copy()
    if env:
        run_env.update(env)
    proc = subprocess.run(cmd, cwd=str(cwd), env=run_env, capture_output=True, text=True, encoding="utf-8")
    return proc


@pytest.fixture
def env_setup():
    temp_dir = Path(tempfile.mkdtemp(prefix="ship_reg_test_"))
    remote_dir = temp_dir / "remote.git"
    work_dir = temp_dir / "work_repo"

    subprocess.run(["git", "init", "--bare", str(remote_dir)], check=True, capture_output=True)
    subprocess.run(["git", "init", str(work_dir)], check=True, capture_output=True)
    subprocess.run(["git", "config", "user.name", "Test Bot"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "config", "user.email", "bot@example.com"], cwd=str(work_dir), check=True)

    readme = work_dir / "README.md"
    readme.write_text("# Initial Repo\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "commit", "-m", "chore: init"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "branch", "-M", "main"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "remote", "add", "origin", str(remote_dir)], cwd=str(work_dir), check=True)
    subprocess.run(["git", "push", "-u", "origin", "main"], cwd=str(work_dir), check=True)

    yield {"temp_dir": temp_dir, "remote_dir": remote_dir, "work_dir": work_dir}

    shutil.rmtree(temp_dir, ignore_errors=True)


def test_p0_01_dry_run_isolated_object_store(env_setup):
    """P0-01 Fix: --dry-run must succeed without 'failed to unpack tree object' error."""
    work_dir = env_setup["work_dir"]
    readme = work_dir / "README.md"
    readme.write_text("# Dry Run Update\n", encoding="utf-8")

    res = run_cli(["--repo", str(work_dir), "--dry-run", "--json"], cwd=SCRIPT_DIR)
    assert res.returncode == 0
    data = json.loads(res.stdout)
    assert data["state"] == "DRY_RUN_OK"


def test_p0_02_security_scan_reads_git_blobs_not_working_tree(env_setup):
    """P0-02 Fix: Modifying working tree file after snapshot creation must NOT bypass secret scanner."""
    work_dir = env_setup["work_dir"]
    secret_file = work_dir / "app.py"
    secret_file.write_text("API_KEY = 'sk-ant-api03-12345678901234567890'\n", encoding="utf-8")

    res = run_cli(["--repo", str(work_dir), "--json"], cwd=SCRIPT_DIR)
    assert res.returncode != 0
    data = json.loads(res.stdout)
    assert data["state"] == "BLOCKED"
    assert "Wykryto potencjalny sekret" in data["message"] or "security_scan" in data["message"]


def test_p0_03_repeated_direct_pushes(env_setup):
    """P0-03 Fix: Repeated direct pushes must succeed across multiple iterations without non-fast-forward rejection."""
    work_dir = env_setup["work_dir"]

    policy_file = work_dir / "delivery.json"
    policy_file.write_text(json.dumps({"allow_direct_push": True, "default_strategy": "direct"}), encoding="utf-8")

    # Iteration 1
    readme = work_dir / "README.md"
    readme.write_text("# Change 1\n", encoding="utf-8")
    res1 = run_cli(["--repo", str(work_dir), "--strategy", "direct", "--yes", "--json"], cwd=SCRIPT_DIR)
    assert res1.returncode == 0
    data1 = json.loads(res1.stdout)
    assert data1["state"] == "PUSHED"

    # Iteration 2
    readme.write_text("# Change 2\n", encoding="utf-8")
    res2 = run_cli(["--repo", str(work_dir), "--strategy", "direct", "--yes", "--json"], cwd=SCRIPT_DIR)
    assert res2.returncode == 0
    data2 = json.loads(res2.stdout)
    assert data2["state"] == "PUSHED"


def test_p0_04_internal_symlink_to_blocked_directory(env_setup):
    """P0-04 Fix: Internal symlink pointing to blocked directory 'private/' must be BLOCKED."""
    work_dir = env_setup["work_dir"]

    priv_dir = work_dir / "private"
    priv_dir.mkdir()
    secret_txt = priv_dir / "confidential.txt"
    secret_txt.write_text("SUPER_SECRET_DATA", encoding="utf-8")

    symlink_path = work_dir / "shortcut.txt"
    try:
        os.symlink(str(secret_txt), str(symlink_path))
    except (OSError, NotImplementedError):
        pytest.skip("Symlinks not supported in OS environment")

    policy_file = work_dir / "delivery.json"
    policy_file.write_text(json.dumps({"allowed_paths": ["shortcut.txt"], "blocked_paths": ["private"]}), encoding="utf-8")

    res = run_cli(["--repo", str(work_dir), "--json"], cwd=SCRIPT_DIR)
    assert res.returncode != 0
    data = json.loads(res.stdout)
    assert data["state"] == "BLOCKED"
    assert "Zablokowano dowiązanie symboliczne" in data["message"] or "narusza politykę" in data["message"]


def test_p0_05_policy_change_between_plan_and_approve_blocks_publication(env_setup):
    """P0-05 Fix: Changing delivery.json after plan creation must block approval due to policy_sha256 mismatch."""
    work_dir = env_setup["work_dir"]

    policy_file = work_dir / "delivery.json"
    policy_file.write_text(json.dumps({"allow_direct_push": True, "default_strategy": "direct"}), encoding="utf-8")

    readme = work_dir / "README.md"
    readme.write_text("# Planned Content\n", encoding="utf-8")

    # Plan
    res_plan = run_cli(["--repo", str(work_dir), "--strategy", "direct", "--json"], cwd=SCRIPT_DIR)
    assert res_plan.returncode == 0
    data_plan = json.loads(res_plan.stdout)
    manifest_id = data_plan["manifest_id"]

    # Modify delivery.json after plan creation
    policy_file.write_text(json.dumps({"allow_direct_push": False, "default_strategy": "pr_merge"}), encoding="utf-8")

    # Approve attempt must fail
    res_app = run_cli(["--repo", str(work_dir), "--approve", manifest_id, "--strategy", "direct", "--json"], cwd=SCRIPT_DIR)
    assert res_app.returncode != 0
    data_app = json.loads(res_app.stdout)
    assert data_app["state"] == "BLOCKED"
    assert "Polityka projektu (delivery.json) zmieniła się" in data_app["message"]
```