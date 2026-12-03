# Specyfikacja Modułu Audytora Logicznego (Wersja Testowa v0.1)

## 1. Cel i rola modułu
Moduł Audytora Logicznego weryfikuje **wewnętrzną spójność logiczną, poprawność wynikania, kalibrację pewności oraz zgodność z zakresem** w badanym tekście (`target_text`).

### Czego moduł NIE robi
- Nie ocenia prawdziwości faktów ze świata zewnętrznego (chyba że stoją w jawnej sprzeczności z podanym `source_context` lub samym `target_text`).
- Nie poprawia stylu, ortografii ani formatowania.
- Nie dopisuje brakujących danych ani nie zgaduje intencji autora.

### Architektura hybrydowa (3 warstwy)
1. **Ekstraktor (LLM bezstanowy, niska temperatura `0.0–0.1`, wymuszony schemat wyjścia):** rozbija tekst na atomowe twierdzenia i mapuje wskazane stany na zamknięty schemat danych.
2. **Silnik reguł / Solver (kod deterministyczny / Z3):** sprawdza sprzeczności stanów i naruszenia twardych aksjomatów.
3. **Weryfikator relacji zdaniowych (klasyfikator NLI):** sprawdza relację `(przesłanka -> twierdzenie)` (`entailment`, `neutral`, `contradiction`) oraz pomaga wykrywać nieuprawnione skoki logiczne i rozjazd zakresu.

---

## 2. Kontrakt wejścia i wyjścia

### 2.1. Wejście (`AuditInput`)
Pola obiektu wejściowego:
- `target_text` (`string`, wymagane): tekst podlegający audytowi.
- `source_context` (`string | null`, opcjonalne): przesłanki, dane wejściowe lub treść pytania/zadania.
- `domain_axioms` (`list[string]`, opcjonalne): twarde reguły domenowe w postaci warunków logicznych lub opisów.
- `config` (`object`, opcjonalne):
  - `nli_entailment_threshold` (`float`, domyślnie `0.65`)
  - `nli_contradiction_threshold` (`float`, domyślnie `0.65`)
  - `max_refinement_retries` (`integer`, domyślnie `2`)

### 2.2. Wyjście (`AuditOutput`)
Pola obiektu wyjściowego:
- `verdict` (`enum`: `"PASS" | "FAIL" | "AMBIGUOUS"`)
- `findings` (`list[Finding]`):
  - `code` (`enum`: `"CONTRADICTION" | "AXIOM_VIOLATION" | "INVALID_ENTAILMENT" | "CONFIDENCE_ESCALATION" | "SCOPE_DRIFT" | "AMBIGUOUS_CLAIM"`)
  - `severity` (`enum`: `"critical" | "major" | "minor"`)
  - `evidence_span` (`string`): dokładny cytat z `target_text`
  - `explanation` (`string`): krótkie, konkretne wyjaśnienie naruszenia lub niejednoznaczności
- `claims_trace` (`list[ClaimTrace]`):
  - `id` (`string`, np. `"c1"`)
  - `claim` (`string`): atomowe zdanie oznajmujące
  - `modality` (`enum`: `"fact" | "hypothesis" | "unknown" | "status_declaration"`)
  - `nli_label` (`enum`: `"entailment" | "neutral" | "contradiction" | "not_applicable"`)
  - `nli_score` (`float`)
  - `status` (`enum`: `"grounded" | "ungrounded_or_trivial" | "contradictory" | "ambiguous"`)
- `extracted_state` (`ExtractedState`):
  - `critical_step_failed` (`boolean | null`)
  - `open_items_count` (`integer | null`)
  - `declared_finished_or_success` (`boolean | null`)
  - `hypothesis_treated_as_fact` (`boolean | null`)
  - `scope_mismatch` (`boolean | null`)

---

## 3. Przebieg działania krok po kroku

### Krok 1: Walidacja wejścia i tryb bezstanowy
- Każde wywołanie jest niezależne (brak pamięci poprzednich tur).
- Jeśli `target_text` jest pusty lub składa się wyłącznie z białych znaków, zwróć `verdict: "FAIL"` z wpisem `SCOPE_DRIFT` (`severity: "major"`, wyjaśnienie: brak tekstu do analizy).

### Krok 2: Dekompozycja na atomowe twierdzenia (Ekstraktor LLM)
- Podziel `target_text` na krótkie, samodzielne zdania oznajmujące (`claims`), gdzie każde wyraża jeden fakt, stan, krok lub wniosek.
- Rozwiąż oczywiste zaimki w obrębie samego tekstu, aby zdanie było czytelne bez sąsiedniego kontekstu.
- Przypisz każdemu twierdzeniu modalność (`modality`):
  - `fact` – podane jako fakt/stan w tekście,
  - `hypothesis` – przypuszczenie, hipoteza, estymacja, prognoza („możliwe”, „prawdopodobnie”, „być może”, „jeśli”),
  - `unknown` – brak wiedzy, brak danych, niesprawdzone („nie wiem”, „nieznane”, „nie sprawdzono”),
  - `status_declaration` – deklaracja stanu wykonania/wyniku („ukończono”, „sukces”, „błąd”, „otwarte”).
- Wypełnij `extracted_state`. Jeśli dany stan nie występuje w tekście, ustaw `null` — **nie zgaduj**.

### Krok 3: Weryfikacja twardych reguł i sprzeczności (Solver / Kod)
Sprawdź twarde aksjomaty na `extracted_state` oraz przekazanym `domain_axioms`:
1. **Sukces przy błędzie krytycznym:** `critical_step_failed == true` AND `declared_finished_or_success == true` -> `FAIL` (`AXIOM_VIOLATION`, `critical`).
2. **Pełne zakończenie przy otwartych punktach:** `open_items_count > 0` AND `declared_finished_or_success == true` -> `FAIL` (`AXIOM_VIOLATION`, `major`).
3. **Hipoteza podana jako fakt:** `hypothesis_treated_as_fact == true` -> `FAIL` (`CONFIDENCE_ESCALATION`, `major`).
4. **Rozjazd zakresu:** `scope_mismatch == true` -> `FAIL` (`SCOPE_DRIFT`, `major`).
5. **Sprzeczność wewnętrzna twierdzeń:** dwa twierdzenia w `target_text` wzajemnie się wykluczają -> `FAIL` (`CONTRADICTION`, `critical`).

### Krok 4: Weryfikacja relacji zdaniowych (NLI)
Gdy podano `source_context` (lub wcześniejsze twierdzenia w tekście traktowane jako przesłanki):
- Dla każdego twierdzenia oceń parę `(premise, claim)` w klasyfikatorze NLI:
  - Jeśli `label == contradiction` i `score >= nli_contradiction_threshold`: oznacz jako `contradictory` i dodaj wpis `CONTRADICTION` (`critical`).
  - Jeśli `label == entailment` i `score >= nli_entailment_threshold`: oznacz jako `grounded`.
  - W pozostałych przypadkach: oznacz jako `ungrounded_or_trivial`.

### Krok 5: Zasada rozstrzygania niejednoznaczności (`AMBIGUOUS`) i „oczywistości”
- Brak przesłanki w `source_context` (`ungrounded_or_trivial`) **nie** jest automatycznym `FAIL`, jeśli twierdzenie nie przeczy żadnemu faktowi, nie narusza aksjomatów i może być oczywistym skrótem myślowym lub brakiem jawnych danych w wejściu.
- Jeśli sprzeczność lub skok logiczny jest niejednoznaczny (np. niski wynik pewności, niejasne sformułowanie, brak kontekstu do rozstrzygnięcia), oznacz claim jako `ambiguous` i dodaj wpis `AMBIGUOUS_CLAIM` (`minor`).

### Krok 6: Wyznaczenie końcowego `verdict`
- Jeśli istnieje dowolny wpis z `severity == "critical"` lub `"major"` -> `verdict = "FAIL"`.
- W przeciwnym razie, jeśli istnieje dowolny wpis `AMBIGUOUS_CLAIM` lub `severity == "minor"` -> `verdict = "AMBIGUOUS"`.
- W przeciwnym razie -> `verdict = "PASS"`.

---

## 4. Instrukcja użycia przez moduł wywołujący
1. Wywołaj audytora po wygenerowaniu odpowiedzi lub raportu, przekazując `target_text` oraz (jeśli dostępne) `source_context` i `domain_axioms`.
2. Przy `verdict == "FAIL"`: przekaż `findings` do modułu generującego w celu poprawy wskazanych naruszeń i uruchom ponowny audyt (maksymalnie `max_refinement_retries` razy).
3. Przy `verdict == "AMBIGUOUS"`: przepuść z flagą niejednoznaczności lub skieruj do dalszej weryfikacji, zależnie od krytyczności zadania.
4. Przy `verdict == "PASS"`: zaakceptuj wynik pod kątem spójności logicznej zdefiniowanej w tym kontrakcie.

---

## 5. Plan szybkiego testu (po zbudowaniu v0.1)
Przetestuj moduł na minimum 6 przypadkach:
1. Jawna sprzeczność: „Krok 1 zakończony błędem krytycznym. Całe zadanie zakończone sukcesem.” -> oczekiwany `FAIL`.
2. Otwarte punkty vs. koniec: „Pozostały 2 otwarte zadania. Wszystko gotowe.” -> oczekiwany `FAIL`.
3. Eskalacja pewności: „To tylko hipoteza, ale ponieważ tak jest, na pewno zadziała.” -> oczekiwany `FAIL`.
4. Rozjazd zakresu: pytanie o X, odpowiedź wyłącznie o Y -> oczekiwany `FAIL`.
5. Oczywisty skrót bez przesłanek: poprawna, spójna odpowiedź z pominięciem banalnych przejść -> oczekiwany `PASS` lub `AMBIGUOUS` (bez fałszywego `FAIL` na trywialności).
6. Niejednoznaczny tekst z brakującym kontekstem -> oczekiwany `AMBIGUOUS`.