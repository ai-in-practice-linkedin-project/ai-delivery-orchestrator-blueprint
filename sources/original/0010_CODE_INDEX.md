# CODE_INDEX — szybka nawigacja po `ship.py`

Zamiast czytać cały plik, wyszukaj nazwę funkcji lub otwórz podany zakres linii. **Numery linii trzeba odświeżyć po modyfikacji kodu.**

| Funkcja | Linie |
|---|---:|
| `append_journal` | 85–90 |
| `run_cmd` | 93–135 |
| `load_json_file` | 138–149 |
| `sha256_bytes` | 152–153 |
| `compute_manifest_integrity` | 156–158 |
| `compute_hmac_signature` | 161–163 |
| `get_hmac_key` | 166–169 |
| `isolated_git_object_store` | 173–187 |
| `preflight_repo` | 190–231 |
| `path_matches_prefixes` | 234–242 |
| `is_path_allowed_by_policy` | 245–250 |
| `detect_git_mode` | 253–256 |
| `resolve_and_validate_path` | 259–295 |
| `build_snapshot_from_bytes` | 298–408 |
| `scan_snapshot_objects` | 411–490 |
| `fallback_artifacts` | 493–507 |
| `generate_artifacts` | 510–562 |
| `create_manifest` | 565–601 |
| `save_manifest` | 604–608 |
| `verify_manifest_and_reconstruct_index` | 611–719 |
| `verify_remote_branch_base` | 722–731 |
| `publish_from_manifest` | 734–887 |
| `main` | 890–1060 |

## Powiązania z FIX

- FIX-01: `verify_manifest_and_reconstruct_index`, `main`
- FIX-02: `isolated_git_object_store`, `build_snapshot_from_bytes`, `scan_snapshot_objects`, `main`
- FIX-03: `verify_remote_branch_base`, `publish_from_manifest`
- FIX-04: `run_cmd`, `build_snapshot_from_bytes`, `verify_manifest_and_reconstruct_index`
- FIX-05: `create_manifest`, `publish_from_manifest`

## Przykład lokalnego odczytu

```bash
rg -n 'verify_manifest_and_reconstruct_index|publish_from_manifest' ship.py
sed -n '722,770p' ship.py
git diff --unified=3 -- ship.py test_regression_v1_v5.py
```

Mapa nie zastępuje testów ani analizy diffu.
