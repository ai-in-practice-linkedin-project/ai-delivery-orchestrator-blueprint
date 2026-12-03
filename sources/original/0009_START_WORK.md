# Zadanie Work / Codex — zamknięty cykl audyt → naprawa → kontr-audyt

Pracuj na implementacji AI Delivery Orchestrator v6.1. Wynikiem mają być **zmienione i uruchamialne pliki projektu**, testy oraz raport końcowy — nie sama analiza.

## Zakres źródłowy
- `ship.py`, `test_regression_v1_v5.py`, `config.json`, `delivery.example.json` są aktualną implementacją.
- `ai_delivery_orchestrator_v6_1_spec.md` jest dokumentem źródłowym.
- `ai_delivery_orchestrator_v5_audyt_ostateczny.md` zawiera pięć korekt i dotychczasowe kryteria.
- `Wklejony tekst(8).txt` definiuje zasady odrzucania zbędnych wymagań.

## Proces
1. **AUDITOR**: sprawdź pięć FIX z audytu v5 na aktualnym kodzie. Najpierw uruchom oryginalne testy w izolowanym środowisku. Dla każdego nieprzechodzącego scenariusza przedstaw cytat kodu, wynik i minimalną poprawkę. Nie wymyślaj dodatkowych funkcji.
2. **IMPLEMENTER**: wprowadź tylko zaakceptowane korekty do rzeczywistych plików. Nie nadpisuj istniejących testów, by sztucznie je zaliczyć. Dodaj wyłącznie brakujące testy regresji związane z udowodnionym defektem.
3. **META-AUDITOR**: niezależnie sprawdź dowody, adekwatność rozwiązania i każdą nową rekomendację. Oznacz REQUIRED lub REJECTED-AS-SCOPE-CREEP. Odrzucone pozycje nie mogą znaleźć się na liście napraw.
4. **RELEASE-VERIFIER**: uruchom pełne testy jeszcze raz i sprawdź, że poprawki rzeczywiście odnoszą się do zatwierdzonych wymagań. Zwróć GO-LOCAL lub NO-GO. Jeśli brak autoryzowanej weryfikacji realnego GitHub PR/CI/merge, oznacz GO-PROD: NOT VERIFIED (nie nazywaj tego GO-PROD).
5. Jeżeli jest NO-GO, przekaż wyłącznie udowodnione blokery IMPLEMENTEROWI. Powtarzaj cykl do 3 iteracji lub do udowodnionego GO-LOCAL, zależnie co nastąpi wcześniej.

## Ograniczenia i akceptacja
- Bez użycia prawdziwego GitHub origin i bez `gh pr merge`; testy Git na tymczasowym bare remote.
- Bez modyfikowania zakresu funkcjonalnego, dokumentacji lub rozbudowy HMAC/recovery/autoryzacji bez osobnego wymagania.
- Każdy fix: **oryginał → poprawka → fail-before → pass-after → czy zbędny? NIE**. Odrzucone usprawnienia usunąć z wynikowego pliku.
- W razie braku prawdziwych subagentów zgłoś ograniczenie zamiast pozorować delegowanie.
- Oddaj `ship.py`, testy, `AUDIT_DECISIONS.md` (same obowiązkowe zmiany) i `RELEASE_VERDICT.md` (dowody, liczba PASS/FAIL, ograniczenia). Podaj rzeczywiste ścieżki plików.
- **STOP:** po spełnieniu kryteriów wydaj `GO-LOCAL — NO FURTHER ACTION`; nie rozpoczynaj kolejnej serii ogólnych usprawnień. Decyzję ma potwierdzić RELEASE-VERIFIER.

Zacznij od realnego uruchomienia oryginalnych testów v6.1 i przedstawienia wyników, a nie od generowania nowej specyfikacji v7.

## Tryb oszczędzania kontekstu (obowiązkowy)

- **Nie wklejaj całych `ship.py`, specyfikacji ani logów do promptów subagentów.** Zacznij od `CODE_INDEX.md`, nazw nieudanych testów i krótkich wycinków (domyślnie do 80 linii na FIX).
- Zapisuj pełne wyjście testów do pliku (np. `pytest -q test_regression_v1_v5.py > .audit_pytest.log 2>&1`), udostępniaj agentom jedynie PASS/FAIL i krótki traceback; nie skracaj samych testów.
- Przekazania między agentami: **maksymalnie ok. 500 tokenów**, zawierających FIX ID, lokalizację, minimalny cytat, dowód i kryterium PASS. Do głębszego odczytu używaj lokalnej ścieżki i zakresu linii, a nie ponownego kopiowania treści.
- IMPLEMENTER robi punktowe patche, META-AUDITOR i RELEASE-VERIFIER sprawdzają `git diff --unified=3` oraz wyniki testów. Nie wypisuj całego poprawionego modułu ani nowej specyfikacji.
- Jeżeli dowody są niewystarczające, **rozszerz odczyt mimo kosztu** i wskaż dlaczego. Nie wydawaj GO tylko dlatego, że ograniczyłeś kontekst.
