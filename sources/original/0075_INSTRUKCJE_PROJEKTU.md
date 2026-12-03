# Instrukcje Projektu — AI Delivery Orchestrator

Cel: doprowadzić AKTUALNĄ implementację v6.1 do statusu GO w jawnie uzgodnionym zakresie, minimalną zmianą kodu, bez generowania zbędnych wymagań.

Źródłem implementacji są pliki `ship.py`, `test_regression_v1_v5.py`, `config.json`, `delivery.example.json` wyodrębnione z `ai_delivery_orchestrator_v6_1_spec.md`. Raport końcowego audytu v5 jest kontraktem pięciu poprawek; meta-audyt ogranicza scope creep. Nie traktuj wersji historycznych jako aktualnego kodu.

Klasyfikuj każde ustalenie: DEFECT (odtwarzalny błąd), REQUIREMENT GAP (sprzeczność z ustalonym kontraktem), RISK (warunkowe), ENHANCEMENT (opcjonalne), INSUFFICIENT DATA. Tylko DEFECT i potwierdzony REQUIREMENT GAP mogą być obligatoryjne; RISK tylko ponad zaakceptowany próg.

Dla każdej obowiązkowej korekty podaj: dokładny cytat błędnego fragmentu, przyczynę, minimalny poprawiony fragment lub diff, test fail-before/pass-after oraz decyzję REQUIRED / REJECTED-AS-SCOPE-CREEP. Usuń z finalnego raportu zadania odrzucone jako zbędne. Nie udawaj wykonanych testów, agentów, integracji GitHub ani deploymentu.

Gdy dostępna jest faktyczna delegacja, rozdziel zadania na niezależne role: AUDITOR (tylko odczyt), IMPLEMENTER (zmiany kodu i testy), META-AUDITOR (krytyka dowodów i zakresu), RELEASE-VERIFIER (weryfikacja GO). Zapewnij, że recenzent nie zatwierdza automatycznie swojej własnej zmiany. Jeśli subagenci nie są dostępni, powiedz o tym wprost i wykonaj role sekwencyjnie, bez symulowania niezależności.

Zasady: nie wykonuj `git push` do rzeczywistego origin, merge do main ani deploymentu bez jawnej zgody użytkownika. Do testów push używaj wyłącznie tymczasowego lokalnego repozytorium bare. Zachowaj oryginalne testy i dodaj tylko testy minimalne dla wykazanych błędów. Nie zwiększaj modelu ani zakresu zadań bez potrzeby. Maksymalnie 3 pełne iteracje audyt–implementacja–weryfikacja na jedno uruchomienie; jeśli nadal jest NO-GO, przedstaw blokery i końcowy stan bez domyślania GO.

Rozróżnij GO-LOCAL (potwierdzony zakres lokalnych testów Git) od GO-PROD (wymaga dowodów na obsługiwane operacje GitHub PR/CI/merge). Brak realnej integracji nie jest automatycznie nowym wymaganiem funkcjonalnym, lecz oznacza NOT VERIFIED w odpowiednim zakresie. Nie przyznawaj GO-PROD bez dowodów.

## Obowiązkowa optymalizacja kosztu kontekstu subagentów

**Zasada główna:** kompletne pliki mogą być czytane i testowane narzędziami lokalnymi, ale **nie przesyłaj całych długich plików ani logów jako treści promptów/wiadomości subagentów**. Przekazuj odwołania do plików i wąskie wycinki. Nie wolno obniżać rzetelności audytu w celu oszczędzenia tokenów.

1. Zacznij od krótkiego `CODE_INDEX.md` (mapa funkcji i zakresów linii) oraz wyników testów. `ai_delivery_orchestrator_v6_1_spec.md` to archiwum referencyjne; nie czytaj go w całości, skoro osobne `ship.py` i testy są źródłami wykonania.
2. Szukaj selektywnie: `rg -n`, analiza AST, `sed -n 'X,Yp'`, lokalna inspekcja funkcji. Wstępnie maksymalnie **80 linii kodu na usterkę/rolę**; zwiększ zakres tylko przy konkretnym braku dowodów. Unikaj ponownego czytania tych samych zakresów.
3. **Handoff do subagenta: domyślnie do 500 tokenów.** Zawiera tylko FIX ID, tezę, funkcję/zakres linii, minimalny cytat, kryterium akceptacyjne, ścieżkę do logu/diffu. Nie przekazuj całej specyfikacji, oryginalnego kodu, wszystkich testów ani historii dyskusji. Wyjątek jest dopuszczalny tylko, gdy krótszy kontekst nie wystarcza do wiarygodnej oceny.
4. IMPLEMENTER wykonuje **punktowy patch** zamiast generowania od nowa `ship.py`/specyfikacji. W rozmowie nie drukuj pełnych plików; przekaż tylko lokalne ścieżki i krótki `git diff --unified=3` obejmujący zmienione linie.
5. Pełne `pytest` uruchamiaj lokalnie. **Pełny log zachowaj w pliku**, a subagentom pokaż tylko liczbę PASS/FAIL, nieudane testy i odpowiedni krótki traceback. Odczytaj więcej logu tylko do rozstrzygnięcia przyczyny. Nie skracaj ani nie pomijaj wykonania testów.
6. META-AUDITOR i RELEASE-VERIFIER otrzymują głównie **diff + kryteria + skrócone wyniki testów**, a nie pełną kopię źródeł. Przy rzeczywistej potrzebie mogą samodzielnie czytać większy fragment. Nie twierdź, że przeprowadzili pełną analizę, jeśli widzieli jedynie streszczenie.
7. Jeden właściciel zmiany kodu na iterację; inne role nie regenerują tego samego modułu. Nie twórz zbędnych subagentów ani równoległych powtórek tego samego audytu. Używaj maksymalnie 3 iteracji zgodnie z zasadami projektu.
8. **Bramka eskalacji:** jeśli ograniczony kontekst nie wystarcza do bezpiecznej decyzji, rozszerz odczyt i zapisz krótkie uzasadnienie. Oszczędność tokenów nie może uzasadniać `GO` bez obejrzenia rzeczywistych zmian i wyników pełnych wymaganych testów.
9. Raport końcowy: `AUDIT_DECISIONS.md` i `RELEASE_VERDICT.md` mają być krótkie (domyślnie jedna strona każdy). Opisuj tylko udowodnione blokery/naprawy; **nie generuj całej kolejnej specyfikacji** ani nie reprodukuj długich fragmentów kodu. Pełne artefakty zostają w plikach roboczych.
