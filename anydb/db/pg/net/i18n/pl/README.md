# anydb_pg_net

Warstwa dostępu sieciowego anydb: każdy rdzeń roboczy hio niezależnie nasłuchuje gniazd TCP i domenowych Unix, realizuje negocjację uruchomienia PostgreSQL oraz aktualizację TLS, a także udostępnia wielokrotnie wykorzystywane strumienie kadrowane, trasowanie anulowań między rdzeniami oraz możliwość eleganckiego wyłączenia.

Jednordzeniowe środowisko uruchomieniowe oparte na [hio](https://atomgit.com/net3/hio); ścieżki gorące nie współdzielą żadnego stanu między wątkami. Wyłączenie jest sterowane nasłuchiwaniem sygnałów i rozgłaszaniem zamknięcia z zerowym buforem — bez potrzeby okresowego odpytywania.

## Funkcje

- Każdy rdzeń nasłuchuje pod tym samym adresem TCP za pomocą `bind_reused`; jądro rozdziela połączenia do kolejek poszczególnych rdzeni. Ten sam interfejs obsługuje również lokalne gniazda w postaci `/tmp/.s.PGSQL.<port>`.
- Pakiet uruchomieniowy akceptuje dowolną wersję podrzędną starszej wersji głównej 3; wersje podrzędne wyższe niż 3.2 są przekazywane serwerowi do obsługi wstecznej, który wyśle `NegotiateProtocolVersion`. Warstwa transportowa nie odrzuca ich z góry.
- `SSLRequest` jest aktualizowany na miejscu do [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); połączenia współdzielą pulę buforów `NetCore::shared_pool()` poszczególnych rdzeni.
- Gdy pierwszy bajt wynosi `0x16`, oznacza to bezpośrednie TLS (`sslnegotiation=direct`): najpierw wykonuje się podejrzenie (peek), dzięki czemu bajty te pozostają w kolejce odbiorczej jądra; warstwa TLS odczytuje ClientHello bezpośrednio, bez składania prefiksu ani oczekiwania na `SSLRequest`.
- Po włączeniu funkcji `tls` w `hio` ruch jest obsługiwany przez kTLS: po zakończeniu uzgadniania klucze ruchu są przekazywane jądru, a stan TLS w przestrzeni użytkownika jest zerowany; zgłaszane przez jądro `-EIO` na granicy rekordów (w odpowiedzi na `close_notify` po drugiej stronie) jest normalizowane do czystego EOF.
- `NetCfg::tls_mode` udostępnia `Disabled`, `Allow` i `Require`: gdy nie skonfigurowano certyfikatu, `Allow` jest obniżany do `Disabled`, co umożliwia uruchomienie bez certyfikatów; w przypadku tekstu jawnego `StartupMessage` tryb `Require` zwraca SQLSTATE `28000`.
- Certyfikaty TLS są wymieniane na gorąco na rdzeniu za pomocą `TlsAcceptorSlot`; SIGHUP powoduje ponowne odczytanie plików, a trwające uzgadnianie nadal korzysta ze starych certyfikatów.
- `PgStream` pożycza blok o rozmiarze 4 KiB z puli buforów tylko przy pierwszym odczycie; zwykłe kadry nie są kopiowane. W stanie bezczynności nie utrzymuje żadnych buforów odczytu ani zapisu; oczekiwanie w bezczynności obejmuje jedynie `AsyncReadable::readable()`, a przekroczenie czasu nie anuluje trwającego `io.read`.
- Zarówno połączenia w tekście jawnym, jak i połączenia kTLS można odwodnić do `IdleState` za pomocą `into_idle` i odłożyć w `hio::idle::IdleTcpSet`; `from_idle` wznawia dalsze odczyty i zwraca `WouldBlock`, gdy w buforze wciąż jeszcze są bajty. Pierwszy odczyt w tekście jawnym przechodzi przez `recv_managed()`.
- `CancelHub` kieruje `CancelReq` do rdzenia sesji za pomocą `pid % core_cnt`; `CancelRegistry` przechowuje jedynie 16-bajtowy MAC z kluczem, a `derive_cancel_secret` bezstanowo wyprowadza klucz z `pid`, numeru generacji połączenia i wersji protokołu.
- `Shutdown` jest budzony przez `watch_shutdown_with` oraz rozgłaszanie zamknięcia z `hio::chan`; `wait()` nie używa interwału odpytywania.
- Klient ujednolicił logikę nawiązywania połączeń `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` zapewnia połączenia wychodzące replikacji logicznej.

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
    // Gdy nie ma danych do odczytu, natychmiast odpisz z powrotem, aby uniknąć opóźnionego potwierdzenia.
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

W przypadku środowiska wielordzeniowego użyj `#[hio::main(core_cnt = 2, mode = "each")]`; każdy rdzeń wykonuje tę samą logikę powiązania, aby współdzielić adres. Pełny przykład znajduje się w `examples/echo.rs`.

## API

### Nasłuchiwanie

- `Listener::bind_tcp`: powiązanie z TCP za pomocą `bind_reused`; wiele rdzeni może powiązać się z tym samym adresem.
- `Listener::bind_uds`: powiązanie z gniazdem domenowym Unix; `uds_path(port)` generuje domyślną ścieżkę PostgreSQL.
- `Listener::accept`: przyjmuje połączenie i w razie potrzeby kończy negocjacje `SSLRequest`/TLS, zwracając `Incoming::Conn` lub `Incoming::Cancel`.
- `Listener::serve`: sekwencyjne przetwarzanie poszczególnych sesji; sesje współbieżne są jednolicie przydzielane do `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje kanały kadrowane, TLS, `TlsMode`, trasowanie anulowań, limit czasu uruchomienia oraz `TCP_NODELAY` (domyślnie włączone); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` odpowiadają odpowiednio `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT`, a domyślnie wszystkie są wyłączone — jeśli backend nie obsługuje danej opcji, rejestrowany jest jedynie dziennik debugujący, bez przerywania przyjmowania połączeń; `effective_tls_mode` raportuje faktycznie obowiązującą strategię.
- Nasłuchujący nie ustawia `SO_RCVBUF`/`SO_SNDBUF`; bufory odbiorcze i wysyłające pozostawia się automatycznemu dostrajaniu przez jądro.

### Sesje

- `Conn::read_startup`: odczyt pakietu uruchomieniowego.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: operacje wejścia/wyjścia na kadrach z typem.
- `PgStream::buffered_in`: liczba zbuforowanych, ale jeszcze nieprzetworzonych bajtów żądania.
- `PgStream::pending_out`: liczba bajtów odpowiedzi oczekujących na zapisanie.
- `Conn::into_idle` / `Conn::from_idle`: wyodrębnienie i przywrócenie stanu bezczynnego połączenia; gdy w buforze wysyłania lub odbioru pozostają jeszcze resztki danych, `PgStream::into_idle` zwraca `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tekst jawny, tryb mieszany i wymuszone TLS; `Require` odrzuca uruchomienie w tekście jawnym i mapuje je na `28000`.
- `TlsSource::pem` / `der`: źródło certyfikatu, obsługujące pliki PEM lub format DER generowany w czasie wykonania.
- `TlsAcceptorSlot::new` / `with_pool`: Tworzy akceptant TLS dla tego rdzenia, współdzieląc pulę buforów.
- `TlsAcceptorSlot::reload` / `install`: Przeładowuje lub zastępuje certyfikaty.
- `TlsAcceptorSlot::arm_reload`: Automatycznie wykonuje gorącą wymianę po otrzymaniu SIGHUP.

### Anulowanie i zamykanie

- `CancelReq`: POD o stałym rozmiarze, zawierający pid, długość klucza oraz 256-bajtowy bufor klucza; `new` weryfikuje rozmiar od 4 do 256 bajtów, a `secret_slice` zwraca poprawny prefiks.
- `CancelHub::new`: Tworzy bezblokową skrzynkę odbiorczą dla każdego rdzenia.
- `CancelHub::pid_for` / `owner_of` / `route`: Przydziela, lokalizuje i kieruje pełnym żądaniem `CancelReq` na podstawie pid; `route_u32` zapewnia kompatybilność ze starszymi wywołaniami o zerowym kluczu.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Rejestruje sesję na bieżącym rdzeniu, stosując weryfikację w czasie stałym; wpis przechowuje jedynie 16-bajtowy MAC; `register_u32` zapewnia kompatybilność ze starszymi wywołaniami.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Bezstanowo wyprowadza `CancelKey` z `pid`, `conn_epoch` oraz wersji protokołu; sesje bezczynne nie muszą przechowywać kluczy.
- `is_ktls_close_notify`: Wykrywa `EIO` na granicy rekordów kTLS.
- `serve_cancel`: Przetwarza żądania anulowania na rdzeniu, na którym znajduje się sesja; nieudana weryfikacja nie wyzwala `AbortToken`.
- `Shutdown`: Klonuje współdzielony zapadkę SIGINT/SIGTERM oraz rozgłoszenie zamknięcia; `wait` blokuje w sposób sterowany zdarzeniami, a `trigger` uruchamia go ręcznie.

### Klient

- `connect_tcp`: Happy Eyeballs v2 – najpierw rozwiązuje nazwę hosta, aby obsługiwać oba stosy sieciowe, a następnie naprzemiennie nawiązuje połączenia.
- `connect_uds`: Nawiązuje połączenie z lokalnym gniazdem.
- `dial`: Dokonuje równomiernego wyboru na podstawie `Endpoint`.
- `ReplCfg`, `PgReplClient`: Uruchamia się z opcją `replication=database`, stosuje uwierzytelnianie SCRAM-SHA-256 i opcjonalnie TLS w przestrzeni użytkownika (bez ekstrakcji kluczy); `start_replication` wysyła `START_REPLICATION` i przetwarza dane aż do `CopyBothResponse`, po czym następuje wymiana `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` umożliwia ponowne wykorzystanie tego samego kanału ramek do innych poleceń replikacji.

## Kluczowe rozwiązania projektowe

Bufory odczytu są wynajmowane z `BufPool`: pierwszy blok ma stały rozmiar 4 KiB; jeśli ramka dotrze w ramach jednego lub dwóch odczytów, jest bezpośrednio pożyczana bez kopiowania poszczególnych ramek. Ramki przekraczające limit puli 64 KiB są przekazywane do bufora na stercie, którego pojemność jest dwukrotnie zwiększana na podstawie bieżącego rozmiaru, a amortyzowana złożoność odczytu wynosi O(n); po całkowitym zużyciu bufor zawierający więcej niż 4 bloki odczytu jest zwalniany. Bufory zapisu są zwracane natychmiast po zatwierdzeniu, a połączenia bezczynne nie przechowują żadnych buforów w przestrzeni użytkownika.

Zapisy są grupowane w partie na poziomie ramek. Gdy partia przekroczy pojemność pierwszego segmentu, tworzony jest drugi segment, zamiast kopiować cały pierwszy segment do większego bufora; operacja zatwierdzenia przekazuje oba segmenty za pomocą `hio_buf::IoPair` do pojedynczego wywołania `writev`, dzięki czemu responsy potokowe zazwyczaj wymagają tylko jednego wywołania systemowego.

Konfiguracja TLS jest trzymana przez rustls w typie `Arc` — to jedyna granica współdzielenia w tym crate; po nawiązaniu połączenia każdy rdzeń utrzymuje wyłącznie `Rc<TlsAcceptor>` i `Rc<BufPool>`

Żądanie anulowania może trafić do dowolnego rdzenia; `CancelHub` wybiera skrzynkę odbiorczą wyłącznie na podstawie pid, nie wprowadzając żadnych blokad. Docelowy rdzeń weryfikuje 16-bajtowy MAC lub klucz pochodny za pomocą porównania o stałym czasie i dopiero po pomyślnej weryfikacji powiadamia sesję przez `AbortSource` tego rdzenia

Bezpośrednie TLS używa `MSG_PEEK` do sondowania pojedynczego bajtu bez zużywania kolejki odbiorczej; uzgadnianie, uwierzytelnianie i ramki replikacji współdzielą ten sam `PgStream` oraz pulę buforów per rdzeń
