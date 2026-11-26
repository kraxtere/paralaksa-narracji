# Automat dnia: alarm przy awarii i powiadomienie ntfy — 2026-11-26

- `scripts/dzien_auto.py`: przy kodzie 1 albo nieprzechwyconym wyjątku zapisuje `data/auto/ALARM.json` (dzień, powód, ostatnie wiersze logu; ten sam powód nie powtarza się mimo uruchomień co 15 min) i wysyła krótkie powiadomienie na telefon przez ntfy.sh. Temat w `.env` (`NTFY_TOPIC`, brak = bez powiadomień).
- Przyczyna dzisiejszej awarii: uszkodzone (same zera) pliki `data/widok/streszczenia/*.json` psuły `streszczenia.py`; odzyskane z opublikowanej strony (`/v2/streszczenia/`).

# Automat dnia: bez okna konsoli — 2026-11-13

- Zadanie `Paralaksa-dzien-auto` uruchamia teraz `.venv\Scripts\pythonw.exe scripts\dzien_auto.py` zamiast ukrytego `powershell.exe`: PowerShell mimo `-WindowStyle Hidden` na chwilę tworzył okno konsoli i zabierał fokus (wyrzucało z pełnoekranowych gier co 15 min).
- `dzien_auto.py`: pod `pythonw` (brak stdout) log idzie do `data/logi/dzien_auto.log` (UTF-8; stary `data/auto/auto.log` po `*>>` jest w UTF-16), wszystkie podprocesy (`gh`, `tasklist`, `dzien.py`) z `CREATE_NO_WINDOW`.

# Streszczenia: luźniejsza walidacja długości — 2026-11-09

- `scripts/v2/streszczenia.py`: zdań nie liczymy już jako powodu do ponowienia (prompt dalej prosi o 3–5). Twardo 2–12 zdań (lead najwyżej 5); ponowienie gotowej odpowiedzi kosztowało więcej tokenów niż dłuższe streszczenie. Cytaty dalej maks. 15 słów. Decyzja właściciela.
- `scripts/v2/kraje.py`: tak samo twarde progi: tytuł tematu ≤9 słów (prompt 6), opis 15–120 słów (prompt 25–70). Oś czasu (`os_czasu.py`) miała opisy już luźne (20–70 przy prośbie o 25–60); liczba nowych zdarzeń na dzień bez zmian.

# Daily: stała pora i jeden przebieg dziennie — 2026-11-01

- Cron GitHuba spóźnia się o godziny (`30 10` UTC startuje 14:00–17:30 UTC), a ręczny przebieg i spóźniony cron dublowały się: 1.11 ręczny 49 min + cron 7 min. Strażnik w `daily.yml` (`check`) sprawdzał plik `reports/D.status.json` w repo, który nie zdążył się pojawić.
- Strażnik sprawdza teraz `gh run list`: cron pomija przebieg, gdy tego dnia (UTC) inny jest w toku lub zakończony sukcesem (`actions: read`). Ręczne `workflow_dispatch` liczy zawsze.
- `dzien_auto.py`: jeśli o 16:30 (czas lokalny, `TRIGGER_AT`) daily nie ruszył, uruchamia go przez `gh workflow run daily.yml`; gdy daily jest w toku, czeka w pętli co minutę i rusza od razu po jego końcu (bez czekania na następne 15 min).

# Automat: martwa blokada — 2026-10-31

- 31.10 automat zginął w trakcie ekstrakcji (17:17), a `data/auto/.lock` blokował kolejne przebiegi przez 6 h. Teraz blokada liczy się tylko, gdy proces z pliku żyje (`pid_alive`).

# Obrazki: max 12 procesów Codex, odzysk po timeoucie — 2026-10-30

- 30.10 `dzien.py` odpalał 38 obrazków naraz (`PASKI_PROCESY=100`); Codex zwolnił, 37 przekroczyło timeout 900 s, wszystkie odrzucone i powtórzone, co kosztowało ok. 37 pp okna 5-godzinnego.
- Dodatkowo: jeśli pierwsze 12 obrazków przejdzie poniżej 600 s (`PASKI_SZYBKO_S`), reszta idzie bez limitu procesów; przy wolnym Codexie zostaje 12.
- Bramka przed obrazkami (`codex_width` w `dzien.py`): jedno wywołanie „OK” mierzy Codexa; ≤25 s → 12 procesów, ≤60 s → 6, wolniej → 4 (do 3 pomiarów co 3 min). Rozszerzenie „reszta bez limitu” działa tylko przy 12.
- Teraz max 12 naraz (`PASKI_PROCESY`), timeout 1500 s, a po timeoucie `salvage_image` kopiuje obraz zapisany już przez Codex (ścieżka z `codex.log`) jako `pasy.png`.

# Automat dnia: `scripts/dzien_auto.py` — 2026-10-28

- Decyzja właściciela: „zbuduj dzień” = dzień ma być na stronie (Cloudflare), bez pilnowania. Kilka złych artykułów nie może wstrzymać dnia (28.10 dwa
  artykuły chinanews z `extracted=2` zablokowały `report`, a dzień stał kilka godzin nieopublikowany).
- `dzien_auto.py`: daily w Actions skończony → baza z Release → ekstrakcja Codex dni D i D-1 (max 3 próby; reszta dostaje `extracted=3` i trafia do
  `pominiete` w `data/auto/D.json`) → baza z powrotem do Release → `dzien.py D --publikuj-cf` (max 3 próby) → kontrola, że paralaksa.pages.dev pokazuje D.
  Stan w `data/auto/D.json`, log `data/auto/auto.log`. Kody: 0 na stronie, 1 błąd, 10 czekaj, 11 daily jeszcze nie ruszył.
  28.10: pierwszy przebieg (w trakcie ręcznego) dał kolizję plików, a kontrola strony dostawała 403 bez User-Agent (poprawione).
- Zadanie Harmonogramu Windows `Paralaksa-dzien-auto` (od 28.10, zgoda właściciela): co 30 min i przy logowaniu, bez Claude; log `data/auto/auto.log`.

# Podsumowania tematów: odporność na pomyłkę modelu — 2026-10-25

- `widok_obrazkowy.summaries`: drugi dzień z rzędu (24.10, 25.10) pierwsze wywołanie dla `economy_sanctions` było odrzucane jako „niekompletne podsumowania krajów”, a ponowny przebieg przechodził. Teraz: obce `_article_ids` są odfiltrowywane zamiast unieważniać całość, błąd wskazuje konkretną regułę (klucze / puste podsumowanie / `_opis` < 180 słów / brak identyfikatorów), a wywołanie jest raz ponawiane w tym samym przebiegu. Progi bez zmian. Przyczyna w pierwszej odpowiedzi nie została potwierdzona (nieudana odpowiedź została nadpisana), więc kolejny komunikat powie, która reguła zawiodła.

# Prompty tekstów: zaczynać od historii, nie od redakcji — 2026-10-23

- Decyzja właściciela: teksty (opisy „Czym żyje kraj”, streszczenia artykułów, podsumowania krajów w tematach i `_opis`, opisy kart w `widok_tresci.py`,
  hasło/opis/wątki „Dzień prasy”) otwiera sama historia (co się dzieje, kto, gdzie), nie nazwa gazety ani „według X”/„X pisze”.
  Źródło dalej w zdaniu albo w nawiasie po twierdzeniu; przypisywanie twierdzeń zostaje. Zmienione: `kraje.py`, `streszczenia.py`,
  `widok_obrazkowy.py`, `widok_tresci.py`, `dzien_prasy.py`. Obowiązuje od dnia 24.10 (23.10 bez przebudowy). Oś (`os_czasu.py`) już nie wymieniała redakcji.
  Nie ruszone: `prompts/synthesize_*.md` (raport okładkowy) i prompt ekstrakcji.

# Strona 2.0: drobiazgi UX, udostępnianie tematów, przewodnik — 2026-10-17

- `pasek.js`: przycisk udostępniania tematu (sama ikona, bez dokładania rzędów), nie przy artykułach i nie w linii tytułu: na karcie tematu z artykułami po prawej w rzędzie „Artykuły (N)” (kraje, oś kraju), na karcie zdarzenia osi czasu po prawej w linii przycisku „Czytaj”, na stronie tematu, sprawy i autoportretu po prawej na końcu opisu (`p.s`). Link = ta strona + `?t=<id pierwszego artykułu karty>` (+ hash widoku), nigdy oryginał; wejście z `?t=` rozwija `details`, przewija do karty i zaznacza ją (`.wsk`). Pasek: strona dnia = cała Paralaksa, podstrona = bieżąca strona. Wspólna funkcja `udostepnij`.
- `pasek.js`: powitanie przepisane (wybrane redakcje, przekaz nie fakty, zastrzeżenie, nazwy sekcji jak na stronie) i przewodnik po stronie dnia:
  kroki Dzień po dniu → Tego dnia → Tonacje → Autoportret → Czym żyją kraje → Archiwum + zakończenie „Wybierz sprawę”; światło na elemencie,
  panel przy dolnej krawędzi (nad paskiem dni), Wstecz/Dalej/Pomiń, Esc, focus. Flaga `plx-przewodnik-v1` w `localStorage` (pokazane/ukonczony/pominiety;
  stary „Nie pokazuj więcej” `plx-powitanie` nadal wyłącza). Kroki bez elementu pomijane. „O Paralaksie” otwiera to samo; z podstrony „Pokaż mi stronę”
  prowadzi na stronę dnia z `?przewodnik=1`. Teksty: `docs/PRZEWODNIK_BURZA_MOZGOW.md` (Codex gpt-6.1-sol, high).
- `widok_obrazkowy.py`: „Czym żyją kraje” i strony tematów z wyborem kraju także pod treścią (`.kraje-nav.dol`, po kliknięciu przewija na górę);
  `.osk` („Cała oś kraju →”, „cały dzień →”) jako zaokrąglony przycisk.
- `os_czasu.py`: etykieta wątku na karcie osi (`.watek`) jako większy bąbelek ze strzałką ›, hover/fokus, podpowiedź „Pokaż tylko ten wątek”.
- `archiwum.js`, `pasek.js` (kafel „Archiwum”): kolorystyka jak reszta strony: tytuł jako belka sekcji, aktywne chipy i hasła w kolorze cegły, kafel z gradientem.
- `docs/POMYSLY.md`: lista drobiazgów do zrobienia zbiorczo.

# Autoportret: najpierw historia, źródła na końcu — 2026-10-17

- `prompts/synthesize_report.md` i `prompts/synthesize_cover.md`: pola `jak_opisuje_siebie` i `jak_opisuja_go_inni` zaczynają się od perspektywy kraju
  („Francja widzi…”, „Z zewnątrz Francja rysuje się jako…”), nazwy redakcji w nawiasie na końcu, kraj po polsku (nie „źródła z FR”). Walidacja bez zmian.
- `scripts/v2/widok_tresci.py` (`welcome_prompt`): to samo dla akapitów karty autoobrazu na stronie dnia.
- Dni 12–17.10: teksty autoobrazu w `reports/D.json` przepisane na nowy układ (te same redakcje i treść; gdy oryginał nie nazywał redakcji: „(analizowane
  źródła z tego kraju)”), strony przebudowane i opublikowane. Baza i `reports/*.md` bez zmian.

# dzien.py: --publikuj-cf — 2026-10-17

- `python scripts/v2/dzien.py D --publikuj-cf` dokłada na końcu `plx site --db data/prod.db --bez-historii --publikuj-cf` (Cloudflare Pages), także w pełnym
  przebiegu bez `--faza` (wcześniej flaga działała tylko przy `--faza 3`, a pełny przebieg kończył się bez publikacji).

# Oś czasu: kółko myszy i kolejność wątków — 2026-10-17

- Kółko na komputerze (`scripts/v2/os_czasu.py`, JS strony): oś przesuwa się w bok tylko na wysokości paska z datą i obrazków (od góry
  karty do dołu obrazka), niżej (tekst, nagłówki, przerwy) kółko przewija stronę. Wcześniej rozstrzygało, czy kursor jest na karcie.
  Opis pod tytułem osi mówi to samo.
- Filtry wątków nad osią: od ostatnio wspomnianych (najnowszy czas zdarzenia, przy remisie więcej zdarzeń); najstarsze wątki na końcu.
  „Wszystko” zostaje pierwsze; wątek z jednym zdarzeniem nadal bez filtra.
- Sprawdzone w przeglądarce (Playwright, strona osi z 16.10): kółko na obrazku i na dacie przesuwa w bok, na tekście przewija stronę.

# Przycisk Udostępnij, powitanie, poprawka cięcia okładki — 2026-10-17

- Pasek (`assets/pasek.js`): ikona „Udostępnij Paralaksę” obok logo (`aria-label`, bez napisu). Zawsze cała Paralaksa: link do roota
  (`new URL("../", base)`, na Cloudflare przekierowanie na najnowszy dzień) z opisem „Paralaksa narracji: jak prasa z N krajów opisuje to samo
  wydarzenie. Codzienny przegląd w obrazkach.” Telefon i tablet (dotyk + `navigator.share`): systemowe okno udostępniania, też z aplikacji
  zainstalowanej na ekranie głównym; komputer: kopiowanie linku z komunikatem „Skopiowano” (bez schowka: okno z linkiem). Bez ekranu wyboru.
- N krajów z danych: `build._active_countries()` liczy kraje aktywnych źródeł z `config/sources.yaml` (dziś 17) i wstawia do `pasek.js`
  (`"__KRAJE__"`); gdy konfiguracji nie da się wczytać, tekst brzmi „z wielu krajów”.
- Powitanie (modal „Czym jest Paralaksa narracji?”): raz na kartę przeglądarki, dopóki ktoś nie zaznaczy „Nie pokazuj więcej” (flaga
  `plx-powitanie` w localStorage na stałe, `plx-powitanie-sesja` w sessionStorage). Stały link „O Paralaksie” w stopce i w menu osoby (Render).
  Treść wstępna z mojej propozycji; do podmiany na wersję z drugiej sesji.
- `paski.py`: ciemna scena zlana z ramką (okładka 15.10, `okladka2-A`: pasy 586/224/676 px) dawała nierówne cięcie. `detect_strips` przy
  wyraźnie nierównych pasach próbuje ramek na brzegach grubych ciemnych pasm i bierze równiejszy układ (15.10 → 494/490/504 px). Ponownie
  przecięte okładki 02.10 i 03.10.
- Testy: asercje w `tests/test_site.py` (pasek z ikoną, „O Paralaksie”, brak niepodmienionego `__KRAJE__`); zachowanie w przeglądarce sprawdzone
  ręcznie (Playwright: kopiowanie, `navigator.share`, powitanie, flaga).

# dzien.py: krok bez wyniku to błąd, współbieżność przez zmienne — 2026-10-13

- Przebieg 13.10: `plx site` przy 429 z Codexa skończył się kodem 0 bez `data/stories/D.json` („strona bez historii”), krok zapisał się jako gotowy,
  a `os-dzien` i dalsze czekały na marker; wznowienie nic nie robiło. Teraz krok z `result`, który zwraca 0 bez pliku wynikowego, jest błędem
  (nie trafia do `_dzien.json`) w `run_parallel` i `run_steps`; niespełnione markery wypisuje „! nie ruszyły: … (brak markera: …)”. Kod wyjścia 1.
- Współbieżność bez zmiany logiki: `DZIEN_WORKERS` (kroki fazy 1, domyślnie 9), `PLX_TYTULY_WORKERS` (tłumaczenia nagłówków, domyślnie 8).
- Testy: `tests/test_dzien.py` (krok bez wyniku, exit ≠ 0 przy braku markera, komunikat).

# Przyspieszenie fazy 1 dzien.py — 2026-10-13

- Przyczyna (analiza 12.10): faza 1 = `site` → `os-dzien` → `kraje-D` → `kraje-ciag`, a czas wynika z długich wywołań Codexa w `plx site` (historie dnia,
  potem tłumaczenia nagłówków po kolei) i w `os-dzien` (weryfikacje szeregowo); liczba wywołań i kontekst historii się nie zmieniły.
- `os-dzien` rusza, gdy `data/stories/D.json` jest kompletny (`Step.wait_files`, sprawdzanie co `POLL_S` = 2 s), nie po całym `plx site`. `kraje-D` nadal
  czeka na cały `site` (czyta `data/tytuly/D.json`). `stories.generate` zapisuje plik atomowo.
- `plx site`: historie dnia i tłumaczenia nagłówków dnia idą równolegle (`site/data.py`; każdy callback ma własne połączenie SQLite, klient i koszt pod blokadą),
  tłumaczenia po 60 nagłówków i 8 workerów (było 120 i 4). Weryfikacje historii (`stories.generate`) i `os_czasu.extra_events` równolegle
  (`stories.parallel_map`, wyniki w kolejności porcji, jak w pętli).
- Logi: `paralaksa/extract/call_log.py` zapisuje czas każdego wywołania Codexa (CodexClient i `codex_text`) do `data/widok/D/_wywolania.jsonl`;
  `_czasy.json` zachowuje fazy i kroki z poprzednich procesów, dodaje `przebiegi` ze startem i końcem (także obrazki fazy 2).
- Testy: graf `phase1` bez cyklu, start po markerze, kolejność wyników, log wywołań (`tests/test_dzien.py`, `tests/test_przyspieszenie_fazy1.py`).

# Cloudflare Pages: strona główna i aplikacja — 2026-10-11

- `/` zwracał stary „Przegląd” (root `index.html`), a `_redirects` nie zadziałało. `stage_cf` nie wysyła już `_redirects`: root `index.html` to teraz
  strona z natychmiastowym przekierowaniem (meta refresh + `location.replace`) na `/v2/NAJNOWSZY/` (forma katalogowa, bo Pages odpowiada 308 na `.html`),
  a stary „Przegląd” jest pod `/przeglad.html` (linki z `dziennik/` i `zdarzenia/` przepisane w kopii wdrożeniowej).
- Manifest ma `start_url` i `scope` względne (`./`), więc pasują do domeny `pages.dev`; bez zmian.
- Ekstrakcja 10.10: dwa artykuły z `extracted=2` (walidacja po ponowieniu) blokowały `plx report` (niepełna ekstrakcja); ponowne uruchomienie
  `ekstrakcja_codex_dnia.py` dla dnia je naprawia (losowo, do 2–3 prób).

# Statyczna kopia na Cloudflare Pages — 2026-10-09

- Powód: Render zatrzymany po 5 GB transferu; Docker Space na HF wymaga płatnego planu. `plx site --publikuj-cf` (`publish.stage_cf`, `publish_cf`)
  wdraża `npx wrangler pages deploy` (bezpośredni upload, bez dodatkowego repo; token i Account ID tylko w środowisku procesu).
  Katalog: sama strona + `_headers` (noindex, cache obrazków 1 dzień, html/js/json no-cache), `robots.txt` (Disallow), `_redirects` (`/` → najnowszy
  dzień z `v2/dni.json`, odświeżany przy każdym wdrożeniu). Opcjonalny beacon Cloudflare Web Analytics tylko przy `CF_ANALYTICS_TOKEN`.
- Strona statyczna nie ma haków serwera (menu osoby, heartbeat, push wstawia tylko server.py przez `window.plxJa`), więc nic nie trzeba wyłączać;
  `sw.js` i manifest działają (instalacja jako aplikacja), bez push. Limity Free: 20 000 plików i 25 MiB na plik; mamy ok. 3600 plików, max <10 MB.
- `.env`: `CF_PROJECT`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, opcjonalnie `CF_ANALYTICS_TOKEN`. Testy w `tests/test_site_publish.py`.

# Zapasowy hosting: Hugging Face Space (Docker) — 2026-10-08

- Powód: Render zatrzymał serwis po 5 GB transferu. `plx site --publikuj-hf` układa katalog jak `--publikuj` (`publish.stage_hf`), dokłada
  `hosting/hf/Dockerfile` (python:3.12-slim, uid 1000, `PORT=7860`) i README Space (YAML `sdk: docker`, `app_port: 7860`), wypycha jednym
  commitem do `HF_SPACE` (użytkownik/nazwa) z `HF_TOKEN` (tylko w URL pushu, bez zapisu w `.git/config`, maskowany w błędach).
- `server.py`: adres dla powiadomień push z `PUBLIC_URL` (przed `RENDER_EXTERNAL_URL`). Serwer nie zapisuje na dysk (konta i subskrypcje
  w repo ACTIVITY_REPO), więc restart Space niczego nie gubi. Pliki strony < 10 MB, Git LFS niepotrzebny. Testy w `tests/test_site_publish.py`.

# Serwer strony: cache i gzip przeciw zużyciu transferu — 2026-10-08

- Powód: 5 GB transferu Rendera zużyte w 8 dni. Każda publikacja to force-push i nowy deploy, więc wszystkie pliki miały nowe `Last-Modified`
  i przeglądarki pobierały je od nowa (to samo po restarcie usypiającego się serwisu).
- `hosting/server.py`: obrazki, js, css, json mają ETag z zawartości (304 po deployu i restarcie); obrazki dodatkowo `max-age=86400`;
  HTML (z indywidualnym dopiskiem) idzie gzipem, nadal `no-cache`. Test w `tests/test_site_publish.py`.
- Efekt dopiero po publikacji strony (`plx site --publikuj`), bo serwer jest wdrażany razem ze stroną.

# Strona dnia 07.10: poprawki widok_obrazkowy — 2026-10-07

- `theme_page`: kraje zapisanego `plakat-*.json`, których nie ma już w danych tematu (po przeliczeniu raportu), są pomijane (wcześniej `KeyError`).
- `limit_guard`: odczyt limitu Codexa co najwyżej raz na 2 min na proces; gdy odczyt się nie uda (błąd sieci), kontrola jest pomijana
  zamiast przerywać obrazki i streszczenia. Stop przy >= 95% działa, gdy odczyt się powiedzie. `kraje.py`: odczyt limitu tylko do statystyki,
  jego brak nie przerywa kroku (wcześniej tracił wynik).
- Kraje 07.10 po dociągnięciu: dla krajów z innymi tytułami tematów niż zapisane przy obrazkach przywrócono tematy z pierwszego przebiegu
  (obrazki w `data/widok/kraje/D/` pasują tylko przy zgodnych tytułach).
- Procedura po dociągnięciu źródeł lokalnie: po zmianie danych dnia trzeba zresetować kroki (`_dzien.json`, `data/stories/D.json`,
  `reports/D.json`, wyniki osi i krajów) oraz usunąć zdarzenia dnia z `data/widok/os/plan.json`, bo numery historii się zmieniają.

# daily.yml: tylko ingest i backup — 2026-10-06

- Za zgodą właściciela Actions robi `plx ingest` + snapshot/backup bazy; bez ekstrakcji i bez kluczy DeepSeek/Anthropic (artykuły zostają
  `extracted=0`, podejmuje je lokalnie `scripts/ekstrakcja_codex_dnia.py`). Nie powstaje już `reports/D.status.json` z Actions.
  Po ekstrakcji baza musi wrócić do Release (`docs/OPERATIONS.md`), inaczej następny przebieg ją nadpisze.

# Ekstrakcja przez Codex na stałe — 2026-10-06

- Decyzja właściciela: bez płatnych API (DeepSeek); ekstrakcja lokalnie przez Codex z limitu konta (`codex:gpt-6-luna:medium`,
  wsady 25, prompt v3 w `scripts/v2/prompt_luna_v3.md`). Skrypt dnia: `scripts/ekstrakcja_codex_dnia.py` (opcje: `--model`, `--wsad`,
  `--rownolegle`, `--dodatek`, `--limit`). Zmiana procedury i `daily.yml`: osobno, po zgodzie właściciela.

# Archiwum: jeden filtr „Temat” zamiast kategorii i tematów — 2026-10-06

- `archiwum.js`: znika wiersz „Kategoria” (przyciski „tematy analizy”, „polityka”…) i osobny filtr tematu w „Więcej filtrów”.
  W jego miejscu pod okresem jest jedna rozwijana lista „Temat” (natywny wybierak, na telefonie czytelny, pełna szerokość).
- Zasada: artykuł ma jedną etykietę: temat analizy z sygnałów (jak dotąd tylko stałe, bez `emergent:*`; artykuł z kilkoma
  tematami liczy się w każdym), a gdy sygnałów brak, kategoria ogólna. Duplikaty scalane po zapisie (wielkość liter, polskie
  znaki, spacje: „Polityka”/„polityka”) i po nazwie tematu analizy (kategoria „wojna w Ukrainie” to temat „Wojna w Ukrainie”).
  Bez zgadywania znaczeń: „polityka” i „gospodarka” zostają osobnymi opcjami obok „Wybory i polityka” / „Gospodarka i sankcje”.
- Filtry progresywne bez zmian w zasadzie: liczba przy każdej opcji (bez własnego filtra, z kraj/źródło/ton/aktor/słowa/dzień),
  opcje zerowe ukryte, wybrana zostaje; ton i aktor nadal dotyczą sygnałów (artykuły bez sygnałów znikają z listy tematów).
  Znacznik pod artykułem to jeden „temat” (bez „kategoria”). Stare linki `#kat=…` działają jak `#th=…`; `kat=*` ignorowane.
- Testy: `tests/test_archiwum_ui.py` (lista tematów, scalanie, progresja, stary link); wykres i pozostałe filtry bez zmian.

# schema.py: naprawa evidence_span z wielokropkiem — 2026-10-06

- `parse_extraction` z `source_text`: gdy `evidence_span` skleja fragmenty przez „...”/„…”, wybierany jest najdłuższy kawałek, który
  sam występuje dosłownie w artykule (min. 3 słowa, maks. 15; `longest_verbatim_segment`), i liczony jako `repairs`. Gdy żaden
  kawałek nie spełnia warunków, sygnał nadal jest odrzucany jak dotąd. Reszta walidacji bez poluzowania. Powód: test Luny
  (Codex) odrzucał ok. 7% sygnałów, z czego część to wielokropki mimo zakazu w prompcie. Testy w `tests/test_extract_schema.py`.

# Starsze wpisy: docs/CHANGELOG_ARCHIWUM.md (tylko grep)
