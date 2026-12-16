# anydb_pg_net

Warstwa dostępu sieciowego anydb: każdy rdzeń roboczy hio niezależnie nasłuchuje gniazd TCP i gniazd domeny Unix, realizuje negocjację uruchamiania PostgreSQL oraz aktualizację TLS i zapewnia ponownie używalne strumienie ramkowe, przekierowanie anulowań między rdzeniami oraz łagodne wyłączenie.

Czas uruchomienia jednordzeniowy oparty na [hio](https://atomgit.com/net3/hio); ścieżki gorące nie dzielą stanu między wątkami. Wyłączenie jest sterowane przez nasłuchiwanie sygnałów i rozgłaszanie zamknięcia z zerowym buforem — bez okresowego odpytywania.

## Funkcje

- Każdy rdzeń nasłuchuje na tym samym adresie TCP za pomocą `bind_reused`; jądro rozprowadza połączenia do kolejek przypisanych do poszczególnych rdzeni. Ten sam interfejs obsługuje również gniazda lokalne w formacie `/tmp/.s.PGSQL.<port>`.
- Pakiet startowy akceptuje dowolną wersję minor w ramach wersji głównej 3; wersje minor wyższe niż 3.2 są przekazywane serwerowi do obsługi fallback, który wysyła `NegotiateProtocolVersion`. Warstwa transportowa nie odrzuca połączenia na wczesnym etapie.
- `SSLRequest` wykonuje aktualizację w miejscu do [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); połączenia współdzielą pulę buforów `NetCore::shared_pool()` przypisaną do danego rdzenia.
- Gdy pierwszy bajt to `0x16`, obowiązuje bezpośrednie TLS (`sslnegotiation=direct`): najpierw wykonuje się podgląd (peek), aby bajty pozostały w kolejce odbiorczej jądra; warstwa TLS odczytuje ClientHello bezpośrednio, bez szywania prefiksu ani oczekiwania na `SSLRequest`.
- Po włączeniu funkcji `tls` w `hio`, ruch przechodzi przez kTLS: po zakończeniu negocjacji klucze sesji są przekazywane do jądra, a stan TLS w przestrzeni użytkownika jest zerowany; `-EIO` zgłaszane przez jądro na granicach rekordów (odpowiednik `close_notify` od strony przeciwnej) jest normalizowane do czystego EOF.
- `NetCfg::tls_mode` oferuje tryby `Disabled`, `Allow` i `Require`: gdy nie skonfigurowano certyfikatu, tryb `Allow` jest obniżany do `Disabled`, umożliwiając uruchomienie bez certyfikatów; tryb `Require` zwraca SQLSTATE `28000` dla niezaszyfrowanego `StartupMessage`.
- Certyfikaty TLS są wymieniane dynamicznie (hot-swap) dla każdego rdzenia za pomocą `TlsAcceptorSlot`; sygnał SIGHUP wywołuje ponowne odczytanie pliku, podczas gdy trwające negocjacje są kontynuowane ze starym certyfikatem.
- `PgStream` pożycza blok o rozmiarze 4 KiB z puli buforów tylko przy pierwszym odczycie; zwykłe ramki nie są kopiowane. W stanie bezczynności nie są utrzymywane bufora odczytu ani zapisu; oczekiwanie w stanie bezczynności obejmuje wyłącznie `AsyncReadable::readable()`, a przekroczenie czasu nie anuluje trwającego `io.read`.
- Zarówno połączenia niezaszyfrowane, jak i kTLS mogą zostać zamrożone w `IdleState` za pomocą `into_idle` i zaparkowane w `hio::idle::IdleTcpSet`; `from_idle` wznawia kolejne odczyty i zwraca `WouldBlock`, gdy w buforze pozostają bajty. Pierwszy odczyt niezaszyfrowany przechodzi przez `recv_managed()`.
- `CancelHub` kieruje `CancelReq` do rdzenia sesji przez `pid % core_cnt`; `CancelRegistry` przechowuje wyłącznie 16-bajtową, kluczowaną MAC, a `derive_cancel_secret` wyprowadza klucze niezależnie od stanu na podstawie `pid`, pokolenia połączenia i wersji protokołu.
- `Shutdown` jest wybudzany przez `watch_shutdown_with` oraz sygnał zamknięcia kanału `hio::chan`; `wait()` nie używa interwału odpytywania.
- Klient unifikuje nawiązywanie połączeń przez `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` zapewnia połączenia wyjściowe do logicznej replications.

## Użycie

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Przesyła z powrotem każdy kadr protokołu po kadrze startowej.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Natychmiast zapisuje odpowiedź, gdy nie ma oczekujących odczytów, unikając opóźnionego ACK.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

Dla środowisk wykonawczych wielordzeniowych użyj `#[hio::main(core_cnt = 2, mode = "each")]`; każdy rdzeń wykonuje tę samą logikę wiązania, aby współdzielić adres. Pełny przykład znajduje się w `examples/echo.rs`.

## API

### Nasłuchiwanie

- `Listener::bind_tcp`: wiąże TCP przez `bind_reused`; wiele rdzeni może wiązać ten sam adres.
- `Listener::bind_uds`: wiąże gniazdo domeny Unix; `uds_path(port)` zwraca domyślną ścieżkę PostgreSQL.
- `Listener::accept`: przyjmuje połączenie i w razie potrzeby kończy negocjacje `SSLRequest`/TLS, zwracając `Incoming::Conn` lub `Incoming::Cancel`.
- `Listener::serve`: obsługuje każdą sesję inline; współbieżne sesje są jednolicie kierowane do `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje kanały kadrów, TLS, `TlsMode`, kierowanie anulacji, limit czasu startu oraz `TCP_NODELAY` (włączone domyślnie); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` odpowiadają odpowiednio `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT`, wszystkie domyślnie wyłączone—if backend nie obsługuje danej opcji, zapisywany jest log debugowania bez przerywania akceptacji; `effective_tls_mode` raportuje rzeczywistą politykę wymuszania.
- Słuchacze nie ustawiają `SO_RCVBUF`/`SO_SNDBUF`; bufory odbioru i wysyłki pozostawia się automatycznej regulacji jądra.

### Sesje

- `Conn::read_startup`: odczytuje pakiet startowy.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typowane operacje wejścia/wyjścia na klatkach.
- `PgStream::buffered_in`: liczba bajtów żądań zbuforowanych, ale jeszcze nieprzetworzonych.
- `PgStream::pending_out`: liczba bajtów odpowiedzi oczekujących na opróżnienie bufora.
- `Conn::into_idle` / `Conn::from_idle`: dezhydratacja i przywracanie połączeń w stanie bezczynności; `PgStream::into_idle` zwraca `Error::IdleWouldBlock`, gdy w buforach wysyłki lub odbioru wciąż znajdują się dane.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: komunikacja w tekście jawnym, mieszana oraz wymuszona TLS; `Require` odrzuca start w tekście jawnym i odpowiada kodowi `28000`.
- `TlsSource::pem` / `der`: źródło certyfikatu, obsługujące pliki PEM lub format DER generowany w czasie wykonania.
- `TlsAcceptorSlot::new` / `with_pool`: tworzy akceptor dla tego rdzenia, współdzieląc pulę buforów.
- `TlsAcceptorSlot::reload` / `install`: przeładowuje lub zastępuje certyfikat.
- `TlsAcceptorSlot::arm_reload`: automatyczna wymiana na gorąco po otrzymaniu sygnału SIGHUP.

### Anulowanie i zamykanie

- `CancelReq`: stałowyrazowy typ POD zawierający identyfikator procesu, długość klucza oraz 256-bajtowy bufor klucza; `new` weryfikuje zakres od 4 do 256 bajtów, a `secret_slice` zwraca poprawny prefiks.
- `CancelHub::new`: tworzy wolną od blokad skrzynkę odbiorczą dla każdego rdzenia.
- `CancelHub::pid_for` / `owner_of` / `route`: alokuje, lokalizuje i kieruje pełne żądanie `CancelReq` na podstawie identyfikatora procesu; `route_u32` jest kompatybilne ze starszymi wywołaniami z zerowym kluczem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: rejestruje sesję na tym rdzeniu z weryfikacją o stałym czasie wykonania; wpisy przechowują jedynie 16-bajtowy skrót MAC; `register_u32` jest kompatybilne ze starszymi wywołaniami.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bezstanowo wyprowadza `CancelKey` na podstawie `pid`, `conn_epoch` oraz wersji protokołu; sesje w stanie bezczynności nie muszą przechowywać kluczy.
- `is_ktls_close_notify`: wykrywa `EIO` na granicach rekordów kTLS.
- `serve_cancel`: przetwarza żądania anulowania na rdzeniu, na którym znajduje się sesja; błędy weryfikacji nie powodują wyzwolenia `AbortToken`.
- `Shutdown`: klonuje współdzielony mechanizm blokady SIGINT/SIGTERM oraz rozgłoszenie zamykania; `wait` blokuje w trybie zdarzeniowym, a `trigger` inicjuje zamknięcie ręcznie.

### Klient

- `connect_tcp`: Happy Eyeballs v2, najpierw rozwiązuje nazwę hosta dla stosu podwójnego, a następnie przeplata połączenia.
- `connect_uds`: łączy się z lokalnym gniazdem.
- `dial`: wybiera punkt końcowy losowo na podstawie `Endpoint`.
- `ReplCfg`, `PgReplClient`: początkowo `replication=database`, uwierzytelnianie SCRAM-SHA-256, opcjonalny TLS w przestrzeni użytkownika (bez ekstrakcji kluczy); `start_replication` wysyła `START_REPLICATION` i przetwarza do `CopyBothResponse`, a następnie wymienia `XLogData`, `PrimaryKeepalive` oraz `StandbyStatusUpdate`; `stream_mut` pozwala innym poleceniom replikacji ponownie wykorzystać ten sam kanał ramek.

## Kluczowe elementy projektu

Bufory odczytu są dzierżawione z `BufPool`: pierwszy blok ma stały rozmiar 4 KiB, a gdy ramka przybywa w ciągu jednego lub dwóch odczytów, jest pożyczana bezpośrednio, bez kopiowania na ramkę. Ramki przekraczające limit puli 64 KiB przechodzą na bufor na stercie, którego pojemność podwaja się w oparciu o bieżący rozmiar, a odczyty mają amortyzowany koszt O(n); po całkowitym zużyciu bufory większe niż 4 bloki odczytu są zwalniane. Bufory zapisu są zwracane natychmiast po wyczyszczeniu, a bezczynne połączenia nie przechowują buforów w przestrzeni użytkownika.

Zapisy są grupowane w partie na ramkę. Gdy partia przekracza pojemność pierwszego segmentu, otwierany jest drugi segment zamiast kopiowania całego pierwszego segmentu do większego bufora; operacja wyczyszczania przekazuje oba segmenty do pojedynczego wywołania `writev` za pomocą `hio_buf::IoPair`, dzięki czemu odpowiedzi potokowe zazwyczaj skutkują jednym wywołaniem systemowym.

Konfiguracje TLS są przechowywane przez rustls za pośrednictwem `Arc` — jedynej wspólnej granicy w tym pakiecie; po nawiązaniu połączenia każdy rdzeń przechowuje jedynie `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Żądania anulowania mogą trafić na dowolny rdzeń; `CancelHub` wybiera skrzynkę odbiorczą wyłącznie na podstawie PID, bez wprowadzania blokad. Rdzeń docelowy weryfikuje 16-bajtowy MAC lub klucz pochodny za pomocą porównania o stałym czasie, a dopiero po pozytywnej weryfikacji `AbortSource` danego rdzenia powiadamia sesję.

Bezpośredni TLS wykorzystuje `MSG_PEEK` do sprawdzenia pojedynczego bajtu bez konsumowania kolejki odbiorczej; uzgadnianie, uwierzytelnianie oraz ramki replikacji ponownie wykorzystują ten sam `PgStream` i pulę buforów na rdzeń.
