# Końcowy audyt AI Delivery Orchestrator v5
## Wersja skonsolidowana po audycie i meta-audycie

**Status wydania v5: NO-GO**  
**Status poprzedniego audytu: PARTIALLY VALID**  
**Decyzja o architekturze: bez przebudowy**  
**Zakres napraw: tylko pięć uzasadnionych korekt istniejącej implementacji**  
**Data: 23.11.2026**

### Zasada selekcji

W raporcie uwzględniono wyłącznie pozycje, dla których istnieje:
1. odtwarzalny błąd wykonania, **albo**
2. konkretna sprzeczność między kodem a zadeklarowanym zachowaniem, **albo**
3. niespełniony warunek integralności, na którym opiera się istniejący mechanizm.

Dla każdej pozycji przytoczono błędny fragment, przedstawiono minimalną poprawkę i wskazano test akceptacyjny. **Nie dodano ulepszeń, które wymagałyby dopiero nowej decyzji o zakresie lub modelu zagrożeń.** Przykłady kodu w sekcjach „Poprawiona wersja” opisują wymagane zmiany; fragmenty oznaczone jako pseudokod nie są gotową łatką do bezpośredniego wklejenia.

### Dowody

Ponowne wykonanie oryginalnego zestawu `test_regression_v1_v4.py` z v5: **3 PASS, 2 FAIL**. Testy uruchomiono na rzeczywistych, izolowanych repozytoriach Git. Zastąpiono wyłącznie `gh auth status` lokalną atrapą, więc nie zweryfikowano GitHub API, PR, CI ani merge.

Po korekcie samego parametru `policy` w kopii testowej pierwszy push `direct` przechodzi, natomiast drugi kończy się błędem `non-fast-forward`. Nie jest to poprawka wdrożona do oryginalnego pliku.

---

## FIX-01 — Niezdefiniowane `policy` podczas `--approve`

**Kategoria:** DEFECT · **Priorytet:** P0  
**Czy nowy zbędny wymóg? NIE.** To błąd deterministyczny w istniejącej funkcji.

**Błędna kwestia — oryginalny kod:**

```python
def verify_manifest_and_reconstruct_index(
    state_dir, manifest_id, repo_dir, current_branch,
    current_head_sha, current_policy_hash, current_config_hash,
    max_file_bytes, allow_symlinks, hmac_key=None
):
    ...
    allowed_paths = policy.get("allowed_paths", [])
    blocked_paths = policy.get("blocked_paths", [])
```

Zmienna `policy` nie została zdefiniowana w zakresie funkcji. Oryginalny test `test_p0_03_repeated_direct_pushes` kończy się `NameError` już przy pierwszej próbie zatwierdzenia.

**Poprawiona wersja — minimalna korekta:**

```python
def verify_manifest_and_reconstruct_index(
    state_dir, manifest_id, repo_dir, current_branch,
    current_head_sha, current_policy_hash, current_config_hash,
    max_file_bytes, allow_symlinks, policy, hmac_key=None
):
    ...
    allowed_paths = policy.get("allowed_paths", [])
    blocked_paths = policy.get("blocked_paths", [])
```

Przekazać już załadowaną i sprawdzoną `policy` w **obu** miejscach wywołania funkcji (`--approve` i ścieżka `--yes` / akceptacji interaktywnej). Zachować istniejącą kontrolę `policy_sha256`.

**Test akceptacyjny:** plan → `--approve` oraz plan → `--yes` nie kończą się `NameError`; ograniczenia ścieżek nadal obowiązują.

**Decyzja: REQUIRED.**

---

## FIX-02 — Niedostępne obiekty Git podczas `--dry-run`

**Kategoria:** DEFECT · **Priorytet:** P0  
**Czy nowy zbędny wymóg? NIE.** Naprawa istniejącego, zadeklarowanego trybu CLI.

**Błędna kwestia — oryginalny kod:**

```python
# build_isolated_snapshot()
idx_env["GIT_OBJECT_DIRECTORY"] = str(temp_obj_dir)
idx_env["GIT_ALTERNATE_OBJECT_DIRECTORIES"] = str(main_objects_dir)
...
finally:
    if temp_obj_dir and temp_obj_dir.exists():
        shutil.rmtree(temp_obj_dir, ignore_errors=True)

# run_security_and_quality()
cat_proc = run_cmd(["git", "cat-file", "-p", blob_sha], cwd=repo_dir)
```

Dwa niezależne błędy:
- tymczasowy magazyn jest usuwany przed skanowaniem;
- `git cat-file` nie otrzymuje `GIT_OBJECT_DIRECTORY` wskazującego magazyn utworzonych blobów.

Samo opóźnienie `rmtree()` **nie wystarcza**.

**Poprawiona wersja — wymagana kolejność i środowisko (pseudokod):**

```python
with isolated_git_object_store() as object_env:
    snapshot = build_isolated_snapshot(
        repo_dir, head_sha, config, policy,
        git_env=object_env
    )
    gates = run_security_and_quality(
        repo_dir, snapshot, config, policy,
        git_env=object_env,
        allow_execution=False
    )
# magazyn tymczasowy usuń dopiero po użyciu przez skaner
```

W funkcji skanera:

```python
cat_proc = run_cmd(
    ["git", "cat-file", "-p", blob_sha],
    cwd=repo_dir,
    env_extra=git_env,
)
```

`object_env` musi zawierać zarówno `GIT_OBJECT_DIRECTORY` (tymczasowe nowe obiekty), jak i `GIT_ALTERNATE_OBJECT_DIRECTORIES` (istniejące obiekty repozytorium). Nie zmieniać zwykłego indeksu ani `HEAD`.

**Test akceptacyjny:** `--dry-run --json` zwraca `DRY_RUN_OK`, analizuje nowe bloby i nie zapisuje obiektów do właściwej bazy Git; skaner blokuje syntetyczny sekret umieszczony w nowym pliku.

**Decyzja: REQUIRED.**

---

## FIX-03 — Drugi push `direct` kończy się `non-fast-forward`

**Kategoria:** DEFECT · **Priorytet:** P0 dla obsługi deklarowanych kolejnych iteracji  
**Czy nowy zbędny wymóg? NIE.** Oryginalny zestaw testów jawnie wymaga kolejnych publikacji.

**Błędna kwestia — oryginalny kod:**

```python
commit_sha = run_cmd([
    "git", "commit-tree", manifest["tree_sha"],
    "-p", manifest["base_head_sha"],
    "-m", artifacts["title"], "-m", artifacts["body"]
], cwd=repo_dir, env_extra=idx_env).stdout.strip()

run_cmd(["git", "fetch", "origin", current_branch], cwd=repo_dir, check=False)

# Sprawdzenie przodka nie zmienia rodzica już utworzonego commita:
run_cmd(["git", "push", "origin",
         f"{commit_sha}:refs/heads/{current_branch}"], cwd=repo_dir)
```

`git fetch` nie zmienia rodzica commita utworzonego przez `commit-tree`. Po pierwszym push lokalny `HEAD` nadal wskazuje poprzednią bazę. Drugi push może zostać odrzucony jako `non-fast-forward`.

**Poprawiona wersja — minimalny bezpieczny kontrakt:**

```python
# PRZED utworzeniem commita i przed push:
remote_head = read_exact_remote_branch_sha("origin", current_branch)

if remote_head != manifest["base_head_sha"]:
    raise DeliveryError(
        "Zmieniła się zdalna baza. "
        "Odtwórz snapshot względem aktualnego remote HEAD "
        "i uzyskaj ponowną akceptację.",
        state="BLOCKED",
    )

# Tylko gdy baza nadal jest aktualna:
commit_sha = create_commit(
    tree_sha=manifest["tree_sha"],
    parent_sha=remote_head,
)
push_commit(commit_sha, current_branch)
```

To **bezpieczna minimalna korekta blokująca nieaktualną publikację**. Aby spełnić dodatkowo istniejący test *dwóch automatycznych publikacji z rzędu*, orkiestrator musi po pierwszym push bezpiecznie utrzymywać / odtwarzać właściwą bazę dla następnego planu, **bez naruszania niezatwierdzonych zmian w indeksie i katalogu roboczym**. Jeśli nowy plan wymaga zmiany bazy, zatwierdza się jego nowy snapshot; nie podmienia się po cichu rodzica starego manifestu.

Nie używać `--force` ani nie zastępować rodzica commita bez ponownej oceny drzewa — groziłoby to utratą cudzych zmian.

**Testy akceptacyjne:**
- dwie kolejne iteracje `direct` na tym samym repozytorium przechodzą bez force push, a drugi commit jest potomkiem pierwszego;
- jeśli remote zmieni się niezależnie po zatwierdzeniu manifestu, stary manifest nie zostaje opublikowany;
- niezatwierdzone pliki użytkownika pozostają nienaruszone.

**Decyzja: REQUIRED.**

---

## FIX-04 — SHA-256 i Git blob powstają z dwóch odczytów pliku

**Kategoria:** naruszenie inwariantu integralności (TOCTOU) · **Priorytet:** P1  
**Czy nowy zbędny wymóg? NIE.** Integralność snapshotu jest deklarowaną cechą istniejącej implementacji.

**Błędna kwestia — oryginalny kod:**

```python
content_bytes = abs_p.read_bytes()
digest = sha256_bytes(content_bytes)
blob_sha = run_cmd(
    ["git", "hash-object", "-w", "--", str(abs_p)],
    cwd=repo_root,
    env_extra=idx_env,
).stdout.strip()
```

Hash SHA-256 jest obliczany na podstawie pierwszego odczytu, natomiast `git hash-object` ponownie odczytuje ten sam plik z dysku. Jeśli plik zmieni się między odczytami, metadane manifestu mogą opisywać inną zawartość niż Git blob.

**Poprawiona wersja — minimalna korekta:**

```python
content_bytes = abs_p.read_bytes()
digest = sha256_bytes(content_bytes)

# Wywołanie Git musi otrzymać dokładnie ten sam bufor bajtów.
blob_sha = git_hash_object_from_stdin(
    content_bytes,
    env_extra=idx_env,
)  # git hash-object -w --stdin
```

`git_hash_object_from_stdin` należy zaimplementować przez wywołanie procesu przyjmujące **binarne** `input=content_bytes` i zwracające identyfikator Git blob. Nie wystarczy przekazać bajtów do istniejącego `run_cmd`, ponieważ w aktualnej implementacji subprocess działa w trybie tekstowym.

**Test akceptacyjny:** kontrolowana zmiana pliku w trakcie budowania snapshotu nie powoduje rozbieżności między `sha256` w manifeście a zawartością obiektu wskazanego przez `blob_sha`. Oba identyfikatory liczone są z tych samych bajtów (nie są oczywiście identycznymi hashami).

**Decyzja: REQUIRED.**

---

## FIX-05 — Podmiana zatwierdzonego celu PR na ponownie wykrywaną gałąź

**Kategoria:** niespójność kontraktu manifestu · **Priorytet:** P1 dla trybu `pr_merge`  
**Czy nowy zbędny wymóg? NIE.** To egzekwowanie już istniejącego pola `target_branch`, nie nowa funkcja.

**Błędna kwestia — oryginalny kod:**

```python
# Manifest zawiera:
"target_branch": target_branch

# Publikacja PR używa:
"gh", "pr", "create",
"--base", default_branch,
"--head", work_branch,
```

Źródłem prawdy podczas akceptacji jest `manifest["target_branch"]`, lecz komenda GitHub używa ponownie wykrytego `default_branch`.

**Poprawiona wersja — minimalna korekta:**

```python
target_branch = manifest["target_branch"]

# Zweryfikuj, czy zatwierdzona gałąź nadal istnieje
# i nadal jest dopuszczona przez politykę publikacji.

pr_cmd = [
    "gh", "pr", "create",
    "--base", target_branch,
    "--head", work_branch,
    "--title", artifacts["title"],
    "--body", artifacts["body"],
]
```

Przy błędnym lub niedostępnym celu zwrócić `BLOCKED`, a nie wybrać inną gałąź bez ponownej akceptacji.

**Test akceptacyjny:** przechwycona komenda `gh pr create` używa dokładnie `manifest["target_branch"]`; zmiana wykrywanej gałęzi domyślnej nie zmienia po cichu celu zatwierdzonego PR.

**Decyzja: REQUIRED dla obsługiwanego `pr_merge`.**

---

## Kryteria zakończenia audytu

1. Naprawiono pięć pozycji opisanych powyżej i istnieją przypisane im testy regresyjne.
2. Oryginalne pięć testów `test_regression_v1_v4.py` przechodzi bez modyfikowania testów w celu ukrycia błędów.
3. Zmiany nie naruszają dotychczasowych gwarancji: zatwierdzony snapshot, polityka, chronione ścieżki, niezależny indeks oraz nienaruszanie niezatwierdzonych plików.
4. **Jeżeli wydanie ma obsługiwać automatyczne PR/CI/merge**, przed dopuszczeniem tego trybu należy potwierdzić jego podstawową ścieżkę sukcesu oraz blokadę merge przy niespełnionych wymaganych kontrolach. To weryfikacja istniejącej funkcji, a nie żądanie rozbudowy produktu.
5. Brak otwartych defektów blokujących w uzgodnionym zakresie.

**Reguła stop:** po spełnieniu powyższych warunków decyzja dla uzgodnionego zakresu brzmi **PASS — NO FURTHER ACTION**. Nie wymaga się dalszej rozbudowy dla hipotetycznych ulepszeń.

### Decyzja końcowa

**CURRENT v5: NO-GO** — defekty potwierdzone.  
**PREVIOUS AUDIT: PARTIALLY VALID** — defekty wykryte prawidłowo, część zaleceń nieproporcjonalna.  
**REMEDIATION: FIVE TARGETED FIXES** — bez przeprojektowania.  
**FUTURE ACCEPTANCE: CONDITIONAL PASS** — po spełnieniu kryteriów akceptacji.

### Materiały źródłowe

- `ai_delivery_orchestrator_v5_spec.md`: oryginalny kod `ship.py`, konfiguracja i testy regresyjne.
- `Wklejony tekst(8).txt`: meta-audyt i korekty rekomendacji.
- Ponowne wykonanie testów w izolowanych lokalnych repozytoriach Git; GitHub API/CI/CD nie były używane.

