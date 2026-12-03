# SPECYFIKACJA ARCHITEKTURY REPOZYTORIÓW GITHUB, CI/CD ORAZ PROMPTS-AS-CODE v1.8

## 0. Zakres, status i konwencje
- **Status i data:** wersja robocza do wdrożenia, stan na 21.11.2026.
- **Zakres:** repozytoria projektowe w portfolio na GitHubie (repozytorium profilowe oraz kursy/ćwiczenia stosują wersję okrojoną opisaną w sekcji 2 i 3).
- **Słownik normatywny (wg RFC 2119):** słowa **MUSI**, **POWINIEN** i **MOŻE** oznaczają odpowiednio wymóg bezwzględny, silną rekomendację (odstępstwo wymaga uzasadnienia) oraz opcję.
- **Polityka językowa:** dokumentacja w repozytoriach (`README.md`, `docs/`, `CHANGELOG.md`), commity oraz tytuły i opisy Pull Requestów (PR) są po angielsku (stałe nagłówki w `README.md`: `Failure modes & resilience`, `Trade-offs & limitations`). Sama specyfikacja jest po polsku; po pierwszym użyciu „kompromisy (`trade-offs`)” stosowana jest konsekwentnie forma `trade-offs`.
- **Stos technologiczny:** specyfikacja zakłada Python (wersja przypięta w `pyproject.toml` i w CI); dla innych stosów należy zastosować odpowiednie narzędzia ekosystemowe.
- **Historia zmian:** `v1.8` — dodano sekcję 0, zdefiniowano zależności modułów warunkowych (tabela w §3), wprowadzono `release-please.yml` i kontrakt wejściowy `CHANGE.md`, rozdzielono testy fault injection od `evals/` (`adversarial`), ujednolicono reguły `SemVer` (repo/prompt/schemat), doprecyzowano znaczniki `FM-XX` i metryki oraz utwardzono `ci.yml` i `evals.yml`.

---

## 1. Cel, uczciwa inżynieria i spójność z kodem
Buduję portfolio inżynierskie na GitHubie pod kątem rekrutacji technicznej (role: **AI Architect / Solution Architect / AI Engineering Lead**). Moje projekty koncentrują się na systemach opartych o LLM (wieloetapowe potoki, maszyny stanów, walidacja kontraktów danych, ewaluacja), ale złożoność każdego repozytorium wynika z realnego problemu, a nie z narzuconego z góry szablonu.

Twarde zasady:
- **Uruchamialność i czytelność w 2 minuty:** repozytorium **MUSI** być zrozumiałe i uruchamialne bez zgadywania — działający kod, jasne przykłady i testy ważą więcej niż rozbudowana struktura katalogów. Projekt wywołujący LLM **MUSI** posiadać tryb offline/mock na fixtures (demo uruchamialne bez klucza API).
- **Brak przeinżynierowania (`anti-overengineering`):** najpierw działa logika problemu, kontrakty i realne wyniki ewaluacji; automatyzacja wokół repozytorium ma skracać pracę, a nie ją zastępować.
- **Brak modnych etykiet na wyrost:** deterministyczna maszyna stanów czy sekwencja kroków z LLM nie jest nazywana „autonomicznym systemem agentowym”, jeśli nie działa w autonomicznej pętli decyzyjnej.
- **Spójność opisu z implementacją (`FM-XX`):** każdy zidentyfikowany tryb awarii posiada unikalny identyfikator (`FM-01`, `FM-02`…) łączący sekcję `Failure modes & resilience` w `README.md`, obsługę błędu w `src/<pakiet>/` oraz przypadek w `tests/` (dla FM oznaczonych `eval-only` w `evals/`).
- **Świadome kompromisy (`trade-offs`):** na rozmowie architektonicznej każdy wybór (np. własna maszyna stanów zamiast ciężkiego frameworka, krok deterministyczny zamiast kolejnego wywołania LLM, wyższa latencja `p95` w zamian za mniejszy odsetek ponowień) ma uzasadnienie w kosztach, latencji, przewidywalności lub utrzymaniu.

---

## 2. Profil na GitHubie, separacja kursów, licencje i dane
- **Profil `<username>/<username>`:** czytelny `README.md` (kompetencje, główne obszary, linki), przypięte (`Pin`) 4–6 najmocniejszych repozytoriów, archiwizacja (`Archive`) nieaktualnych eksperymentów.
- **Kursy i ćwiczenia:** osobne repozytoria lub wyizolowane moduły z własnymi środowiskami/zależnościami (`lockfile` / `venv`) oraz krótkim `README.md` (zakres + moje modyfikacje i wnioski).
- **Repozytoria projektowe:** nazwy w `kebab-case`, opis w `About`, `GitHub Topics`, plik `LICENSE` (`MIT` lub `Apache-2.0`) wyłącznie tam, gdzie posiadam pełne prawa autorskie i repozytorium jest publiczne.
- **Dane, licencje i poufność:** zakaz wrzucania cudzych materiałów chronionych prawem autorskim, danych klientów/użytkowników, fragmentów dawnych projektów firmowych, sekretów oraz surowych zrzutów rozmów zawierających dane wejściowe lub kontekst sesji (dotyczy również opisów PR).
- **Dane w `evals/`:** wyłącznie syntetyczne lub posiadające licencję dopuszczającą udostępnienie. Zbiór **MUSI** być podzielony na część deweloperską (`dev`), zbiór odłożony (`held-out`) oraz zbiór regresyjny (`regression`, przypadki z realnych incydentów), aby nie dopasowywać promptów pod testy. Przypadki dzielą się na kategorie: `normal` (standardowe), `edge_ambiguous` (niejednoznaczne) oraz `adversarial` (próby prompt injection wg OWASP Top 10 for LLM Applications, wymuszenia zakazanych wzorców/wycieków oraz instrukcje sprzeczne z promptem systemowym).

---

## 3. Rdzeń repozytorium i moduły warunkowe

Każde repozytorium projektowe składa się ze **stałego rdzenia** oraz **modułów warunkowych**, tworzonych wyłącznie wtedy, gdy wynikają z realnej funkcji projektu (bez pustych folderów). Profil oraz repozytoria kursowe (sekcja 2) stosują wersję okrojoną: `README.md`, środowisko/zależności, `.gitignore` (oraz `LICENSE`, jeśli dotyczy).

```text
project-name/
├── .github/
│   ├── dependabot.yml            # [Rdzeń] Aktualizacje akcji GitHub (dla SHA w ci.yml)
│   └── workflows/
│       ├── ci.yml                # [Rdzeń] Szybka bramka deterministyczna (bez płatnych wywołań API)
│       ├── evals.yml             # [Warunkowy] Kontrolowana kosztowo ewaluacja zachowania/jakości LLM
│       └── release-please.yml    # [Warunkowy] Automatyczne Release PR, CHANGELOG, tag i GitHub Release
├── prompts/                      # [Warunkowy] Treści promptów/szablonów + frontmatter YAML
├── schemas/                      # [Warunkowy] Wersjonowane kontrakty danych (JSON Schema / Pydantic)
├── evals/                        # [Warunkowy] Przypadki testowe (manifest.yaml) i kryteria oceny LLM
├── src/
│   └── <pakiet>/                 # [Rdzeń] Orkiestracja, stany, walidacja, parsery, błędy (FM-XX), logowanie
├── tests/                        # [Rdzeń] Deterministyczne testy jednostkowe, kontraktowe i fault injection
├── examples/                     # [Warunkowy] Przykłady uruchomienia (lub pełny przykład wejście→wyjście w README)
├── docs/
│   └── adr/                      # [Warunkowy] Decyzje architektoniczne z realnym trade-offem
├── scripts/                      # [Warunkowy] Skrypty walidacji specyfikacji/kontraktów (validate_specs.py)
├── pyproject.toml                # [Rdzeń] Deklaracja projektu, zależności i konfiguracja narzędzi
├── uv.lock                       # [Rdzeń] Lockfile zależności (lub poetry.lock / requirements.lock)
├── release-please-config.json    # [Warunkowy] Konfiguracja release-please
├── .release-please-manifest.json # [Warunkowy] Manifest wersji dla release-please
├── .env.example                  # [Warunkowy] Gdy aplikacja czyta zmienne środowiskowe (np. klucze API)
├── .gitignore                    # [Rdzeń] Wykluczenie sekretów, venv, cache, zrzutów, CHANGE.md i artefaktów
├── CHANGELOG.md                  # [Warunkowy] Generowany przez release-please od pierwszego wydania
├── LICENSE                       # [Warunkowy] Licencja projektu publicznego (MIT / Apache-2.0)
└── README.md                     # [Rdzeń] Cel, przepływ (Mermaid), uruchomienie, Failure modes, Trade-offs
```

### Kiedy tworzyć moduł warunkowy

| Moduł | Warunek utworzenia | Zależności |
| :--- | :--- | :--- |
| `.github/dependabot.yml` | Obowiązkowy w rdzeniu projektu (przypinanie akcji do pełnego SHA jest obowiązkowe) | Brak |
| `prompts/` | Repo wywołuje LLM wersjonowanymi szablonami | Wymaga `schemas/` |
| `schemas/` | Istnieją prompty lub jawne kontrakty danych | Brak |
| `evals/` | Zachowanie LLM jest przedmiotem projektu | Wymaga `dataset_version` w `evals/manifest.yaml` oraz podziału na `dev`, `held-out` i `regression` |
| `evals.yml` | Istnieje `evals/` oraz sekret klucza API | Wymaga `evals/`; w fazie prywatnej na GitHub Free sekret API jest sekretem repozytorium (zabezpieczeniem jest limit wydatków po stronie dostawcy), a Environment `evals` ograniczony do `main` obowiązuje po przełączeniu na `public` lub na planie Pro/Team |
| `release-please.yml` (+ pliki konfiguracyjne) | Od pierwszego wydania projektu | Wymaga sekretu `RELEASE_PLEASE_TOKEN` i tytułów PR wg konwencji |
| `CHANGELOG.md` | Od pierwszego wydania projektu | Generowany przez `release-please` |
| `docs/adr/` | Wybór ma realny trade-off i istotny koszt zmiany | Brak |
| `scripts/validate_specs.py` | `README.md` zawiera ≥ 1 `FM-XX` lub istnieje `prompts/` albo `schemas/` | Brak |
| `examples/` | Brak pełnego przykładu wejście→wyjście w `README.md` | Brak |
| `.env.example` | Aplikacja odczytuje zmienne środowiskowe | Brak |
| `LICENSE` | Autor posiada pełne prawa autorskie i repo jest `public` | Zgodność z sekcją 2 |

### Granice katalogów, kontrakty i bezpieczeństwo LLM
- **`.gitignore`:** wyklucza sekrety, środowiska wirtualne, cache, zrzuty, artefakty oraz lokalny plik roboczy `CHANGE.md`.
- **`prompts/` (jeden format na repozytorium):** wszystkie prompty w repozytorium **MUSZĄ** mieć jeden wybrany format (`.md` z blokiem frontmatter YAML `--- ... ---` ALBO para `prompt.md` + `meta.yaml`).
  - Wymagane pola metadanych: `id`, `version` (SemVer), `provider`, `model_id` (datowany snapshot, jeśli dostawca go udostępnia; jeśli dostawca oferuje wyłącznie alias, należy odnotować to w `Trade-offs & limitations` w `README.md` oraz zapisywać w raporcie model faktycznie zwrócony przez API), limity timeout/retry oraz referencje do `input_schema` i `output_schema` (wraz z wersją). Parametry `temperature`, `top_p`, `seed` są opcjonalne (tylko gdy model je wspiera); brak wartości oznacza jawnie ustawienie domyślne dostawcy (*provider default*).
  - **Źródło prawdy i pierwszeństwo:** metadane promptu są źródłem prawdy dla parametrów i kontraktów danego promptu; kod w `src/<pakiet>/` czyta je bez duplikowania. Nadpisanie `model_id` zmienną środowiskową **MOŻE** być stosowane wyłącznie lokalnie lub w `evals`, **MUSI** trafiać do raportu ewaluacji i wchodzi do klucza cache.
  - **Polityka rotacji `model_id` i `judge_model_id`:** przypięte identyfikatory modeli zapewniają powtarzalność testów i ewaluacji; wycofanie lub zmiana modelu (zarówno głównego, jak i modelu-sędziego) traktowana jest jak zmiana środowiska/kontraktu i wymaga przebiegu `evals.yml` oraz odnotowania w Release PR / `ADR` (jeśli zmienia zachowanie).
- **`schemas/` i reguły SemVer (repozytorium / prompt / schemat):**
  - **Prompt:** `MAJOR` = zmiana `input_schema`/`output_schema` lub niekompatybilna zmiana semantyki wyjścia; `MINOR` = zmiana treści wpływająca na zachowanie (wymaga przebiegu `evals.yml`); `PATCH` = korekta redakcyjna bez wpływu na zachowanie.
  - **Powiązanie z wersją repozytorium:** wzrost `MAJOR` promptu lub schematu wymusza podbicie `MAJOR` repozytorium (w serii `0.x`: `MINOR`) i wymaga `!` w tytule PR. Mapowanie na tytuł PR: `MAJOR` → `!`; `MINOR` → `feat(prompt):`; `PATCH` → `fix(prompt):` lub `refactor(prompt):`.
  - **Granica schemat vs semantyka (`schema-valid hallucination`):** walidacja schematu chroni przed błędnym typem, brakiem pola i awarią parsera, ale nie wykrywa halucynacji zgodnej ze schematem. Zadaniem `evals/` jest pomiar i wykrywanie regresji (uruchamiane ręcznie lub przed wydaniem), natomiast ochronę w czasie wykonania (runtime) **MUSZĄ** zapewniać deterministyczne kroki weryfikacji/źródeł w `src/<pakiet>/`.
  - **Niezaufane wyjście modelu:** każde wyjście LLM **MUSI** być traktowane jako niezaufane wejście i przejść walidację przed użyciem w logice, przed wywołaniem narzędzia lub przed renderowaniem.
- **`tests/`:** wyłącznie testy deterministyczne i bezkosztowe działające bez dostępu do sieci (wymuszone narzędziowo, np. `pytest-socket`). Obejmują logikę w `src/<pakiet>/`, walidację schematów/szablonów oraz testy **fault injection** na mockach/fixtures (ucięte odpowiedzi, błędne typy/formaty, błędy dostawcy `429`/`5xx`/timeout).
- **`evals/` i raportowanie metryk:** w repozytorium przechowywane są przypadki testowe (z `dataset_version` w `evals/manifest.yaml`, podzielone na `dev`, `held-out` i `regression`) oraz kryteria/skrypty oceny. Surowe raporty (identyfikowane przez `eval_run_id`, `timestamp`, `prompt_id@version`, `model_id`, `dataset_version`, `pricing_version`) publikowane są jako **GitHub Actions Artifacts** (retencja 30–90 dni), a kluczowe wyniki porównawcze wpisywane są do Release PR / `README.md`. Metryki raportu:
  - **Kontrakt i stabilność:** `schema_valid_rate`, `parse_error_rate`, `retry_rate`, `empty_or_truncated_rate`.
  - **Zachowanie i odporność (w podziale na `normal`, `edge_ambiguous`, `adversarial`):** `n_cases`, `n_repeats` (gdy temperatura > 0), metryki zgodności z kryteriami/rubryką, poprawność przejść stanów, brak wycieków oraz przedziały ufności tam, gdzie ma to uzasadnienie statystyczne.
  - **Koszt, cache i latencja:** `cache_hit_rate`, `p50_latency_ms`, `max_latency_ms` oraz `p95_latency_ms` (raportowane wyłącznie przy minimum 20 wywołaniach live na kategorię; poniżej tego progu raportowane są tylko `p50` i `max`), `total_tokens`, `cost_per_case_usd`, `estimated_run_cost_usd` (szacunek przed uruchomieniem do kontroli budżetu) oraz `run_cost_usd` (koszt rzeczywisty). Latencja, tokeny i koszt liczone są **wyłącznie** z wywołań live (z pominięciem trafień cache).
- **`src/<pakiet>/`:** orkiestracja, maszyna stanów, walidacja, parsery, obsługa błędów (`FM-XX`) i spójne logowanie etapów z korelacją błędu (`run_id` aplikacji, etap, wejście po redakcji sekretów i danych osobowych PII, wersja promptu/schematu).
- **Konwencja i pokrycie `FM-XX`:**
  - Znaczniki dla walidatora: w `README.md` nagłówek `### FM-03 — <tytuł>`; w `src/<pakiet>/` komentarz lub docstring zawierający `FM-03` przy obsłudze błędu; w `tests/` dekorator `@pytest.mark.fm("FM-03")` lub nazwa funkcji `test_fm03_*`; w `evals/` pole `failure_mode: FM-03`.
  - Reguła pokrycia: każdy `FM-XX` **MUSI** występować co najmniej raz w `README.md`, `src/<pakiet>/` oraz `tests/` (bez osieroconych identyfikatorów; raz nadane ID nigdy nie jest reużywane). Wyjątek stanowi przypadek czysto behawioralny oznaczony `eval-only` w `evals/` oraz w `README.md` (z uzasadnieniem oraz jawną adnotacją, że bramka `ci.yml` go nie chroni) — taki `FM-XX` jest zwolniony z wymogu pokrycia w `tests/` i **MUSI** mieć pokrycie w `evals/`.
- **`README.md`:** cel i zakres, diagram przepływu (Mermaid), uruchomienie i testy (w tym tryb offline/mock), kompletny przykład wejście→wyjście (jeśli brak `examples/`), sekcja `Failure modes & resilience` oraz `Trade-offs & limitations` (zawierająca m.in. opis ryzyka rotacji tokenu PAT dla `release-please`).

---

## 4. Higiena promptów, proces pracy i automatyczne wydania

1. **Czyszczenie artefaktów z czatu:** prompt z rozmowy traktuję jak szkic (`draft`) — usuwam śmieci kontekstowe, odwołania do wcześniejszych wiadomości, jednorazowe „protezy”, lokalne ścieżki i dane wrażliwe; wyodrębniam zmienne, przypinam `provider`/`model_id` i wiążę ze schematami.
2. **Inicjalizacja, ochrona gałęzi i audyt przed publikacją:**
   - Repozytorium inicjalizuję jako `private` podczas budowy. Na koncie GitHub Free ochrona gałęzi i rulesets nie działają w repozytoriach prywatnych, dlatego w fazie budowy stosuję dyscyplinę pracy na gałęziach i PR, a wymuszenie przez ruleset (`Pull Request` + wymagany check `ci.yml`) włączam natychmiast po przełączeniu repozytorium na `public` (lub od razu na planie Pro/Team).
   - Przed przełączeniem na `public` wykonuję audyt gotowości: skan sekretów po całej historii Gita (`gitleaks` z pełną historią commitów), przegląd historii commitów oraz opisów PR pod kątem szkiców promptów, zrzutów rozmów, lokalnych ścieżek i danych wrażliwych (w razie skażenia historii: publikacja ze świeżego repozytorium lub po squashu), weryfikacja logów i artefaktów GitHub Actions z okresu prywatnego oraz sprawdzenie kompletności `README.md`, mapowania `FM-XX`, testów i modułów warunkowych.
3. **Kontrakt opisu zmiany (`CHANGE.md`) i konwencja commitów:**
   - Przygotowując zmianę (np. w sesji z LLM), generowany jest lokalny plik roboczy `CHANGE.md`, który **nie jest commitowany** do repozytorium. Służy on jako niezależne od narzędzia (skrypt, `gh pr create`, agent) wejście do utworzenia gałęzi `<typ>/<opis>`, commita oraz Pull Requesta:

```markdown
---
type: feat            # feat | fix | refactor | perf | test | docs | ci | build | chore | revert
scope: prompt         # opcjonalny: prompt, schema, pipeline…
breaking: false
summary: add retry budget to extraction step   # tytuł PR, tryb rozkazujący, do ok. 72 znaków
---
## What and why
…
## Trade-offs
…
## Evaluation
eval_run_id: <id> | n/a
```

   - Tytuł PR przyjmuje format `<type>(<scope>)!: <summary>` (`!` wyłącznie gdy `breaking: true`), a treść PR pochodzi z sekcji pod frontmatterem (`What and why`, `Trade-offs`, `Evaluation`).
   - Dozwolone typy *Conventional Commits*: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `ci`, `build`, `chore`, `revert` (zmiany promptów i schematów oznaczane są zakresem, np. `feat(prompt):`, `fix(schema):`).
   - Przy łączeniu przez `squash merge` tytuł PR staje się komunikatem commita na `main` i jest podstawą wyliczania wersji przez `release-please` (`feat` → `MINOR`, `fix` → `PATCH`, `!` / `BREAKING CHANGE:` → `MAJOR`). Zachowanie pozostałych typów (w tym `docs`) określa jawna konfiguracja `changelog-sections` w `release-please-config.json`.
4. **Sekwencja wydania (`release-please`):**
   1. Zmiany trafiają na `main` przez PR zgodny z `CHANGE.md`.
   2. Przed scaleniem Release PR autor **POWINIEN** uruchomić `evals.yml` przez `workflow_dispatch` z `release_candidate=true` na bieżącym SHA `main`, jeśli od ostatniego przebiegu zmieniły się `prompts/`, `schemas/`, `evals/` lub `model_id`. Uzyskany `eval_run_id` i kluczowe metryki autor dopisuje do wpisu w Release PR.
   3. Workflow `release-please.yml` utrzymuje Release PR na podstawie tytułów PR na `main` i aktualizuje w nim `CHANGELOG.md` oraz wersję projektu.
   4. Autor weryfikuje Release PR (intencja, `trade-offs`, wyniki ewaluacji) i scala go **ręcznie** (`auto-merge` jest zabroniony). Scalenie Release PR tworzy tag `vX.Y.Z` oraz `GitHub Release` (SHA ewaluacji i SHA tagu mogą różnić się wyłącznie commitem wydania aktualizującym `CHANGELOG.md`/wersję).
5. **Checklista odbioru po pierwszym wdrożeniu `release-please`:**
   1. PR z tytułem `feat(...)` tworzy Release PR ze zmianą wersji oraz wpisem w `CHANGELOG.md`.
   2. PR z tytułem `docs:` jest sprawdzany pod kątem tego, czy tworzy Release PR, a reguła w specyfikacji ma odpowiadać zaobserwowanemu zachowaniu.
   3. CI uruchamia się na Release PR (co potwierdza działanie tokenu `RELEASE_PLEASE_TOKEN`).

---

## 5. Specyfikacja CI/CD w GitHub Actions

### `ci.yml` (szybka bramka deterministyczna, bez płatnych wywołań API)
- **Trigger:** `pull_request` (typy `opened`, `edited`, `synchronize`, `reopened` — aby walidować również edycję tytułu/opisu PR) oraz `push` do `main`.
- **Sterowanie i środowisko:** `concurrency` z `cancel-in-progress: ${{ github.event_name == 'pull_request' }}` (nie anuluje przebiegów na `main`); runner `ubuntu-24.04`, jawny `timeout-minutes` dla jobów, przypięta wersja Pythona, `permissions: contents: read`, `persist-credentials: false` przy checkout oraz akcje zewnętrzne przypięte do pełnego SHA.
- **Kroki:**
  1. Checkout kodu (`persist-credentials: false`) + cache zależności (kluczowany hashem `pyproject.toml` / lockfile).
  2. Skanowanie sekretów binarium CLI `gitleaks` (bez wymogu licencji; licencja dotyczy wyłącznie akcji `gitleaks-action` w kontach organizacji) oraz kontrola `.gitignore`.
  3. Audyt bezpieczeństwa i spójności zależności (`pip-audit` oraz weryfikacja spójności lockfile z `pyproject.toml`).
  4. Linter, formatowanie i typowanie (`ruff`, `mypy`).
  5. Walidacja metadanych PR — wyłącznie dla zdarzenia `pull_request` walidowany jest tytuł i opis PR (zgodne ze schematem `CHANGE.md`: tytuł zgodny z konwencją oraz obecność sekcji `What and why`, `Trade-offs`, `Evaluation`) — oraz warunkowa walidacja kontraktów przez `scripts/validate_specs.py` (uruchamiana wyłącznie dla istniejących katalogów/plików — weryfikuje `prompts/`, `schemas/`, mapowanie `FM-XX` oraz wymóg `!` w tytule PR przy wzroście `MAJOR` w `prompts/` lub `schemas/`).
  6. `pytest` z twardą blokadą sieci (np. `pytest-socket`) i brakiem kluczy płatnych API — testy jednostkowe, kontraktowe, szablony promptów oraz testy fault injection na mockach/fixtures.

### `evals.yml` (kontrolowana kosztowo ewaluacja zachowania/jakości LLM)
- **Trigger:** wyłącznie ręczne uruchomienie `workflow_dispatch` z parametrami wejściowymi `scope` (`smoke` / `full`) oraz `release_candidate` (`true` / `false`). Brak wyzwalaczy na PR oraz kategoryczny zakaz używania `pull_request_target`.
- **Uprawnienia, sekrety i tryb bezpieczny:** `permissions: contents: read`; `concurrency` bez anulowania (kolejkowanie przebiegów, aby uniknąć równoległego naliczania kosztów); `timeout-minutes`; sekret klucza API zmapowany na zmienną środowiskową joba i sprawdzany warunkiem na `env` (w fazie prywatnej na GitHub Free sekret jest przechowywany jako sekret repozytorium przy zabezpieczeniu limitem wydatków po stronie dostawcy, natomiast GitHub Environment `evals` ograniczony do `main` obowiązuje po przełączeniu na `public` lub na planie Pro/Team).
  - Przy braku sekretu przy `release_candidate=false`: kroki wywołujące API są pomijane, a workflow zapisuje jawne ostrzeżenie `::warning::` oraz informację w GitHub Actions Summary, że **ewaluacja NIE została wykonana**.
  - Przy braku sekretu przy `release_candidate=true`: workflow kończy się błędem (`fail-closed`).
- **Kontrola kosztów, cache i raportowanie:**
  1. Cache odpowiedzi modelu (klucz: treść promptu + `version` + `model_id` + parametry + wersja schematu + hash wejścia przypadku) oraz osobny cache werdyktów sędziego (klucz: hash odpowiedzi + hash rubryki + `judge_model_id`). Cache służy wyłącznie jako optymalizacja iteracji w krótkim oknie prac (wpisy wygasają po 7 dniach nieużywania i mają zasięg per ref).
  2. Twarde bezpieczniki budżetowe: limity `max_cases` oraz `max_cost_usd` (porównywane z `estimated_run_cost_usd` przed startem oraz w trakcie wykonania), timeouty, brak niekontrolowanych pętli retry oraz limit wydatków ustawiony po stronie dostawcy API.
  3. Publikacja raportu z metrykami i identyfikatorami zdefiniowanymi w sekcji 3 jako **GitHub Actions Artifact** bez maskowania błędów.

### `release-please.yml` (automatyzacja wydań na `main`)
- **Trigger:** `push` do gałęzi `main`.
- **Uprawnienia i token:** uprawnienia `contents: write`, `issues: write`, `pull-requests: write` (zgodnie z dokumentacją `release-please-action`, z uwzględnieniem ewentualnej opcji zezwalającej Actions na tworzenie PR w ustawieniach repozytorium), odseparowane od `ci.yml` i `evals.yml`. Akcja zasilana tokenem fine-grained PAT w sekrecie `RELEASE_PLEASE_TOKEN` (alternatywnie krótkotrwałym tokenem GitHub App), ponieważ zasoby tworzone przez domyślny `GITHUB_TOKEN` (Release PR, tag) nie uruchamiają kolejnych workflowów CI.
- **Konfiguracja i sterowanie:** konfiguracja w `release-please-config.json` (`release-type: python`, `bump-minor-pre-major: true` dla realizacji reguły `0.x` oraz jawne mapowanie `changelog-sections` z widocznymi `feat`, `fix`, `perf`, `revert` i ukrytymi `docs`, `refactor`, `test`, `build`, `ci`, `chore`) oraz `.release-please-manifest.json`; obowiązuje statyczne pole `version` w `pyproject.toml` (wersja dynamiczna z VCS lub narzędzia budującego jest poza zakresem `v1.8`). `auto-merge` jest zabroniony — decyzję o scaleniu i publikacji wydania podejmuje ręcznie autor.