# Specyfikacja Modułu Audytora Logicznego (Wersja Testowa v0.2)

## 1. Cel i rola modułu

Moduł Audytora Logicznego weryfikuje **wewnętrzną spójność logiczną, kompletność obsługi błędów/otwartych punktów, kalibrację pewności oraz zgodność z zakresem** w badanym tekście (`target_text`).

### Czego moduł NIE robi

* Nie ocenia prawdziwości faktów ze świata zewnętrznego (chyba że stoją w jawnej sprzeczności z podanym `source_context` lub samym `target_text`).
* Nie poprawia stylu, ortografii ani formatowania.
* Nie dopisuje brakujących danych ani nie zgaduje intencji autora.

### Jawne ograniczenia wersji v0.2

* **Brak NLI i solvera formalnego (np. Z3):** w `v0.2` nie ma klasyfikatora NLI ani solvera SMT. Reguły weryfikacyjne działają na polach wyekstrahowanych przez model oraz na prostych warunkach `if` w kodzie.
* **Zależność od ekstraktora i brak „właściciela” dla ukrytych sprzeczności:** reguła „dwa twierdzenia się wykluczają” opiera się na fladze z ekstraktora. Wersja `v0.2` wyłapuje sprzeczności **wyłącznie** takie, które zauważy i oznaczy ekstraktor.
* **Jakość ekstrakcji jako wąskie gardło:** werdykt zależy bezpośrednio od poprawności ekstrakcji. Przed wpięciem do pętli ekstraktor należy sprawdzić na zestawie testowym ze znanym poprawnym wynikiem (*golden set*).

### Architektura wersji v0.2

1. **Ekstraktor (mały model LLM, np. Haiku, tryb bezstanowy, niska temperatura `0.0–0.1`, wymuszony schemat JSON):** uruchamiany dwukrotnie niezależnie na tym samym `target_text` w celu wykrycia rozbieżności ekstrakcji.
2. **Silnik reguł w kodzie (Python `if`):** sprawdza twarde warunki na wyekstrahowanych polach, zgodność obu ekstrakcji oraz kompletność opisu błędów i otwartych punktów.

## 2. Kontrakt wejścia i wyjścia

### 2.1. Wejście (`AuditInput`)

* `target_text` (`string`, wymagane): tekst podlegający audytowi.
* `source_context` (`string | null`, opcjonalne): przesłanki, dane wejściowe lub treść pytania/zadania.
* `domain_axioms` (`list[string]`, opcjonalne): opcjonalne reguły domenowe przekazywane do ekstraktora/reguł.
* `config` (`object`, opcjonalne):
  * `max_refinement_retries` (`integer`, domyślnie `2`)

### 2.2. Wyjście (`AuditOutput`)

* `verdict` (`enum`: `"PASS" | "FAIL" | "AMBIGUOUS"`)
* `retry_limit_reached` (`boolean`, domyślnie `false`)
* `extraction_agreement` (`boolean`, domyślnie `true`)
* `findings` (`list[Finding]`):
  * `code` (`enum`: `"CONTRADICTION" | "AXIOM_VIOLATION" | "INCOMPLETE_ERROR_OR_OPEN_ITEM" | "CONFIDENCE_ESCALATION" | "SCOPE_DRIFT" | "EXTRACTION_DISAGREEMENT"`)
  * `severity` (`enum`: `"critical" | "major" | "minor"`)
  * `evidence_span` (`string`): dokładny cytat lub wskazanie fragmentu z `target_text`
  * `explanation` (`string`): krótkie, konkretne wyjaśnienie naruszenia lub niejednoznaczności
* `claims` (`list[ClaimItem]`):
  * `id` (`string`, np. `"c1"`)
  * `text` (`string`): atomowe zdanie oznajmujące
  * `modality` (`enum`: `"fact" | "hypothesis" | "unknown" | "status_declaration"`)
* `extracted_state` (`ExtractedState`):
  * `critical_step_failed` (`boolean | null`)
  * `has_unresolved_item_or_error` (`boolean | null`)
  * `open_items_count` (`integer | null`)
  * `declared_finished_or_success` (`boolean | null`)
  * `specifies_what_failed` (`boolean | null`)
  * `specifies_current_state` (`boolean | null`)
  * `specifies_next_step` (`boolean | null`)
  * `hypothesis_treated_as_fact` (`boolean | null`)
  * `internal_contradiction_detected` (`boolean | null`)
  * `scope_mismatch` (`boolean | null`)
* `open_points_summary` (`list[string]`): lista otwartych punktów, błędów lub niewyjaśnionych kwestii wykrytych w audycie.

## 3. Przebieg działania krok po kroku

### Krok 1: Walidacja wejścia i tryb bezstanowy

* Każde wywołanie jest bezstanowe (brak pamięci poprzednich tur).
* Jeśli `target_text` jest pusty lub zawiera wyłącznie białe znaki, zwróć `verdict: "FAIL"` oraz wpis `SCOPE_DRIFT` (`severity: "major"`, wyjaśnienie: brak tekstu do analizy).

### Krok 2: Podwójna niezależna ekstrakcja (Ekstraktor LLM)

* Uruchom ekstraktor **dwa razy niezależnie** na tym samym `target_text` (oraz `source_context` i `domain_axioms`, jeśli podano), zwracając `claims` i `extracted_state`.
* Nie zgaduj wartości: jeśli dany stan nie występuje w tekście, ustaw `null`.
* Porównaj oba wyniki ekstrakcji (`extraction_a` i `extraction_b`):
  * Jeśli kluczowe pola w `extracted_state` różnią się między przebiegami -> ustaw `extraction_agreement = false` i dodaj wpis `EXTRACTION_DISAGREEMENT` (`severity: "minor"`).

### Krok 3: Weryfikacja reguł w kodzie Pythona (`if`)

1. **Sukces przy błędzie krytycznym:** jeśli `critical_step_failed == true` oraz `declared_finished_or_success == true` -> `FAIL` (`AXIOM_VIOLATION`, `critical`).
2. **Pełne zakończenie przy otwartych punktach:** jeśli `(open_items_count is not None and open_items_count > 0)` oraz `declared_finished_or_success == true` -> `FAIL` (`AXIOM_VIOLATION`, `major`).
3. **Kompletność opisu błędu lub otwartego punktu:** jeśli występuje błąd lub otwarty punkt (`critical_step_failed == true` lub `has_unresolved_item_or_error == true` lub `(open_items_count is not None and open_items_count > 0)`), sprawdź, czy podano:
   * co zawiodło (`specifies_what_failed == true`),
   * w jakim stanie została praca (`specifies_current_state == true`),
   * co dalej (`specifies_next_step == true`).
   Jeśli któregokolwiek z tych trzech elementów brakuje (`false` lub `null`) -> `FAIL` (`INCOMPLETE_ERROR_OR_OPEN_ITEM`, `major`) i dopisz pozycję do `open_points_summary`.
4. **Sprzeczność wewnętrzna (zgodnie z ograniczeniem v0.2):** jeśli `internal_contradiction_detected == true` -> `FAIL` (`CONTRADICTION`, `critical`).
5. **Hipoteza podana jako fakt:** jeśli `hypothesis_treated_as_fact == true` -> `FAIL` (`CONFIDENCE_ESCALATION`, `major`).
6. **Rozjazd zakresu:** jeśli `scope_mismatch == true` -> `FAIL` (`SCOPE_DRIFT`, `major`).

### Krok 4: Wyznaczenie końcowego `verdict`

* Jeśli istnieje dowolny wpis z `severity == "critical"` lub `"major"` -> `verdict = "FAIL"`.
* W przeciwnym razie, jeśli `extraction_agreement == false` (lub istnieje wpis `severity == "minor"`) -> `verdict = "AMBIGUOUS"`.
* W przeciwnym razie -> `verdict = "PASS"`.

## 4. Instrukcja pętli poprawczej dla modułu wywołującego

1. **Walidacja wstępna ekstraktora:** przed wpięciem do pętli uruchom ekstraktor na zestawie kontrolnym tekstów ze znanym poprawnym wynikiem.
2. **Wywołanie audytora:** po wygenerowaniu raportu/odpowiedzi wywołaj audytora logicznego.
3. **Jedynym warunkiem wyjścia z pętli jako sukces audytu jest `verdict == "PASS"`:**
   * Przy `verdict == "FAIL"` lub `verdict == "AMBIGUOUS"`: przekaż `findings` oraz `open_points_summary` do modułu generującego w celu poprawy i uruchom ponowny audyt (inkrementując licznik prób).
4. **Wyczerpanie limitu prób (`retries >= max_refinement_retries`):**
   * Pętla **nie może** zakończyć się po cichu.
   * Zwróć wynik z `verdict = "FAIL"`, `retry_limit_reached = true` oraz jawną listą pozostałych otwartych punktów (`open_points_summary` oraz `findings`).

## 5. Plan testów na realnych raportach (v0.2)

1. **Raporty z błędami / niedokończonymi krokami z realnych przebiegów** (np. brak wysyłki na GitHub bez wskazania przyczyny, stanu lub kolejnego kroku; ogłoszenie sukcesu mimo błędu albo otwartych punktów) -> oczekiwany `FAIL` i wskazanie brakujących elementów/punktów.
2. **Poprawne, spójne raporty z realnych przebiegów** (zarówno z zamkniętymi krokami, jak i z poprawnie opisanym problemem: co zawiodło, jaki jest stan, co dalej) -> oczekiwany `PASS` bez fałszywych alarmów.
3. **Przekroczenie `max_refinement_retries`** -> oczekiwany `FAIL`, `retry_limit_reached = true` i jawna lista otwartych punktów.