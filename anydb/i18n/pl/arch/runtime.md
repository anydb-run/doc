# Runtime funkcji i usługi rozszerzeń

Na fundamencie magazynu obiektów i bazy danych relacyjnych AnyDB integruje w tym samym procesie runtime funkcji bezserwerowych, rozproszone zadania okresowe oraz infrastrukturę komunikacji i nazw domenowych powszechnie stosowaną w back-endzie stron internetowych.

## Warstwa runtime'u funkcji bezserwerowych

Zintegrowano otwartoźródłowy silnik Cloudflare [workerd](https://github.com/cloudflare/workerd) jako runtime funkcji bezserwerowych, obsługujący bezpośrednie uruchamianie kodu JavaScript i WebAssembly, co pozwala agentom i developerom wdrażać logikę biznesową bezpośrednio obok danych.

- Bezpośrednie połączenia w tym samym procesie z bazą danych, magazynem obiektów i pocztą:

  Funkcje działają w ramach tej samej infrastruktury usług AnyDB. Dzięki wbudowanym bindingom mają bezpośredni dostęp do bazy danych organizacji (w trybie tylko do odczytu lub odczytu-zapisu), bucketów magazynu obiektów oraz funkcji wysyłania poczty.

  Kod biznesowy nie musi już składać zewnętrznych stringów połączeniowych ani zestawu kluczy API do usług trzecich, co jednocześnie eliminuje dodatkowe opóźnienia wynikające z przechodzenia przez bramki sieci zewnętrznej.

  Obejmuje również zarządzanie kluczami szyfrującymi, standardowe żądania `fetch` oraz kontrolę polityki sieciowej dla ruchu wychodzącego.

- Atomowe publikowanie i wyzwalanie zdarzeń transakcyjnych:

  Pakiety kodu są publikowane i przełączane atomowo za pomocą rejestru wersji; podczas wdrażania automatycznie synchronizowane są powiązane konfiguracje zadań okresowych.

  Wbudowany mechanizm wyzwalania zdarzeń oparty na outboxie transakcji bazy danych: przy zapisie danych biznesowych w tej samej transakcji rejestrowane są zdarzenia wyzwalające, co gwarantuje ścisłą spójność między commitem danych a uruchomieniem funkcji; nieudane dostarczenia są automatycznie ponawiane według strategii exponential backoff.

- Izolacja wielu tenantów i ograniczenia zasobów:

  Uruchamiane w izolowanej piaskownicy V8, z kontrolą liczby równoległych instancji per rdzeń oraz limitami pamięci dla pojedynczej instancji (domyślnie 64 MB) i czasu wykonania pojedynczego uruchomienia (domyślnie 30 s), co zapobiega przytłoczeniu węzła przez nieprawidłowe skrypty.

## Warstwa zadań okresowych

Zjednoczona warstwa harmonogramowania oparta na rozproszonym magazynie klucz–wartość; pojedynczy silnik obsługuje zarówno okresowe zadania bazy danych, jak i zaprogramowane wywoływanie funkcji bezserwerowych — bez konieczności osobnego wdrażania zewnętrznego systemu harmonogramowania.

- Kompatybilność z `pg_cron` i harmonogramowaniem międzyusługowym:

  Wbudowana kompatybilność z `pg_cron` 1.6 wewnątrz bazy danych: zarządzanie okresowymi i jednorazowymi zadaniami za pomocą standardowego SQL oraz przeglądanie historii wykonania.

  Ten sam silnik harmonogramowania obsługuje również zaprogramowane bezpośrednie uruchamianie funkcji bezserwerowych lub strumieni zdarzeń — idealny do regularnego czyszczenia danych, zaprogramowanego generowania raportów zbiorczych oraz zaprogramowanego wywoływania agentów.

- Rozproszone zapobieganie ponownemu uruchomieniu i samonaprawa po awarii:

  Stan harmonogramu jest utrwalany w rozproszonych shardach klucz–wartość; wykonanie przyznawane jest za pomocą barierek epoki shardu i leases zadań (domyślnie 30 s).

  Każde zlecenie do wykonania w danym momencie jest przyznawane dokładnie raz uprawnionemu węzłowi głównemu; gdy węzeł wykonujący ulegnie awarii, po wygaśnięciu lease'a pozostałe węzły automatycznie przejmują wykonanie — zadanie nie zostanie pominięte ani wykonane ponownie.

- Wywoływanie oparte na zdarzeniach i kontrola współbieżności:

  Pętla harmonogramowania śpi precyzyjnie do najwcześniejszego terminu wygaśnięcia i natychmiast reaguje na zapis nowego zadania lub przełączenie shardu, eliminując zbędne zużycie CPU przez częsty pusty polling; jednocześnie limituje maksymalną współbieżność na węźle, zapobiegając przytłoczeniu systemów docelowych przez masowe wywołania.

## Poczta, certyfikaty i rozwiązywanie nazw domen

Zaprojektowane dla scenariusza «uruchom kompletną stronę jednym poleceniem»: na żądanie aktywuje się brakującą infrastrukturę sieciową i komunikacyjną typową dla back-endu stron internetowych, współdzieląc ten sam magazyn danych i system uprawnień wielodzierżawczych:

- Usługa pocztowa: na żądanie aktywowane są funkcje odbierania (inbound) i wysyłania (outbound) wiadomości, z możliwością integracji z funkcjami bezserwerowymi do przetwarzania e-maili.
- Automatyczne zarządzanie certyfikatami: scentralizowana weryfikacja, przechowywanie i dystrybucja certyfikatów TLS dla domen, upraszczająca administrację HTTPS w środowisku wielodomenowym.
- Autorytatywne rozwiązywanie nazw domen: wbudowana autorytatywna usługa DNS (UDP/TCP), która wraz z bazą danych i magazynem obiektów pozwala w pełni hostować strony internetowe w jednym miejscu.

## Kolejne kroki

- [Przegląd architektury](./overview.md): omówienie struktury warstwowej, zarządzania wielodzierżawczego i mechanizmów integracji poszczególnych warstw.
- [Środowisko developerskie](../deploy/dev.md): szybkie uruchomienie jednego węzła za pomocą Dockera.
- [Referencja plików konfiguracyjnych](../deploy/config.md): dokumentacja konfiguracji `worker.nt`, `cron.nt`, `mail.nt` i `dns.nt`.
- [Aktywacja i wdrożenie runtime'u funkcji](../fn/provision.md): publikowanie funkcji, konfiguracja wyrażenia harmonogramu i zarządzanie kluczami.
- [Rozwiązywanie nazw domen](../dns/provision.md): strefy autorytatywne, rekordy i dynamicznie syntetyzowane rekordy.
- [Automatyzacja certyfikatów](../cert/provision.md): automatyczne wydawanie, odnawianie i hot-reload bez restartu.
- [Usługa pocztowa](../mail/provision.md): aktywacja usługi pocztowej, weryfikacja domeny i konfiguracja konta routującego.
