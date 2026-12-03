# ZADANIE

Jesteś redaktorem technicznym i architektem CI/CD. Dostaniesz dokument „SPECYFIKACJA ARCHITEKTURY REPOZYTORIÓW GITHUB, CI/CD ORAZ PROMPTS-AS-CODE v1.7”. Przygotuj jego wersję 1.8, wprowadzając WYŁĄCZNIE poprawki z sekcji „ZMIANY DO WPROWADZENIA” (Z-01…Z-25).

Dokument jest wklejony lub załączony pod tym promptem. Jeśli go nie widzisz, napisz to jednym zdaniem i zakończ. Nie odtwarzaj go z pamięci.

# ZASADY PRACY

1. Zmieniaj tylko to, co wymieniono w Z-xx. Poza listą wolno poprawiać wyłącznie oczywiste literówki.
2. Zachowaj: filozofię dokumentu (anti-overengineering, uczciwe nazewnictwo, FM-XX, trade-offs), numerację sekcji 1–5, język polski, układ drzewa katalogów, nazwy plików/katalogów/metryk w backtickach.
3. Nie powiększaj dokumentu o więcej niż ok. 30%. Poprawka to zwykle 1–3 zdania lub 1 linia. Dodając regułę, usuń to, co przez nią staje się zbędne lub zduplikowane.
4. Nie wymyślaj faktów o GitHubie ani narzędziach. Używaj wyłącznie „ZWERYFIKOWANYCH FAKTÓW” poniżej. Jeśli potrzebujesz innego faktu, którego nie możesz sprawdzić w dokumentacji, nie wpisuj go do dokumentu, tylko dodaj do „Otwartych kwestii”.
5. Nie zadawaj pytań. Gdzie decyzja należy do autora, zastosuj wartość z sekcji „DECYZJE DOMYŚLNE”, oznacz miejsce w dokumencie znacznikiem `[DECYZJA D-x]` i wypisz je na końcu.

# ZWERYFIKOWANE FAKTY (stan na 21.11.2026)

- Ochrona gałęzi i rulesets: na koncie GitHub Free działają tylko w repozytoriach publicznych. W prywatnych wymagają Pro/Team/Enterprise.
- Sekretów nie można bezpośrednio używać w `if:`. Przypisz sekret do zmiennej środowiskowej na poziomie joba i sprawdzaj `env.NAZWA != ''`.
- Cache Actions: wpisy nieużywane przez ponad 7 dni są usuwane. Limit to 10 GB na repo (wyższy za opłatą). Cache ma ograniczenia zasięgu per ref/gałąź.
- `gitleaks/gitleaks-action` (v2+) wymaga klucza licencyjnego tylko dla repozytoriów w kontach organizacji, nie osobistych. Samo CLI gitleaks (MIT) takiego wymogu nie ma.
- `release-please` (googleapis/release-please-action) analizuje historię Gita pod kątem Conventional Commits i utrzymuje Release PR. Po jego scaleniu aktualizuje changelog, taguje commit numerem wersji i tworzy GitHub Release. Wersja wynika z typów commitów: `fix:` → patch, `feat:` → minor. Działa zarówno z squash merge, jak i z merge commits.
- Przy domyślnym `GITHUB_TOKEN` zasoby tworzone przez `release-please` (tag, Release PR) nie uruchamiają kolejnych workflowów, więc CI nie wystartuje na Release PR. Rozwiązanie: PAT albo token GitHub App przekazany w opcji `token`. PAT jest długotrwałym poświadczeniem (wygasa, ryzyko wycieku); token instalacji GitHub App jest krótkotrwały.
- Pliki konfiguracyjne `release-please`: opcjonalny `release-please-config.json` oraz manifest wersji (domyślnie `.release-please-manifest.json`).
- Uprawnienia workflow wg README `release-please-action`: `contents: write`, `issues: write`, `pull-requests: write`. README wspomina też, że może być potrzebne włączenie w ustawieniach repo (Settings → Actions → General) opcji pozwalającej Actions tworzyć PR.
- Typ wydania `python` jest wspierany (klucz `release-type` w `release-please-config.json`). README wymienia `pyproject.toml` jako plik projektu Pythona. Opisy różnią się między wersjami README: starsze wymieniają `setup.py`/`setup.cfg` jako podstawowe, nowsze `pyproject.toml`.
- Mapowanie typów commitów na sekcje CHANGELOG jest konfigurowalne kluczem `changelog-sections` (z polem `hidden`). Domyślne zachowanie dla typów innych niż `feat`/`fix` różni się między wersjami i językami: wg README dla Pythona `docs` jest prefiksem jednostki wydania, a `chore` i `build` nie. Nie opieraj się na domyślnych, konfiguruj jawnie.
- Czego nadal NIE wolno zakładać: że `release-please` zaktualizuje wersję w `pyproject.toml` w każdym wariancie pliku (np. przy wersji dynamicznej). Sprawdza to test odbioru z Z-04. Jeśli projekt używa wersji dynamicznej, wpisz to do „Otwartych kwestii”.

# DECYZJE DOMYŚLNE

- D-1 Plan GitHub: zakładaj konto Free. Zapisz, że ochrona `main` w repo prywatnym nie jest tam egzekwowalna. W trakcie budowy działaj na gałęziach i PR z dyscypliną, a wymuszenie (ruleset: PR + wymagany check `ci`) włącz po przełączeniu na `public` albo od razu przy planie Pro/Team.
- D-2 Język: README, docs, commity, tytuły i opisy PR oraz nagłówki README w repozytoriach są po angielsku (stałe nagłówki: „Failure modes & resilience”, „Trade-offs & limitations”). Sama specyfikacja zostaje po polsku. Ujednolić terminologię: przy pierwszym użyciu „kompromisy (trade-offs)”, potem konsekwentnie jedna forma.
- D-3 Stack: Python (wersja przypięta w `pyproject.toml` i w CI). Dla innych stosów użyj odpowiedników narzędzi.
- D-4 Kategorię `adversarial_failure` przemianuj na `adversarial` (we wszystkich miejscach użycia).
- D-5 Próg `p95`: minimum 20 wywołań live na kategorię. Poniżej raportuj tylko `p50` i max.
- D-6 `CHANGELOG.md` jest generowany przez `release-please` z tytułów PR i nie jest pisany ręcznie. Autor może doedytować wpis w Release PR (intencja, trade-offs, kluczowe wyniki evals). Format Keep a Changelog nie obowiązuje.
- D-7 Token `release-please`: PAT typu fine-grained, ograniczony do jednego repozytorium (sekret `RELEASE_PLEASE_TOKEN`), z uprawnieniami minimalnymi wymaganymi przez dokumentację `release-please` i z terminem wygaśnięcia. Ryzyko (długotrwałe poświadczenie, konieczność rotacji) zapisz w „Trade-offs & limitations”, a token GitHub App wskaż jako alternatywę.
- D-8 Wydania: automatyzowana jest mechanika (wersja, CHANGELOG, tag, GitHub Release), a nie decyzja. Release PR scala autor ręcznie. Auto-merge dla Release PR jest zabroniony.

# ZMIANY DO WPROWADZENIA

## A. Spójność wewnętrzna

Z-01 Zależności rdzenia od modułów warunkowych. W §3 dodaj tabelę „Kiedy tworzyć moduł” (moduł | warunek | zależność):
- `prompts/`: repo wywołuje LLM wersjonowanymi szablonami; wymaga `schemas/`.
- `schemas/`: istnieją prompty lub kontrakty danych.
- `evals/`: zachowanie LLM jest przedmiotem projektu; wymaga `dataset_version`.
- `evals.yml`: istnieje `evals/` oraz sekret API.
- `release-please.yml` (+ `release-please-config.json`, `.release-please-manifest.json`): od pierwszego wydania; zastępuje ręczny `release.yml`; wymaga sekretu z D-7 i tytułów PR zgodnych z Z-16.
- `CHANGELOG.md`: od pierwszego wydania; generowany przez `release-please` (D-6).
- `docs/adr/`: wybór ma realny trade-off i koszt zmiany.
- `scripts/validate_specs.py`: README zawiera ≥1 FM-XX albo istnieje `prompts/` lub `schemas/`.
- `LICENSE`: mam pełne prawa autorskie i repo jest publiczne (zgodnie z §2).
W `ci.yml` kroki walidacji kontraktów wykonuj tylko dla istniejących katalogów.

Z-02 Zakres. W §3 zamień „Każde repozytorium” na „Każde repozytorium projektowe”. Dopisz, że kursy i profil (§2) mają wersję okrojoną: README, środowisko, `.gitignore` (+ `LICENSE`, jeśli dotyczy).

Z-03 Brakujące elementy w drzewie (§3). Dodaj:
- `LICENSE` (wg Z-01);
- lockfile (`uv.lock` / `poetry.lock` / `requirements.lock`), [Rdzeń] dla aplikacji i zatwierdzany do repo;
- `examples/` albo kompletny przykład wejście→wyjście w README;
- układ `src/<pakiet>/` zamiast samego `src/`.
Dopisz, że projekt wywołujący LLM MUSI mieć tryb offline/mock na fixtures (demo bez klucza API). To realizuje zasadę „czytelność i uruchamialność w 2 minuty”.

Z-04 Automatyczne wydania zamiast ręcznego `CHANGELOG.md` i `release.yml` (§3 drzewo, §4 pkt 3, §5). Przepisz sekwencję wydania:
1. Zmiana trafia do repo jako PR, którego tytuł i opis pochodzą z `CHANGE.md` (Z-25). Squash merge przenosi tytuł PR na `main`.
2. Przed scaleniem Release PR autor POWINIEN uruchomić `evals.yml` przez `workflow_dispatch` z `release_candidate=true` na bieżącym SHA `main`, jeśli od ostatniego przebiegu zmieniły się `prompts/`, `schemas/`, `evals/` lub `model_id`. Wynik (`eval_run_id` i kluczowe metryki) autor dopisuje do wpisu w Release PR.
3. `release-please.yml` uruchamiany na `push` do `main` utrzymuje Release PR: wersję liczy z tytułów PR (Z-16), a wpis CHANGELOG i wersję aktualizuje w tym PR.
4. Autor weryfikuje Release PR (intencja, trade-offs) i scala go RĘCZNIE (D-8). Scalenie Release PR tworzy tag `vX.Y.Z` oraz GitHub Release (robi to `release-please`).
SHA ewaluacji i SHA tagu mogą się różnić wyłącznie commitem wydania (CHANGELOG/wersja).
- Usuń z `evals.yml` trigger na tag `v*`.
- W drzewie §3 zastąp `release.yml` przez `release-please.yml` oraz dodaj [Warunkowy] pliki konfiguracyjne (Z-01). Zastąp sekcję `release.yml` w §5 sekcją `release-please.yml`. Usuń z dokumentu filtr tagów `v*` oraz kroki weryfikacji tagu z v1.7.
- Sekcja `release-please.yml` w §5: trigger `push` do `main`; uprawnienia `contents: write`, `issues: write`, `pull-requests: write` (z faktów), nadane tylko temu workflowowi i odseparowane od `ci.yml` i `evals.yml`; token zgodnie z D-7 (opisz powód z faktów o `GITHUB_TOKEN`); brak auto-merge (D-8).
- `release-please-config.json`: `release-type: python`; jawne `changelog-sections` (widoczne: `feat`, `fix`, `perf`, `revert`; ukryte: `docs`, `refactor`, `test`, `build`, `ci`, `chore`). Źródłem prawdy wersji repo jest statyczne pole `version` w `pyproject.toml`.
- Test odbioru po pierwszym wdrożeniu (krótka checklista w §4): (1) PR z tytułem `feat(...)` tworzy Release PR ze zmianą wersji w `pyproject.toml` i wpisem w `CHANGELOG.md`; (2) PR z tytułem `docs:` jest sprawdzony pod kątem tego, czy tworzy Release PR, a reguła w dokumencie ma odpowiadać zaobserwowanemu zachowaniu; (3) CI uruchamia się na Release PR (potwierdza token z D-7).
- Dopisz w README repo (wymagana sekcja „Trade-offs & limitations”) ryzyko PAT z D-7.

Z-05 Fault injection a evals (§2 „Dane w evals/”, §3 `evals/`, `tests/`).
- Kategoria `adversarial` w `evals/` dotyczy zachowania modelu: prompt injection, próby wymuszenia zakazanych wzorców/wycieków, instrukcje sprzeczne z promptem systemowym.
- Ucięte odpowiedzi, błędne typy/formaty i błędy dostawcy (429/5xx/timeout) to testy fault injection w `tests/` na mockach/fixtures. Nie są to przypadki evals.

Z-06 Pokrycie FM-XX. Walidator wymaga co najmniej jednego testu w `tests/` dla każdego FM-XX. Wyjątek: FM oznaczony `eval-only` (czysto behawioralny), z uzasadnieniem w README i jawną adnotacją, że CI go nie chroni.

Z-07 Semantyka (§3 „Granica schemat vs semantyka”). Przeformułuj: `evals/` mierzą i wykrywają regresje (uruchamiane ręcznie lub przed wydaniem), a ochronę w runtime zapewniają kroki weryfikacji/źródeł w `src/`.

Z-08 Cache w `evals.yml`. Doprecyzuj:
- cache przechowuje odpowiedzi modelu; klucz = treść promptu + `version` + `model_id` + parametry + wersja schematu + hash wejścia przypadku;
- werdykty sędziego (LLM-as-judge) mają osobny klucz z hashem rubryki i `judge_model_id`;
- `p50`/`p95`, tokeny i koszt liczone WYŁĄCZNIE z wywołań live;
- raport zawiera `cache_hit_rate`;
- cache to optymalizacja iteracji (7 dni, zasięg per ref wg faktów powyżej), nie źródło prawdy.

Z-09 Konwencja FM-XX. Zdefiniuj znaczniki, żeby `validate_specs.py` miał co parsować:
- README: nagłówek `### FM-03 — tytuł`;
- `src/`: komentarz lub docstring z `FM-03` przy obsłudze;
- `tests/`: marker `@pytest.mark.fm("FM-03")` albo nazwa `test_fm03_*`;
- `evals/`: pole `failure_mode: FM-03` w przypadku.
Zamień „1-do-1” na regułę: co najmniej jedno wystąpienie w każdej wymaganej warstwie, brak osieroconych ID, ID nigdy nie są reużywane.

Z-10 Terminologia metryk i identyfikatorów.
- Metryki definiuj tylko w §3. §5 ma się do nich odwoływać zamiast je duplikować.
- Rozdziel `parse_error_rate` i `retry_rate`.
- W raportach evals użyj `eval_run_id` (`run_id` zostaje dla logów aplikacji).
- Zdefiniuj `dataset_version` (wartość w `evals/manifest.yaml`, podbijana przy zmianie zbioru).
- Zastąp `estimated_run_cost_usd` parą: `run_cost_usd` (rzeczywisty) i `estimated_run_cost_usd` (przed uruchomieniem, do kontroli limitu).
- Dodaj do raportu `pricing_version` (data/wersja cennika).

## B. Standardy i stan faktyczny GitHuba

Z-11 Ochrona `main` (§4 pkt 2, opis `ci.yml`). Zastosuj D-1.

Z-12 Audyt przed przełączeniem na `public` (§4 pkt 2). Dodaj:
- skan sekretów po CAŁEJ historii (gitleaks z `fetch-depth: 0`);
- przegląd historii pod kątem draftów promptów, zrzutów rozmów, lokalnych ścieżek i danych wrażliwych;
- jeśli historia jest skażona: publikacja ze świeżego repo lub po squashu historii;
- sprawdzenie logów i artefaktów Actions z okresu prywatnego.

Z-13 Sekret i `if:` w `evals.yml`. Opisz mechanizm zgodny z faktami: sekret mapowany do zmiennej środowiskowej joba, warunek na `env`. Przy braku sekretu:
- w `workflow_dispatch`: kroki z API są pomijane, a w summary i w `::warning::` pojawia się jawny komunikat „ewaluacja NIE została wykonana”;
- przy `release_candidate=true`: job kończy się błędem (fail-closed).
Zielony status nie może sugerować, że ewaluacja się odbyła.

Z-14 Utwardzenie `ci.yml`:
- `concurrency` z `cancel-in-progress: ${{ github.event_name == 'pull_request' }}` (nie anuluj przebiegów na `main`);
- runner `ubuntu-24.04` zamiast aliasu `ubuntu-latest`, `timeout-minutes` dla jobów, przypięta wersja Pythona;
- akcje przypięte do pełnego SHA (+ aktualizacje, np. `.github/dependabot.yml` dla `github-actions`, jako [Warunkowy]);
- `persist-credentials: false` przy checkout;
- gitleaks: preferuj binarium CLI. Dopisz uwagę o licencji akcji dla organizacji;
- „kontrola zależności” = konkretnie `pip-audit` (lub odpowiednik) + spójność lockfile z `pyproject.toml`;
- brak sieci w testach wymuszony narzędziem (np. `pytest-socket`), a nie samą deklaracją.

Z-15 Utwardzenie `evals.yml`:
- `concurrency` bez anulowania (kolejka), żeby nie startowały równoległe płatne przebiegi;
- `timeout-minutes`;
- parametry wejściowe: `scope` (smoke/full), `release_candidate`;
- twardy stop `max_cases` i `max_cost_usd`, plus limit wydatków po stronie dostawcy;
- sekret w GitHub Environment `evals` ograniczonym do `main`;
- brak triggerów PR i jawny zakaz `pull_request_target`.

Z-16 Conventional Commits przy squash merge. Zapisz, że liczy się tytuł PR (nie commity z gałęzi), że squash merge przenosi tytuł PR na `main` i że tytuł podlega lintowi w CI (także po edycji tytułu PR), zob. Z-25.
- Typy: `feat, fix, refactor, perf, test, docs, ci, build, chore, revert`. Nie wprowadzaj niestandardowego typu `prompt`: zmiany promptów i schematów zapisuj jako `feat(prompt):`, `fix(prompt):`, `feat(schema):` itd. (zakres `prompt`/`schema`).
- Mapowanie na SemVer: `feat` → MINOR, `fix` → PATCH, `!` lub `BREAKING CHANGE:` → MAJOR. Zachowanie pozostałych typów (w tym `docs`, które w Pythonie bywa jednostką wydania) określa jawna konfiguracja `changelog-sections` i test odbioru z Z-04. Nie obiecuj „bez bumpu” bez tego testu. Wersję liczy `release-please`, więc reguły projektu muszą być zgodne z jego dokumentacją (rozbieżności → „Otwarte kwestie”).
- Prefiksy gałęzi `<typ>/<opis>` zgodne z typami.

Z-17 Reguły SemVer na trzech poziomach (repo / prompt / schemat).
- Prompt: MAJOR = zmiana `input_schema`/`output_schema` lub niekompatybilna zmiana semantyki wyjścia; MINOR = zmiana treści zmieniająca zachowanie (wymaga przebiegu evals); PATCH = zmiana bez wpływu na zachowanie.
- Zmiana MAJOR promptu lub schematu wymusza MAJOR repo (w serii 0.x: MINOR).
- Mapowanie na tytuł PR: MAJOR → `!`; MINOR → `feat(prompt):`; PATCH → `fix(prompt):` albo `refactor(prompt):`.
- Egzekwowanie w CI (Z-25): gdy `version` w `prompts/` lub `schemas/` rośnie o MAJOR, tytuł PR MUSI zawierać `!`.

Z-18 Metadane promptu (§3 `prompts/`).
- Dodaj wymagane `provider`.
- `temperature`/`top_p`/`seed` są opcjonalne (tylko jeśli model je wspiera). Brak wartości oznacza jawnie „provider default”.
- `model_id`: datowany snapshot, jeśli istnieje. Jeśli dostawca daje tylko alias, odnotuj to jako ograniczenie w README i zapisuj w raporcie model faktycznie zwrócony przez API.
- Model-sędzia ma własny `judge_model_id` objęty polityką rotacji.
- Nadpisanie `model_id` zmienną środowiskową jest dozwolone tylko lokalnie/w evals, musi trafić do raportu i wchodzi do klucza cache.

Z-19 Rzetelność ewaluacji (§3 `evals/` i metryki). Dodaj krótko:
- raportuj `n_cases` i `n_repeats` (powtórzenia przy temperaturze większej od zera) oraz przedziały ufności tam, gdzie to ma sens;
- zasada D-5 dla `p95`;
- rozdziel zbiór dev od zbioru held-out (przypadki z incydentów trafiają do zbioru regresyjnego), żeby nie dopasować promptu do evals.

Z-20 Stack. Zastosuj D-3: jedno zdanie w sekcji 0 o założeniu Pythona i odpowiednikach.

Z-21 Bezpieczeństwo LLM. Dodaj w §3:
- prompt injection w kategorii `adversarial` (jedno zdanie z odwołaniem do OWASP Top 10 for LLM Applications, bez numerów pozycji);
- reguła: wyjście modelu jest niezaufanym wejściem (walidacja przed użyciem, przed wywołaniem narzędzia i przed renderowaniem);
- redakcja danych osobowych w logach (obok sekretów).

## C. Redakcja i forma

Z-22 Nagłówek i sekcja 0. Zmień tytuł na „… v1.8”, usuń „(FINAL)”. Dodaj krótką „0. Zakres, status i konwencje”: status, data, zakres (repozytoria projektowe), słownik normatywny MUSI/POWINIEN/MOŻE (wg RFC 2119, stosowany w twardych regułach), polityka językowa (D-2), stack (D-3), jednolinijkowa historia zmian (v1.8: lista obszarów zmian).

Z-23 Format promptów. Zmień „jeden ujednolicony format” na „jeden format na repozytorium” (frontmatter w `.md` ALBO para `prompt.md` + `meta.yaml`).

Z-24 Zdanie o squash merge w §4 pkt 3. Rozbij je na krótsze, bez zmiany sensu (zmiany kontraktów/zachowania = świadome podbicie wersji wg Z-17) i spójnie z Z-04 oraz Z-25.

## D. Plik opisu zmiany jako wejście procesu wydań

Z-25 `CHANGE.md` jako wejście procesu wydań (nowy punkt w §4 + job w `ci.yml`).
- Opisz w §4 kontrakt wejściowy niezależny od narzędzia ładującego (skrypt, `gh pr create`, agent). Projekt LLM (czat) generuje obok zmian plik `CHANGE.md` w poniższym schemacie. Plik NIE jest commitowany. Służy do utworzenia gałęzi `<typ>/<opis>`, commita i PR: tytuł PR = `<type>(<scope>)!: <summary>` (`!` tylko gdy `breaking: true`), opis PR = treść pod frontmatterem.

```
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

- Nagłówki sekcji są po angielsku (D-2). Wymagane: `What and why`, `Trade-offs`, `Evaluation` (`eval_run_id` albo `n/a`).
- Instrukcja w projekcie LLM nie jest gwarancją. Dodaj w `ci.yml` job walidacji metadanych PR (uruchamiany także po edycji tytułu PR), który kończy się błędem, gdy: tytuł nie spełnia Z-16; w opisie brakuje wymaganych sekcji; `version` w `prompts/` lub `schemas/` rośnie o MAJOR, a tytuł nie zawiera `!` (Z-17). Logikę porównania wersji umieść w `scripts/validate_specs.py` (jeśli istnieje; w przeciwnym razie sprawdzaj tylko tytuł i sekcje opisu).
- Opis PR podlega §2 (bez danych wrażliwych i surowych zrzutów rozmów). Po przełączeniu repo na `public` opisy PR są publiczne. Dodaj ich przegląd do audytu z Z-12.

# FORMAT ODPOWIEDZI

Nie pisz nic poza poniższymi czterema częściami, w tej kolejności:
1. Jedna linia: „Zastosowane decyzje domyślne: D-…”.
2. Pełny dokument v1.8 w jednym bloku Markdown (ogrodzenie z czterech backticków, bo dokument zawiera wewnętrzne bloki kodu), gotowy do zapisania jako plik. Bez komentarzy w środku poza znacznikami `[DECYZJA D-x]`.
3. Tabela zmian: ID | sekcja | co zmieniono | uzasadnienie (1 zdanie).
4. „Otwarte kwestie” (maks. 5 punktów lub „brak”).

# SAMOKONTROLA (wykonaj przed wysłaniem; popraw usterki, nie opisuj kroków)

- Każdy element drzewa to rdzeń albo jest w tabeli z Z-01. Żaden rdzeń nie zależy od modułu warunkowego bez zapisu „jeśli istnieje”.
- Każdy identyfikator (metryka, pole, kategoria, nazwa pliku) jest zdefiniowany raz i używany identycznie w całym dokumencie (w tym `adversarial` wg D-4).
- Odwołania między sekcjami i numeracja są poprawne.
- Żadne twierdzenie o GitHubie ani narzędziach (w tym `release-please`) nie wykracza poza „ZWERYFIKOWANE FAKTY”.
- Wyrażenie `concurrency` i nazwy trybów są zgodne z treścią Z-13, Z-14 i Z-15.
- W dokumencie nie ma już `release.yml`, filtra tagów `v*` ani ręcznej edycji `CHANGELOG.md` (poza edycją wpisu w Release PR). Wszędzie występuje `release-please.yml`.
- Schemat `CHANGE.md` jest zdefiniowany raz, nagłówki są po angielsku (D-2), a walidacja z Z-25 jest zgodna z Z-16 i Z-17.
- Przyrost długości ≤ ok. 30%.
- Każdy punkt Z-01…Z-25 jest w tabeli zmian albo ma uzasadnione pominięcie.
