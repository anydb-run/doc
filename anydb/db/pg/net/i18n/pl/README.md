# anydb_pg_net

Warstwa dostępowania do sieci anydb: każdy rdzeń roboczy hio niezależnie nasłuchuje gniazd TCP i Unix domain socket, wykonuje negocjację inicjalizacji PostgreSQL oraz eskalację TLS, a także zapewnia ponownie używalne strumienie z fragmentacją, trasowanie anulowania między rdzeniami i eleganckie wyłączenie.

Jednordzeniowe środowisko uruchomieniowe oparte na [hio](https://atomgit.com/net3/hio); ścieżka gorąca nie udostępnia stanu między wątkami. Wyłączenie jest sterowane przez obserwację sygnału i rozgłoszenie zamknięcia z zerowym buforem, bez cyklicznego odpytywania.

## Funkcje

- Każdy rdzeń nasłuchuje na tym samym adresie TCP za pomocą `bind_reused`; jądro rozdziela połączenia między kolejki poszczególnych rdzeni. Ten sam zestaw interfejsów obsługuje również lokalne gniazda w formacie `/tmp/.s.PGSQL.<port>`.
- Pakiet inicjalizacyjny akceptuje dowolną wersję podrzędną wersji głównej 3; wersje podrzędne wyższe niż 3.2 są przekazywane do wycofania po stronie serwera, który wysyła `NegotiateProtocolVersion`; warstwa transportowa nie odrzuca ich z góry.
- `SSLRequest` jest eskalowany na miejscu do [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); połączenie współdzieli pulę buforów `NetCore::shared_pool()` danego rdzenia.
- Gdy pierwszy bajt wynosi `0x16`, przetwarzanie odbywa się w trybie bezpośredniego TLS (`sslnegotiation=direct`): najpierw wykonuje się sondowanie peek, bajty pozostają w kolejce odbiorczej jądra, a warstwa TLS odczytuje bezpośrednio ClientHello — bez konieczności składania prefiksu ani oczekiwania na `SSLRequest`.
- Po włączeniu funkcji `tls` w `hio` stosowany jest kTLS: po zakończeniu uzgadniania klucz szyfrujący ruch jest przekazywany do jądra, a stan TLS w przestrzeni użytkownika jest zerowany; zgłaszane na granicach rekordów `-EIO` (odpowiednik `close_notify` po drugiej stronie) jest normalizowane do zwykłego EOF.
- `NetCfg::tls_mode` oferuje tryby `Disabled`, `Allow` i `Require`: gdy nie skonfigurowano certyfikatu, `Allow` przechodzi w `Disabled`, co umożliwia uruchomienie bez certyfikatów; `Require` zwraca SQLSTATE `28000` dla niezaszyfrowanego `StartupMessage`.
- Certyfikaty TLS są aktualizowane w locie na pojedynczym rdzeniu za pomocą `TlsAcceptorSlot`; sygnał SIGHUP wywołuje ponowne wczytanie plików, a trwające uzgadnianie nadal korzysta z poprzedniego certyfikatu.
- `PgStream` wypożycza blok 4 KiB z puli buforów dopiero przy pierwszym odczycie; normalne ramki nie są kopiowane. W stanie bezczynności nie utrzymuje buforów odczytu ani zapisu, a oczekiwanie bezczynności obejmuje wyłącznie `AsyncReadable::readable()`; przekroczenie limitu czasu nie anuluje trwającego `io.read`.
- Połączenia w tekście jawnym i kTLS można odwodnić do `IdleState` za pomocą `into_idle` i zaparkować w `hio::idle::IdleTcpSet`; `from_idle` wznawia dalsze odczyty, a gdy w buforze pozostają bajty, zwraca `WouldBlock`. Pierwszy odczyt w tekście jawnym odbywa się przez `recv_managed()`.
- `CancelHub` kieruje `CancelReq` do rdzenia, na którym znajduje się sesja, zgodnie z regułą `pid % core_cnt`; `CancelRegistry` przechowuje wyłącznie 16-bajtowy MAC z kluczem, a `derive_cancel_secret` pozwala na bezstanowe wyprowadzanie klucza na podstawie `pid`, generacji połączenia i wersji protokołu.
- `Shutdown` jest wybudzany przez `watch_shutdown_with` oraz rozgłoszenie zamknięcia `hio::chan`; `wait()` nie ustawia odstępu odpytywania.
- Po stronie klienta połączenia nawiązywane są jednolicie przez `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` zapewnia wychodzące połączenia do logicznej replikacji.

## Użycie

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Odbija każdą ramkę protokołu po pakiecie inicjalizacyjnym.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Gdy nie ma oczekujących żądań do odczytu, odpowiedź jest natychmiast wysyłana, aby uniknąć opóźnienia ACK.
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

W środowisku wielordzeniowym stosuje się `#[hio::main(core_cnt = 2, mode = "each")]`; każdy rdzeń wykonuje tę samą logikę powiązania, co umożliwia ponowne wykorzystanie adresu. Pełny przykład znajduje się w `examples/echo.rs`.

## Interfejsy

### Nasłuchiwanie

- `Listener::bind_tcp`: wiąże TCP za pomocą `bind_reused`; wiele rdzeni może wiązać się z tym samym adresem.
- `Listener::bind_uds`: wiąże gniazdo Unix domain socket; `uds_path(port)` zwraca domyślną ścieżkę PostgreSQL.
- `Listener::accept`: przyjmuje połączenia i w razie potrzeby wykonuje negocjację `SSLRequest`/TLS; zwraca `Incoming::Conn` lub `Incoming::Cancel`.
- `Listener::serve`: obsługuje każdą sesję inline; współbieżne sesje są jednolicie przekazywane do harmonogramu `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje kanały ramek, TLS, `TlsMode`, trasowanie anulowania, limit czasu inicjalizacji oraz `TCP_NODELAY` (domyślnie włączone); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` mapują się odpowiednio na `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT` — domyślnie wyłączone; gdy backend nie obsługuje danej opcji, rejestrowany jest wyłącznie log debugowania, bez przerywania przyjmowania połączeń; `effective_tls_mode` określa faktycznie stosowaną strategię.
- Nasłuchiwanie nie ustawia `SO_RCVBUF`/`SO_SNDBUF`; buforowanie odbioru i wysyłania jest pozostawiane automatycznej optymalizacji jądra.

### Sesje

- `Conn::read_startup`: odczytuje pakiet inicjalizacyjny.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typowane operacje odczytu i zapisu ramek.
- `PgStream::buffered_in`: liczba bajtów żądań zbuforowanych, ale jeszcze nieprzetworzonych.
- `PgStream::pending_out`: liczba bajtów odpowiedzi oczekujących na flush.
- `Conn::into_idle` / `Conn::from_idle`: odwodnienie i przywrócenie połączenia w stanie bezczynności; `PgStream::into_idle` zwraca `Error::IdleWouldBlock`, gdy nadal istnieją buforowane dane do wysłania lub odebrania.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tryby — tekst jawny, mieszany i wymuszony TLS; `Require` odrzuca inicjalizację w tekście jawnym i mapuje błąd na `28000`.
- `TlsSource::pem` / `der`: źródło certyfikatów, obsługuje pliki PEM lub generowane w czasie działania DER.
- `TlsAcceptorSlot::new` / `with_pool`: tworzy akceptor dla bieżącego rdzenia z współdzieloną pulą buforów.
- `TlsAcceptorSlot::reload` / `install`: ponownie wczytuje lub zastępuje certyfikaty.
- `TlsAcceptorSlot::arm_reload`: automatyczna gorąca wymiana po SIGHUP.

### Anulowanie i wyłączenie

- `CancelReq`: POD o stałej długości, zawierający pid, długość klucza oraz 256-bajtowy bufor klucza; `new` weryfikuje zakres od 4 do 256 bajtów, a `secret_slice` pobiera ważny prefiks.
- `CancelHub::new`: tworzy bezblokową skrzynkę odbiorczą dla każdego rdzenia.
- `CancelHub::pid_for` / `owner_of` / `route`: przypisuje, lokalizuje i przekierowuje pełny `CancelReq` na podstawie pid; `route_u32` zapewnia kompatybilność ze starszymi wywołaniami o zerowym kluczu.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: rejestracja sesji na bieżącym rdzeniu i weryfikacja w stałym czasie; wpis przechowuje tylko 16-bajtowy MAC; `register_u32` zapewnia kompatybilność ze starszymi wywołaniami.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bezstanowe wyprowadzanie `CancelKey` na podstawie `pid`, `conn_epoch` i wersji protokołu; puste sesje nie muszą przechowywać klucza.
- `is_ktls_close_notify`: rozpoznaje `EIO` na granicy rekordu kTLS.
- `serve_cancel`: obsługuje żądanie anulowania na rdzeniu, na którym znajduje się sesja; nieudana weryfikacja nie wyzwala `AbortToken`.
- `Shutdown`: klonuje współdzielony przycisk SIGINT/SIGTERM i rozgłoszenie zamknięcia; `wait` czeka sterowane zdarzeniami, a `trigger` uruchamia ręcznie.

### Klient

- `connect_tcp`: Happy Eyeballs v2; najpierw dwustopniowe rozwiązywanie nazw, potem naprzemienne testy łączności.
- `connect_uds`: nawiązywanie połączenia z lokalnym gniazdem.
- `dial`: jednolity wybór na podstawie `Endpoint`.
- `ReplCfg`, `PgReplClient`: uruchamiane z opcją `replication=database`, uwierzytelnianie SCRAM-SHA-256, opcjonalnie TLS w przestrzeni użytkownika (bez włączania ekstrakcji kluczy); `start_replication` wysyła `START_REPLICATION` i obsługuje dane do `CopyBothResponse`, po czym wymienia `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` umożliwia innym poleceniom replikacji współdzielenie tego samego kanału ramek.

## Kluczowe założenia projektowe

Bufor odczytu jest pożyczany z `BufPool`: pierwszy blok ma stały rozmiar 4 KiB — gdy ramka dociera w ciągu jednego lub dwóch odczytów, jest pożyczana bezpośrednio, bez kopiowania ramka po ramce. Ramki przekraczające limit puli 64 KiB są przenoszone do bufora na stercie, którego pojemność jest podwajana względem bieżącego rozmiaru; odczyt ma amortyzowany koszt O(n). Po pełnym zużyciu bufora, który przekroczył 4 bloki odczytu, jest zwalniany; bufor zapisu jest zwracany natychmiast po `flush`, a wolne połączenia nie zajmują buforów w przestrzeni użytkownika.

Strona zapisu gromadzi dane partiami per ramka. Gdy partia przekroczy pojemność pierwszego segmentu, tworzony jest drugi segment — pierwszy segment nie jest już kopiowany w całości do większego bufora. `flush` przekazuje oba segmenty za pomocą `hio_buf::IoPair` do jednego wywołania `writev`, dzięki czemu odpowiedzi potokowe generują zwykle tylko jedno wywołanie systemowe.

Konfiguracja TLS jest trzana przez `rustls` w `Arc` — to jedyna wspólna granica w tym crate; po nawiązaniu połączenia każdy rdzeń przechowuje wyłącznie `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Żądanie anulowania może trafić na dowolny rdzeń; `CancelHub` wybiera skrzynkę odbiorczą wyłącznie na podstawie pid, nie wprowadzając blokad. Docelowy rdzeń weryfikuje 16-bajtowy MAC lub klucz pochodny porównaniem o stałym czasie; dopiero po pozytywnej walidacji `AbortSource` na tym rdzeniu powiadamia sesję.

Bezpośrednie TLS używa `MSG_PEEK`, by sondować tylko jeden bajt, nie zużywając kolejki odbiorczej; handshake, uwierzytelnianie i replikacja ramek korzystają z tej samej instancji `PgStream` oraz puli buforów per rdzeń.
