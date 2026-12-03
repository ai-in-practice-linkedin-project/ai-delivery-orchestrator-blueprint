# SPECYFIKACJA ARCHITEKTURY REPOZYTORIÓW GITHUB, CI/CD ORAZ PROMPTS-AS-CODE v1.6

## 1. Cel, uczciwa inżynieria i spójność z kodem
Buduję portfolio inżynierskie na GitHubie pod kątem rekrutacji technicznej (role: **AI Architect / Solution Architect / AI Engineering Lead**). Moje projekty koncentrują się na systemach opartych o LLM (wieloetapowe potoki, maszyny stanów, walidacja kontraktów danych, ewaluacja), ale złożoność każdego repozytorium wynika z realnego problemu, a nie z narzuconego z góry szablonu.

Twarde zasady:
- **Uruchamialność i czytelność w 2 minuty:** repozytorium ma być zrozumiałe i uruchamialne bez zgadywania — działający kod, jasne przykłady i testy ważą więcej niż rozbudowana struktura katalogów.
- **Brak modnych etykiet na wyrost:** deterministyczna maszyna stanów czy sekwencja kroków z LLM nie jest nazywana „autonomicznym systemem agentowym”, jeśli nie działa w autonomicznej pętli decyzyjnej.
- **Spójność opisu z implementacją:** każdy opisany w `README.md` przepływ, mechanizm odporności (`failure mode`) i ograniczenie musi mieć odzwierciedlenie 1-do-1 w logice/obsłudze błędów w `src/` oraz w testach w `tests/` lub `evals/`.
- **Świadome kompromisy (`trade-offs`):** na rozmowie architektonicznej każdy wybór (np. własna maszyna stanów zamiast ciężkiego frameworka, krok deterministyczny zamiast kolejnego wywołania LLM, wyższa latencja `p95` w zamian za mniejszy odsetek ponowień) ma uzasadnienie w kosztach, latencji, przewidywalności lub utrzymaniu.

---

## 2. Profil na GitHubie, separacja kursów, licencje i dane
- **Profil `<username>/<username>`:** czytelny `README.md` (kompetencje, główne obszary, linki), przypięte (`Pin`) 4–6 najmocniejszych repozytoriów, archiwizacja (`Archive`) nieaktualnych eksperymentów.
- **Kursy i ćwiczenia:** osobne repozytoria lub wyizolowane moduły z własnymi środowiskami/zależnościami (`lockfile` / `venv`) oraz krótkim `README.md` (zakres + moje modyfikacje i wnioski).
- **Repozytoria projektowe:** nazwy w `kebab-case`, opis w `About`, `GitHub Topics`, licencja (`MIT` lub `Apache-2.0`) wyłącznie tam, gdzie posiadam pełne prawa autorskie.
- **Dane, licencje i poufność:** zakaz wrzucania cudzych materiałów chronionych prawem autorskim, danych klientów/użytkowników, fragmentów dawnych projektów firmowych, sekretów oraz surowych zrzutów rozmów zawierających dane wejściowe lub kontekst sesji.
- **Dane w `evals/`:** wyłącznie syntetyczne lub posiadające licencję dopuszczającą udostępnienie. Muszą obejmować zarówno przypadki standardowe (`normal`), jak i niejednoznaczne (`edge_ambiguous`) oraz celowe trudne warunki/awarie (`adversarial_failure`: ucięte odpowiedzi, błędne typy/formaty, błędy dostawcy), z podziałem na stały zestaw trudnych przypadków oraz przypadki dopisywane po realnych incydentach.

---

## 3. Rdzeń repozytorium i moduły warunkowe

Każde repozytorium składa się ze **stałego rdzenia** oraz **modułów warunkowych**, tworzonych wyłącznie wtedy, gdy wynikają z realnej funkcji projektu (bez pustych folderów):

```text
project-name/
├── .github/
│   └── workflows/
│       ├── ci.yml                # [Rdzeń] Szybka bramka deterministyczna (bez płatnych wywołań API)
│       └── evals.yml             # [Warunkowy] Kontrolowana kosztowo ewaluacja zachowania/jakości LLM
├── prompts/                      # [Warunkowy] Treści promptów/szablonów + frontmatter YAML
├── schemas/                      # [Warunkowy] Wersjonowane kontrakty danych (JSON Schema / Pydantic)
├── evals/                        # [Warunkowy] Przypadki testowe, kryteria oceny i raporty/metryki LLM
├── src/                          # [Rdzeń] Orkiestracja, stany, walidacja, parsery, błędy, logowanie
├── tests/                        # [Rdzeń] Deterministyczne testy jednostkowe i kontraktowe (bez API LLM)
├── docs/
│   └── adr/                      # [Warunkowy] Decyzje architektoniczne z realnym trade-offem
├── scripts/                      # [Warunkowy] Skrypty walidacji specyfikacji/kontraktów (np. validate_specs.py)
├── .env.example                  # [Warunkowy] Gdy aplikacja czyta zmienne środowiskowe (np. klucze API)
├── .gitignore                    # [Rdzeń] Wykluczenie sekretów, venv, cache, zrzutów i artefaktów
├── CHANGELOG.md                  # [Warunkowy] Od pierwszego wydania / tagów (v0.1.0 / v1.0.0)
└── README.md                     # [Rdzeń] Cel, przepływ (Mermaid), uruchomienie, failure modes, ograniczenia
```

### Granice katalogów i kontraktów
- **`prompts/` (jeden ujednolicony format):** każdy plik promptu/szablonu ma jeden spójny format (np. `.md` z blokiem frontmatter YAML `--- ... ---` albo para `prompt.md` + `meta.yaml`) — bez mieszania niekompatybilnych formatów bez parsera.
  - Wymagane pola metadanych: `id`, `version` (SemVer), `model_id` (przypięty snapshot/wersja), parametry wywołania (`temperature`, `max_tokens`, limity timeout/retry) oraz odwołania do `input_schema` i `output_schema` (wraz z ich wersją).
  - **Źródło prawdy i pierwszeństwo:** metadane promptu są źródłem prawdy dla parametrów i kontraktów danego promptu; kod w `src/` czyta je bez duplikowania, a ewentualne nadpisanie przez zmienne środowiskowe jest jawne i udokumentowane.
  - **Polityka rotacji `model_id`:** przypięty `model_id` zapewnia powtarzalność testów i ewaluacji; wycofanie lub zmiana modelu u dostawcy traktowana jest jak zmiana środowiska/kontraktu i wymaga przebiegu `evals.yml` oraz odnotowania w `CHANGELOG.md` / `ADR` (jeśli zmienia zachowanie).
- **`schemas/` i kompatybilność wersji:** wersjonowane definicje wejścia/wyjścia (JSON Schema / Pydantic). Zmiana kontraktu (`input_schema` / `output_schema`) lub treści/wersji promptu wymusza aktualizację powiązanych parserów/walidatorów w `src/`, testów w `tests/` oraz przypadków/metryk w `evals/`.
  - **Granica schemat vs semantyka (`schema-valid hallucination`):** walidacja schematu chroni przed błędnym typem, brakiem pola i awarią parsera, ale **nie** wykrywa halucynacji zgodnej ze schematem (np. zmyślonego faktu lub identyfikatora w poprawnym polu `str`). Ochrona semantyczna leży po stronie reguł/kryteriów w `evals/` oraz kroków weryfikacji/źródeł w `src/`.
- **`tests/`:** wyłącznie testy deterministyczne i bezkosztowe (logika w `src/`, obsługa `failure modes` na mockach/fixtures, walidacja schematów oraz testy szablonów/zmiennych promptów). Działają w środowisku odizolowanym od płatnych API i bez zależności od zewnętrznej sieci.
- **`evals/` i raportowanie metryk:** wyłącznie testy zachowania i jakości modelu LLM. Raport porównawczy przebiegów (z `run_id`, `timestamp`, `prompt_id@version`, `model_id`, `dataset_version`) obejmuje:
  - **Kontrakt i stabilność:** `schema_valid_rate`, `parse_error_rate` / `retry_rate`, `empty_or_truncated_rate`.
  - **Zachowanie i odporność (w podziale na `normal`, `edge_ambiguous`, `adversarial_failure`):** metryki zgodności z kryteriami/rubryką, przejść stanów oraz brak zakazanych wzorców/wycieków.
  - **Koszt i latencja:** `p50_latency_ms`, `p95_latency_ms`, `total_tokens`, `cost_per_case_usd`, `estimated_run_cost_usd` (z podziałem na wejście i wyjście).
- **`src/`:** orkiestracja, maszyna stanów, walidacja, parsery, obsługa błędów i spójne logowanie etapów/stanów z korelacją błędu (`run_id`, etap, wejście bez sekretów/danych wrażliwych, wersja promptu/schematu).
- **`docs/adr/`:** plik powstaje wyłącznie przy realnym wyborze architektonicznym z wyraźnym `trade-offem` i kosztem zmiany.
- **`README.md`:** cel i zakres, diagram przepływu (Mermaid), uruchomienie i testy, `Failure modes & resilience` (każdy punkt powiązany z obsługą w `src/` i testem w `tests/`/`evals/`) oraz `Trade-offs & limitations`.

---

## 4. Higiena promptów, proces pracy, wersjonowanie i `CHANGELOG.md`
1. **Czyszczenie artefaktów z czatu:** prompt z rozmowy traktuję jak szkic (`draft`) — usuwam śmieci kontekstowe, odwołania do wcześniejszych wiadomości, jednorazowe „protezy”, lokalne ścieżki i dane wrażliwe; wyodrębniam zmienne, przypinam `model_id`/parametry i wiążę ze schematami.
2. **Inicjalizacja i audyt przed publikacją:** repozytorium tworzę świadomie (`git`, `gh repo create`), domyślnie `private` podczas budowy, z ochroną `main` (`PR` + zielony `ci.yml`). Przed przełączeniem na `public` uruchamiam audyt gotowości (kompletność `README.md`, `failure modes`, testy, spójność promptów/schematów, pliki warunkowe `.env.example`/`CHANGELOG.md` tam gdzie potrzebne, brak sekretów i danych wrażliwych).
3. **Gałęzie, `SemVer` i `CHANGELOG.md`:**
   - Praca na gałęziach (`feat/...`, `fix/...`, `prompt/...`, `docs/...`), łączenie do `main` przez **Pull Request** (najlepiej `squash merge` z czystym opisem zmiany, z traktowaniem zmian kontraktów/zachowania wpływających na konsumentów jako świadomego podbicia wersji).
   - Konwencja commitów (*Conventional Commits*: `feat:`, `fix:`, `refactor:`, `prompt:`, `test:`, `docs:`, `ci:`).
   - Kolejność wydania: najpierw aktualizacja `CHANGELOG.md` (szkielet wygenerowany automatycznie z commitów/tagów + weryfikacja autora pod kątem intencji i `trade-offs`), commit, utworzenie tagu `SemVer` (`vX.Y.Z`) na tym commicie, a następnie workflow na tagu `v*` budujący `GitHub Release`.

---

## 5. Specyfikacja CI/CD w GitHub Actions

### `ci.yml` (szybka bramka deterministyczna, bez płatnych wywołań API)
- **Trigger:** `pull_request` oraz `push` do `main`, z `concurrency` anulującym poprzednie przebiegi na tej samej gałęzi.
- **Runner i uprawnienia:** `ubuntu-latest`, `permissions: contents: read`.
- **Izolacja środowiska testowego:** brak kluczy płatnych API w środowisku testowym, mocki/fixtures zamiast zewnętrznych wywołań sieciowych do API.
- **Kroki:**
  1. Checkout kodu + cache zależności (kluczowany hashem pliku zależności).
  2. Skanowanie sekretów (np. `gitleaks`) oraz kontrola `.gitignore` / zależności.
  3. Linter, formatowanie i typowanie (np. `ruff`, `mypy`) oraz walidacja kontraktów (`prompts/`, `schemas/`, powiązania z `src/`/`tests/`/`README.md`, np. `scripts/validate_specs.py`).
  4. `pytest` — testy jednostkowe, kontraktowe i szablony promptów w środowisku odizolowanym od płatnych API.

### `evals.yml` (kontrolowana kosztowo ewaluacja zachowania/jakości LLM)
- **Trigger:** ręczne uruchomienie `workflow_dispatch` (z wyborem trybu/zakresu, np. lekki/wybiórczy vs pełny) lub utworzenie tagu wydania (`v*`); **nie** uruchamiany automatycznie na każdym pushu ani na PR-ach z forków.
- **Bezpieczeństwo i brak klucza API:** klucz API z `GitHub Secrets`; przy braku klucza (np. PR z forka lub brak sekretu) job czytelnie pomija testy wymagające API (`skip`) zamiast kończyć się błędem autoryzacji lub wyciekiem.
- **Kontrola kosztów, cache i limity:**
  1. Cache wyników kluczowany hashem: treść promptu + `version` + przypięty `model_id` + parametry wywołania + wersja schematu + przypadek testowy — brak ponownego przepalania tokenów dla niezmienionych wejść i konfiguracji.
  2. Jawne limity: maksymalna liczba przypadków/zapytań, timeouty, brak niekontrolowanych pętli retry na błędach płatnego API.
  3. Raportowanie metryk (`schema_valid_rate`, `parse_error_rate` / `retry_rate`, `empty_or_truncated_rate`, wyniki po kategoriach przypadków, `p50`/`p95`, tokeny i koszt) oraz `model_id` bez maskowania błędów.