# AI Delivery Orchestrator v4 — Specification & Implementation

## 1. Wykaz zmian i poprawek w wersji v4

Wersja v4 rozwiązuje wszystkie problemy zidentyfikowane podczas audytu v3:

1. **Bezpieczna publikacja bez skażenia roboczego drzewa (`git push origin <commit_sha>:refs/heads/<work_branch>`):**
   - Zamiast wywoływać `git merge --ff-only` na brudnym katalogu roboczym (co powodowało błędy Git przy nieśledzonych plikach lub lokalnych modyfikacjach), skrypt tworzy obiekt commita z odizolowanego indeksu (`GIT_INDEX_FILE`), a następnie wypycha ten obiekt bezpośrednio do zdalnej referencji (`refs/heads/<work_branch>`). Katalog roboczy użytkownika pozostaje nietknięty.
2. **Ochrona przed dowiązaniami symbolicznymi (`Path.is_symlink()`):**
   - Skrypt weryfikuje każdy plik w zakresie publikacji pod kątem dowiązań symbolicznych. Domyślnie symlinki są blokowane (`BLOCKED`). Gdy opcja `allow_symlinks: true` jest włączona, skrypt bezwzględnie wymaga, aby cel dowiązania po rozwiązaniu ścieżki znajdował się wewnątrz katalogu repozytorium (`repo_dir`).
3. **Egzekwowanie polityki ścieżek dla obu stron operacji `rename`:**
   - Wykrywając operację zmiany nazwy lub przeniesienia (`old_path -> new_path`), skrypt sprawdza reguły `allowed_paths` oraz `blocked_paths` zarówno dla ścieżki źródłowej (`old_path`), jak i docelowej (`new_path`). Jeśli którakolwiek ścieżka łamie reguły, operacja zostaje zablokowana (`BLOCKED`).
4. **Rozszerzona kontrola integralności manifestu i podpis HMAC-SHA256:**
   - Manifest zawiera metadane: `current_branch`, `base_head_sha`, `tree_sha`, `strategy`, `policy_sha256` oraz `config_sha256`.
   - W przypadku ustawienia zmiennej środowiskowej `DELIVERY_MANIFEST_HMAC_KEY` skrypt generuje oraz weryfikuje podpis HMAC-SHA256 z użyciem `hmac.compare_digest`.
5. **Czysty podgląd (`--dry-run`):**
   - Podczas uruchomienia w trybie `--dry-run` skrypt nie zapisuje żadnych luźnych obiektów w produkcyjnej bazie Git (używa odizolowanej struktury tymczasowej), nie uruchamia komend projektowych oraz nie modyfikuje stanu w katalogu roboczym.
6. **Automatyczny zestaw testów integracyjnych (`test_delivery_orchestrator.py`):**
   - Zapewnia pełny zestaw testów opartych na `pytest` przetestowanych na odizolowanych, lokalnych repozytoriach Git oraz lokalnym repozytorium zdalnym (`git init --bare`).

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

## 3. Szablon profilu projektu `delivery.example.json`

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

## 4. Orkiestrator `ship.py` (v4)

```python
#!/usr/bin/env python3
"""
Transactional AI Delivery Orchestrator (v4).
Zero external pip dependencies.
- Builds isolated Git index (GIT_INDEX_FILE) without touching user working tree.
- Pushes commit objects directly to remote refs without merging in dirty working tree.
- Validates symlinks to prevent directory traversal or outside file leaks.
- Enforces path policy on both source and target for renamed files.
- Protects manifest integrity via canonical SHA-256 and optional HMAC-SHA256 signature.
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


def sha256_file(path: Path, max_bytes: int) -> str:
    size = path.stat().st_size
    if size > max_bytes:
        raise DeliveryError(f"Plik {path.name} przekracza limit rozmiaru ({size} > {max_bytes} bajtów).", state="BLOCKED")
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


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


def validate_no_forbidden_symlink(repo_root: Path, rel_path: str, allow_symlinks: bool) -> Path:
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
                resolved_target.relative_to(repo_root)
            except ValueError as exc:
                raise DeliveryError(
                    f"Dowiązanie symboliczne {rel_path} wskazuje poza katalog repozytorium.",
                    state="BLOCKED",
                ) from exc

    resolved_final = (repo_root / rel_path).resolve()
    try:
        resolved_final.relative_to(repo_root)
    except ValueError as exc:
        raise DeliveryError(
            f"Ścieżka {rel_path} wychodzi poza katalog repozytorium.",
            state="BLOCKED",
        ) from exc
    return resolved_final


def build_isolated_snapshot(
    repo_dir: Path,
    head_sha: str,
    config: Dict[str, Any],
    policy: Dict[str, Any],
    dry_run: bool = False,
) -> Dict[str, Any]:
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
    if dry_run:
        temp_obj_dir = Path(tempfile.mkdtemp(prefix="ship_obj_"))

    try:
        idx_path.unlink(missing_ok=True)
        idx_env = {"GIT_INDEX_FILE": str(idx_path)}
        if temp_obj_dir:
            idx_env["GIT_OBJECT_DIRECTORY"] = str(temp_obj_dir)

        run_cmd(["git", "read-tree", head_sha], cwd=repo_root, env_extra=idx_env)

        for item in entries:
            rel = item["path"]
            action = item["action"]
            if action == "DELETE":
                run_cmd(["git", "update-index", "--force-remove", "--", rel], cwd=repo_root, env_extra=idx_env)
                file_records[rel] = {"action": "DELETE", "mode": "000000", "sha256": "DELETED"}
                diff_chunks.append(f"--- a/{rel}\n+++ /dev/null\n[Deleted file]")
            else:
                abs_p = validate_no_forbidden_symlink(repo_root, rel, allow_symlinks)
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
    logs: List[str] = []
    blocked_names = set(config.get("blocked_filenames", []))
    blocked_exts = {e.lower() for e in config.get("blocked_extensions", [])}
    max_bytes = int(config.get("max_file_bytes", 10 * 1024 * 1024))
    allow_symlinks = bool(config.get("allow_symlinks", False))

    for rel, meta in snapshot["files"].items():
        p = Path(rel)
        if p.name in blocked_names or p.suffix.lower() in blocked_exts:
            raise DeliveryError(f"Zablokowano niedozwolony plik lub rozszerzenie: {rel}", state="BLOCKED")

        if meta["action"] == "UPSERT":
            abs_p = validate_no_forbidden_symlink(repo_dir.resolve(), rel, allow_symlinks)
            if not abs_p.exists() or not abs_p.is_file():
                raise DeliveryError(f"Plik {rel} zniknął podczas weryfikacji.", state="BLOCKED")
            raw = abs_p.read_bytes()
            if len(raw) > max_bytes:
                raise DeliveryError(f"Plik {rel} przekracza limit rozmiaru.", state="BLOCKED")
            if b"\x00" in raw[:4096]:
                raise DeliveryError(f"Wykryto zawartość binarną w {rel}.", state="BLOCKED")
            try:
                full_text = raw.decode("utf-8")
            except UnicodeDecodeError as exc:
                raise DeliveryError(f"Plik {rel} nie jest poprawnym UTF-8.", state="BLOCKED") from exc

            for label, pattern in SECRET_PATTERNS:
                if pattern.search(full_text):
                    raise DeliveryError(f"Wykryto potencjalny sekret w treści pliku {rel} ({label}).", state="BLOCKED")

    logs.append("security_scan: PASSED_FULL_CONTENT")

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
        f"### Weryfikacja\n- Pełny skan sekretów oraz kontrole polityki zakończone sukcesem."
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
        "schema_version": 4,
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
    max_file_bytes: int,
    allow_symlinks: bool,
    hmac_key: Optional[str] = None,
) -> Tuple[Dict[str, Any], Path]:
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

        for rel, fmeta in manifest["files"].items():
            action = fmeta["action"]
            if action == "DELETE":
                abs_p = repo_dir.resolve() / rel
                if abs_p.exists() or abs_p.is_symlink():
                    raise DeliveryError(f"Plik {rel} miał zostać usunięty, ale istnieje na dysku.", state="BLOCKED")
                run_cmd(["git", "update-index", "--force-remove", "--", rel], cwd=repo_dir, env_extra=idx_env)
            else:
                abs_p = validate_no_forbidden_symlink(repo_dir.resolve(), rel, allow_symlinks)
                if not abs_p.exists() or not abs_p.is_file():
                    raise DeliveryError(f"Brak zatwierdzonego pliku: {rel}", state="BLOCKED")
                actual_mode = detect_git_mode(abs_p)
                if actual_mode != fmeta["mode"]:
                    raise DeliveryError(
                        f"Zmienił się tryb pliku {rel} ({fmeta['mode']} -> {actual_mode}).",
                        state="BLOCKED",
                    )
                actual_sha = sha256_file(abs_p, max_file_bytes)
                if actual_sha != fmeta["sha256"]:
                    raise DeliveryError(f"Zmieniła się zawartość pliku {rel} po zatwierdzeniu.", state="BLOCKED")
                blob_sha = run_cmd(["git", "hash-object", "-w", "--", str(abs_p)], cwd=repo_dir, env_extra=idx_env).stdout.strip()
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
    parser = argparse.ArgumentParser(description="Transactional AI Delivery Orchestrator (v4)")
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
                state_dir, args.approve, repo_dir, current_branch, head_sha, max_bytes, allow_symlinks, hmac_key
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
            state_dir, manifest["manifest_id"], repo_dir, current_branch, head_sha, max_bytes, allow_symlinks, hmac_key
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

## 5. `ship.bat` (Windows Helper)

```bat
@echo off
python "%~dp0ship.py" %*
```

---

## 6. `jarvis_prompt_snippet.md`

```markdown
## Zasada publikacji projektów (AI Delivery Orchestrator v4)
Gdy użytkownik prosi o opublikowanie zmian, wykonanie deployu lub utworzenie PR na GitHub:
1. NIGDY nie uruchamiaj bezpośrednich poleceń `git add`, `git commit`, `git push` ani `gh pr merge`.
2. Najpierw wygeneruj manifest operacji:
   `python C:\projects\repo-agent\ship.py --repo "<ścieżka_projektu>" --hint "<opis intencji>" --json`
3. Jeśli odpowiedź zawiera `state == "BLOCKED"`, przeczytaj komunikat błędu `message` i zatrzymaj operację.
4. Jeśli `state == "AWAITING_APPROVAL"`, odczytaj użytkownikowi `manifest_id`, skrót `tree_sha`, zbiór zmienionych plików, wynik `gates` oraz proponowany tytuł i opis. Zapytaj o wyraźną zgodę na opublikowanie tego konkretnego manifestu.
5. Po uzyskaniu zgody wykonaj:
   `python C:\projects\repo-agent\ship.py --repo "<ścieżka_projektu>" --approve "<manifest_id>" --json`
6. Raportuj wyłącznie faktyczny wynik zwracany w odpowiedzi (`PUSHED`, `PR_CREATED`, `MERGED`, `deployment_state`).
```

---

## 7. Zestaw testów integracyjnych i bezpieczeństwa `test_delivery_orchestrator.py`

Zapisz poniższy kod jako `test_delivery_orchestrator.py` w katalogu orkiestratora i uruchom poleceniem `pytest`:

```python
#!/usr/bin/env python3
"""
Automated Integration & Security Test Suite for AI Delivery Orchestrator v4.
Execute with: pytest -v test_delivery_orchestrator.py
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
    temp_dir = Path(tempfile.mkdtemp(prefix="ship_test_env_"))
    remote_dir = temp_dir / "remote.git"
    work_dir = temp_dir / "work_repo"

    # 1. Bare remote repo
    subprocess.run(["git", "init", "--bare", str(remote_dir)], check=True, capture_output=True)

    # 2. Local working repo
    subprocess.run(["git", "init", str(work_dir)], check=True, capture_output=True)
    subprocess.run(["git", "config", "user.name", "Test Bot"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "config", "user.email", "bot@example.com"], cwd=str(work_dir), check=True)

    readme = work_dir / "README.md"
    readme.write_text("# Test Repo\nInitial content\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "commit", "-m", "chore: initial commit"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "branch", "-M", "main"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "remote", "add", "origin", str(remote_dir)], cwd=str(work_dir), check=True)
    subprocess.run(["git", "push", "-u", "origin", "main"], cwd=str(work_dir), check=True)

    yield {"temp_dir": temp_dir, "remote_dir": remote_dir, "work_dir": work_dir}

    shutil.rmtree(temp_dir, ignore_errors=True)


def test_dirty_working_tree_publish_direct(env_setup):
    """
    Test v4 fix for P0: Publishing direct snapshot when user has dirty working tree and untracked files.
    Must push clean commit to remote WITHOUT git merge failing on local dirty files.
    """
    work_dir = env_setup["work_dir"]
    remote_dir = env_setup["remote_dir"]

    # Modified tracked file
    readme = work_dir / "README.md"
    readme.write_text("# Test Repo\nUpdated content for release\n", encoding="utf-8")

    # Untracked file
    untracked = work_dir / "new_untracked.txt"
    untracked.write_text("Secret untracked file\n", encoding="utf-8")

    # Enable direct push policy
    policy_file = work_dir / "delivery.json"
    policy_file.write_text(json.dumps({"allow_direct_push": True, "default_strategy": "direct"}), encoding="utf-8")

    # Plan
    res_plan = run_cli(["--repo", str(work_dir), "--strategy", "direct", "--json"], cwd=SCRIPT_DIR)
    assert res_plan.returncode == 0
    data_plan = json.loads(res_plan.stdout)
    assert data_plan["state"] == "AWAITING_APPROVAL"
    manifest_id = data_plan["manifest_id"]

    # Approve & Push
    res_app = run_cli(["--repo", str(work_dir), "--approve", manifest_id, "--strategy", "direct", "--json"], cwd=SCRIPT_DIR)
    assert res_app.returncode == 0
    data_app = json.loads(res_app.stdout)
    assert data_app["state"] == "PUSHED"

    # Verify remote object received commit without failing
    commit_sha = data_app["commit_sha"]
    rev_check = subprocess.run(["git", "rev-parse", commit_sha], cwd=str(remote_dir), capture_output=True, text=True)
    assert rev_check.returncode == 0


def test_symlink_escaping_blocked(env_setup):
    """
    Test v4 fix for P0: Symlink outside repository must be BLOCKED.
    """
    work_dir = env_setup["work_dir"]
    temp_dir = env_setup["temp_dir"]

    secret_outside = temp_dir / "outside_secret.txt"
    secret_outside.write_text("CONFIDENTIAL_DATA", encoding="utf-8")

    symlink_path = work_dir / "symlink_test.txt"
    try:
        os.symlink(str(secret_outside), str(symlink_path))
    except (OSError, NotImplementedError):
        pytest.skip("Symlinks not supported in this environment")

    res = run_cli(["--repo", str(work_dir), "--json"], cwd=SCRIPT_DIR)
    assert res.returncode != 0 or "BLOCKED" in res.stdout
    data = json.loads(res.stdout)
    assert data["state"] == "BLOCKED"
    assert "Zablokowano dowiązanie symboliczne" in data["message"] or "wskazuje poza" in data["message"]


def test_rename_policy_check_on_source_and_destination(env_setup):
    """
    Test v4 fix for P1: Renaming a file from blocked directory 'private/' to allowed 'public/' must be BLOCKED.
    """
    work_dir = env_setup["work_dir"]

    # Add tracked file in private/
    priv_dir = work_dir / "private"
    priv_dir.mkdir()
    secret_file = priv_dir / "secret.txt"
    secret_file.write_text("private data", encoding="utf-8")

    subprocess.run(["git", "add", "private/secret.txt"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "commit", "-m", "chore: add private file"], cwd=str(work_dir), check=True)
    subprocess.run(["git", "push", "origin", "main"], cwd=str(work_dir), check=True)

    # Rename private/secret.txt to public/secret.txt
    pub_dir = work_dir / "public"
    pub_dir.mkdir()
    subprocess.run(["git", "mv", "private/secret.txt", "public/secret.txt"], cwd=str(work_dir), check=True)

    # Set policy blocking private/
    policy_file = work_dir / "delivery.json"
    policy_file.write_text(json.dumps({"allowed_paths": ["public"], "blocked_paths": ["private"]}), encoding="utf-8")

    res = run_cli(["--repo", str(work_dir), "--json"], cwd=SCRIPT_DIR)
    assert res.returncode != 0
    data = json.loads(res.stdout)
    assert data["state"] == "BLOCKED"
    assert "Zablokowano zmianę nazwy" in data["message"]


def test_hmac_signature_verification(env_setup):
    """
    Test v4 HMAC signature feature. Manipulated manifest must fail HMAC check.
    """
    work_dir = env_setup["work_dir"]
    readme = work_dir / "README.md"
    readme.write_text("# Updated\n", encoding="utf-8")

    env_key = {"DELIVERY_MANIFEST_HMAC_KEY": "super-secret-key-123"}

    res_plan = run_cli(["--repo", str(work_dir), "--json"], cwd=SCRIPT_DIR, env=env_key)
    assert res_plan.returncode == 0
    data_plan = json.loads(res_plan.stdout)
    manifest_id = data_plan["manifest_id"]

    manifest_file = SCRIPT_DIR / "state" / f"{manifest_id}.json"
    assert manifest_file.exists()

    # Manipulate manifest body without updating HMAC signature
    mdata = json.loads(manifest_file.read_text(encoding="utf-8"))
    mdata["artifacts"]["title"] = "feat(hacked): injected title"
    manifest_file.write_text(json.dumps(mdata), encoding="utf-8")

    # Approve attempt must fail
    res_app = run_cli(["--repo", str(work_dir), "--approve", manifest_id, "--json"], cwd=SCRIPT_DIR, env=env_key)
    assert res_app.returncode != 0
    data_app = json.loads(res_app.stdout)
    assert data_app["state"] == "BLOCKED"
    assert "Integralność manifestu naruszona" in data_app["message"] or "HMAC" in data_app["message"]
```