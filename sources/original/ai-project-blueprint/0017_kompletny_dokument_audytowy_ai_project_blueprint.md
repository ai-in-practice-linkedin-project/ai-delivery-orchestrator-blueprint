# Kompletny Dokument Audytowy: `ai-project-blueprint` (v4 — Windows & CI/CD Ready)

## 1. Cel projektu i zakres
Repozytorium **`ai-project-blueprint`** pełni podwójną rolę:
1. **Wzorzec (szablon) produkcyjny pod projekty AI/LLM:** Eliminuje konieczność budowania od zera struktury katalogów, walidacji kontraktów danych oraz bramek jakości i bezpieczeństwa dla kolejnych eksperymentów i aplikacji (następca i zamknięcie prototypu `ai-in-practice` v0.1).
2. **Automat wdrożeniowy (*end-to-end bootstrap* pod Windows):** Zawiera skrypty (`bootstrap.ps1` oraz `scripts/bootstrap_project.py`), które jednym wywołaniem tworzą nowy projekt na bazie szablonu, uruchamiają lokalne bramki weryfikacyjne, inicjalizują repozytorium Git, zakładają repozytorium na GitHubie (lub podpinają wskazany `remote`) oraz wypychają kod na gałąź `main`, wyzwalając zdalny pipeline CI/CD w GitHub Actions.

---

## 2. Architektura i stos technologiczny (uzasadnienie inżynieryjne)

Zamiast budować i utrzymywać własny, niestandardowy silnik reguł (*custom enforcer*), projekt opiera się na sprawdzonych standardach ekosystemu Pythona (PEP 518 / PEP 621), w których każde narzędzie ma wąską, nienakładającą się odpowiedzialność:

| Narzędzie / Warstwa | Lokalizacja w projekcie | Rola i jaki błąd wyłapuje |
| :--- | :--- | :--- |
| **`src/`-layout** | `src/ai_project_blueprint/` | Standard *Python Packaging Authority (PyPA)*. Wymusza testowanie zainstalowanego pakietu zamiast przypadkowych importów z katalogu roboczego. |
| **`pyproject.toml`** | Katalog główny | Jedno źródło prawdy (*Single Source of Truth*): metadane paczki, zależności produkcyjne/deweloperskie oraz konfiguracja `ruff`, `mypy` i `pytest` w jednym pliku. |
| **`uv`** | Lokalnie (Windows) oraz `.github/workflows/ci.yml` | Deterministyczne rozwiązywanie zależności i błyskawiczne tworzenie środowiska wirtualnego (zastępuje `pip`, `venv` i `pip-tools`). |
| **`gitleaks`** | `.github/workflows/ci.yml` | Skaner bezpieczeństwa historii Git i plików roboczych. Natychmiast blokuje pipeline w przypadku wykrycia wycieku kluczy API, tokenów lub haseł. |
| **`ruff`** | `pyproject.toml` (`[tool.ruff]`) | Linter i formater (PEP 8, sortowanie importów, `bugbear`, `pyupgrade`). Zastępuje jednocześnie `flake8`, `isort` i `black`. |
| **`mypy --strict`** | `pyproject.toml` (`[tool.mypy]`) | Statyczna kontrola typów w `src/`. Wyłapuje niezgodności typów (np. przekazanie `None` lub niezweryfikowanego `str` zamiast oczekiwanego modelu) przed uruchomieniem kodu. |
| **`Pydantic` (v2)** | `src/ai_project_blueprint/schemas.py` | Twarda walidacja kontraktów danych wejścia (`AnalysisRequest`) i wyjścia (`AnalysisResponse`) w trakcie działania programu (*runtime*). Odrzuca niepoprawne odpowiedzi LLM (`ValidationError`). |
| **`OfflineMockClient`** | `src/ai_project_blueprint/client.py` | Deterministyczny adapter wykonawczy czytający statyczną odpowiedź z `tests/fixtures/sample_response.json`. Gwarantuje testy CI bez kluczy API i bez kosztów tokenów. |
| **`pytest`** | `tests/` (`test_schemas.py`, `test_client.py`) | Uruchamia testy kontraktów danych, testy przepływu klienta offline oraz weryfikację obecności wymaganych plików bazowych repozytorium. |
| **`bootstrap.ps1` + `bootstrap_project.py`** | Katalog główny oraz `scripts/` | Lokalny automat generujący nowy projekt, podmieniający nazwy pakietów, odpalający lokalne testy i wypychający kod na GitHuba. |

---

## 3. Pełna struktura katalogów i rola plików

```text
ai-project-blueprint/
├── .github/
│   ├── workflows/
│   │   └── ci.yml                                  # Zdalny pipeline CI (gitleaks -> ruff -> mypy -> pytest)
│   └── PULL_REQUEST_TEMPLATE.md                    # Lista kontrolna przeglądu kodu i kontraktów dla PR
├── docs/
│   └── adr/
│       └── 0001-standard-tooling-and-offline-ci.md # Architecture Decision Record (zapis decyzji)
├── evals/
│   ├── README.md                                   # Przewodnik po przyszłych ewaluacjach semantycznych LLM
│   └── dataset.example.jsonl                       # Przykładowy szkielet zbioru danych ewaluacyjnych
├── scripts/
│   ├── bootstrap_project.py                        # Generator projektów, runner lokalnych testów i pusher Git/GitHub
│   └── run_mock_demo.py                            # Skrypt demonstracyjny uruchamiający pipeline w trybie offline
├── src/
│   └── ai_project_blueprint/
│       ├── providers/
│       │   └── __init__.py                         # Punkt rozszerzeń pod przyszłych dostawców API (OpenAI, Anthropic)
│       ├── __init__.py                             # Metadane i wersja pakietu
│       ├── schemas.py                              # Kontrakty Pydantic v2 (AnalysisRequest, AnalysisResponse)
│       └── client.py                               # Deterministyczny klient OfflineMockClient
├── tests/
│   ├── fixtures/
│   │   └── sample_response.json                    # Deterministyczna odpowiedź JSON używana w testach offline
│   ├── test_schemas.py                             # Testy kontraktowe Pydantic i weryfikacja obecności plików bazowych
│   └── test_client.py                              # Testy integracyjne klienta offline
├── .env.example                                    # Bezpieczny szablon zmiennych środowiskowych (bez sekretów)
├── .gitignore                                      # Wykluczenia środowisk wirtualnych, cache'u i plików .env
├── ARCHITECTURE.md                                 # Dokumentacja techniczna architektury i zasad skalowania
├── bootstrap.ps1                                   # Wrapper PowerShell dla środowiska Windows
├── LICENSE                                         # Licencja MIT
├── pyproject.toml                                  # Jedno źródło prawdy (zależności + konfiguracja narzędzi)
└── README.md                                       # Instrukcja szybkiego startu, struktura i świadome ograniczenia
```

---

## 4. Dwupoziomowy proces automatyzacji (Windows → GitHub Actions)

### Poziom 1: Automatyzacja lokalna na Windows (`bootstrap.ps1` / `bootstrap_project.py`)
Po pobraniu i rozpakowaniu paczki użytkownik uruchamia jedno polecenie, które realizuje 3 fazy:
1. **Generowanie struktury projektu (`[1/3]`):**
   * Kopiuje cały szkielet katalogów do wskazanego katalogu docelowego (`--target`).
   * Automatycznie sanityzuje nazwę projektu i podmienia identyfikatory pakietu (`ai-project-blueprint` / `ai_project_blueprint`) w `pyproject.toml`, katalogu `src/`, importach oraz testach.
2. **Lokalne bramki jakości i testy (`[2/3]`):**
   * `uv sync --dev` — instaluje środowisko i narzędzia deweloperskie.
   * `uv run ruff check .` oraz `uv run ruff format --check .` — sprawdza reguły lintera i formatowanie.
   * `uv run mypy` — wykonuje statyczną kontrolę typów w trybie `strict`.
   * `uv run pytest` — uruchamia testy jednostkowe, kontraktowe i strukturalne.
   * `uv run python scripts/run_mock_demo.py` — weryfikuje działanie punktu wejściowego offline.
   * *Zasada bezpieczeństwa:* Jeśli którykolwiek z powyższych kroków zakończy się błędem, skrypt zatrzymuje działanie i **nie wypycha** uszkodzonego kodu na GitHuba.
3. **Inicjalizacja Git i wysyłka na GitHuba (`[3/3]`):**
   * Wykonuje `git init -b main`, `git add .` oraz pierwszy commit (`chore: initialize project from ai-project-blueprint`).
   * Łączy się z GitHubem za pomocą bezpiecznych mechanizmów systemowych Windows (bez zapisywania haseł/tokenów w plikach projektu) i wykonuje `git push`, co automatycznie wyzwala CI/CD na serwerze.

### Poziom 2: Zdalny pipeline CI/CD na GitHub Actions (`.github/workflows/ci.yml`)
Uruchamiany automatycznie przy każdym `push` oraz `pull_request` do gałęzi `main` według zasady *Fail-Fast* (od najszybszych bramek do pełnych testów):
1. **Zadanie `secret-scan` (`gitleaks/gitleaks-action@v2`):**
   * Skanuje pełną historię commitów (`fetch-depth: 0`) oraz pliki robocze. W przypadku wykrycia sekretu natychmiast przerywa pipeline.
2. **Zadanie `quality-and-tests` (zależne od wyniku `secret-scan`):**
   * Instaluje `uv` (`astral-sh/setup-uv@v3`, Python 3.11) i synchronizuje zależności (`uv sync --dev`).
   * Uruchamia kolejno: `ruff check .`, `ruff format --check .`, `mypy` oraz `pytest` na czystym runnerze `ubuntu-latest`.

---

## 5. Uwierzytelnianie użytkownika w GitHubie pod Windows

Skrypt wdrożeniowy nie prosi o hasło i nigdy nie zapisuje tokenów w plikach projektu. Wykorzystuje natywne mechanizmy uwierzytelniania Windows:
1. **GitHub CLI (`gh auth login`) — rekomendowane dla pełnej automatyzacji:**
   * Jednorazowe logowanie w przeglądarce zapisuje poświadczenia bezpiecznie w systemowym **Menedżerze poświadczeń systemu Windows (*Windows Credential Manager*)**.
   * Umożliwia automatyczne założenie nowego repozytorium na GitHubie (`gh repo create`), wykonanie `git push` oraz podgląd statusu wykonania CI na żywo (`gh run watch`).
2. **Klucz SSH lub Git Credential Manager (HTTPS):**
   * Alternatywnie użytkownik może utworzyć puste repozytorium na GitHubie ręcznie i przekazać jego adres przez parametr `-Remote` (`--remote`). Skrypt zweryfikuje logowanie przed próbą wysyłki i w razie braku aktywnej sesji wyświetli jasny komunikat diagnostyczny.

---

## 6. Instrukcja uruchomienia pod Windows (PowerShell)

### Wymagania wstępne
* Python 3.11+ (`py` lub `python`)
* Git for Windows (`git`)
* `uv` (`winget install --id=astral-sh.uv -e`)
* GitHub CLI (`winget install --id=GitHub.cli -e`) + jednorazowe logowanie:
  ```powershell
  gh auth login
  ```

### Scenariusz A: Pełna automatyzacja (utworzenie projektu + lokalne testy + założenie repo na GitHubie + push + podgląd CI)
Domyślnie repozytorium tworzone jest jako **prywatne** (dodaj przełącznik `-Public`, jeśli ma być publiczne):
```powershell
.\bootstrap.ps1 -Target ..\moj-pierwszy-projekt -GhRepo <twoj-login>/moj-pierwszy-projekt -Push -Watch
```
*(W przypadku restrykcyjnej polityki ExecutionPolicy w PowerShellu należy użyć wywołania z obejściem lub bezpośredniego wywołania Pythona:*
`py -3 scripts\bootstrap_project.py --target ..\moj-pierwszy-projekt --gh-repo <twoj-login>/moj-pierwszy-projekt --push --watch`*).*

### Scenariusz B: Wysyłka do istniejącego pustego repozytorium GitHub
```powershell
.\bootstrap.ps1 -Target ..\moj-pierwszy-projekt -Remote https://github.com/<twoj-login>/moj-pierwszy-projekt.git -Push
```

### Scenariusz C: Tylko wygenerowanie struktury lokalnie i uruchomienie testów (bez wysyłki)
```powershell
.\bootstrap.ps1 -Target ..\moj-pierwszy-projekt
```

---

## 7. Świadome kompromisy (*Trade-offs & Limitations*) i kryteria rozbudowy

| Obszar | Stan obecny w `ai-project-blueprint` | Kiedy i jak rozszerzać w docelowym projekcie |
| :--- | :--- | :--- |
| **Wywołania modeli AI** | Domyślnie `OfflineMockClient` oparty na lokalnym pliku JSON — zero kosztów i pełny determinizm w CI. | Dodać konkretne adaptery (OpenAI / Anthropic) w `src/<pakiet>/providers/` realizujące ten sam kontrakt `AnalysisRequest -> AnalysisResponse`. |
| **Ewaluacja jakości LLM** | Bazowe CI weryfikuje bezpieczeństwo, składnię, typy i schemat JSON (`Pydantic`), ale **nie ocenia** jakości semantycznej ani halucynacji modelu. | Wprowadzić `promptfoo`, `DeepEval` lub `ragas` w katalogu `evals/` oraz w osobnym, ręcznym lub harmonogramowanym workflow CI po podpięciu prawdziwych kluczy API. |
| **Skala repozytorium** | Szablon pojedynczego repozytorium (*single-repo template*). | Wydzielić współdzieloną paczkę walidacyjną lub przejść na monorepo dopiero wtedy, gdy 3+ niezależne projekty produkcyjne będą wymagały synchronicznych aktualizacji tych samych kontraktów. |

---

## 8. Lista kontrolna audytu końcowego (kryteria odbioru)
- [x] Standardowy układ `src/`-layout oraz pojedyncza konfiguracja narzędzi w `pyproject.toml` (PEP 621).
- [x] Brak własnego, nadmiarowego silnika walidacji — wykorzystanie `Pydantic v2`, `ruff`, `mypy --strict`, `pytest` i `gitleaks`.
- [x] Deterministyczny tryb `offline-first` gwarantujący powtarzalne i bezkosztowe uruchomienia CI.
- [x] Kompletna dokumentacja (`README.md`, `ARCHITECTURE.md`, `docs/adr/0001-standard-tooling-and-offline-ci.md`) oraz szkielet przyszłych rozszerzeń (`providers/`, `evals/`).
- [x] Pełna zgodność ze środowiskiem Windows (`bootstrap.ps1` + `scripts/bootstrap_project.py`) łącząca lokalne testy z automatycznym wyzwoleniem CI/CD na GitHub Actions.