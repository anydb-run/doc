# anydb_pg_net

Vrstva síťového přístupu systému anydb: každé jádro pracovníka hio nezávisle naslouchá na TCP a Unixových doménových soketech, dokončuje vyjednávání o spuštění PostgreSQL a upgradu TLS a poskytuje znovu použitelné rámované proudy, směrování zrušení mezi jádry a plynulé vypnutí.

Jednojádrový runtime založený na [hio](https://atomgit.com/net3/hio); kritické cesty nesdílejí žádný stav mezi vlákny. Vypnutí je řízeno sledováním signálů a vysíláním oznámení o zavření bez vyrovnávací paměti — bez periodického dotazování.

## Funkce

- Každé jádro naslouchá na stejné TCP adrese pomocí `bind_reused`; jádro distribuuje připojení do front jednotlivých jader. Stejné rozhraní podporuje také lokální sokety ve tvaru `/tmp/.s.PGSQL.<port>`.
- Při zahájení je přijímána libovolná menší verze hlavní verze 3; menší verze nad 3.2 jsou předány serveru pro případ nouzového návratu, který odešle `NegotiateProtocolVersion`. Transportní vrstva odmítnutí neprovádí předčasně.
- `SSLRequest` se na místě upgraduje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); připojení sdílejí vyrovnávací zásobník `NetCore::shared_pool()` každého jádra.
- Je-li první bajt `0x16`, je aktivní přímé TLS (`sslnegotiation=direct`): nejprve se provede nahlédnutí, aby bajty zůstaly ve frontě přijímání jádra; vrstva TLS přečte ClientHello přímo, bez skládání předpony ani čekání na `SSLRequest`.
- Při povolené funkci `tls` v `hio` prochází provoz přes kTLS: po dokončení handshake jsou klíče provozu předány jádru a stav TLS v uživatelském prostoru je vynulován; `-EIO` hlášené jádrem na hranicích záznamů (peer `close_notify`) se normalizuje na čistý EOF.
- `NetCfg::tls_mode` nabízí `Disabled`, `Allow` a `Require`: není-li nakonfigurován žádný certifikát, `Allow` přechází do `Disabled`, což umožňuje spuštění bez certifikátu; `Require` vrací SQLSTATE `28000` pro nešifrovanou `StartupMessage`.
- TLS certifikáty lze za provozu měnit pro každé jádro prostřednictvím `TlsAcceptorSlot`; SIGHUP spouští opětovné načtení souboru, zatímco probíhající handshake pokračují se starým certifikátem.
- `PgStream` si vypůjčí 4 KiB blok z vyrovnávacího zásobníku pouze při prvním čtení; běžné rámce se nekopírují. V nečinném stavu se žádné čtecí ani zapisovací vyrovnávací paměte nedrží; čekání v nečinnosti obaluje pouze `AsyncReadable::readable()` a vypršení časovéhо limitu nezruší probíhající `io.read`.
- Jak nešifrovaná, tak kTLS připojení lze převést do `IdleState` pomocí `into_idle` a umístit do `hio::idle::IdleTcpSet`; `from_idle` obnoví následná čtení a vrátí `WouldBlock`, pokud ve vyrovnávací paměti zůstanou bajty. První nešifrované čtení prochází `recv_managed()`.
- `CancelHub` směruje `CancelReq` do jádra relace prostřednictvím `pid % core_cnt`; `CancelRegistry` ukládá pouze 16bytový MAC s klíčem a `derive_cancel_secret` odvozuje klíče bez stavu z `pid`, generace spojení a verze protokolu.
- `Shutdown` je probuzen funkcí `watch_shutdown_with` a vysíláním uzavření `hio::chan`; `wait()` nepoužívá žádné intervaly opakování.
- Klient sjednocuje volání `connect_tcp` (Happy Eyeballs v2) a `connect_uds`; `PgReplClient` poskytuje odchozí spojení pro logickou replikaci.

## Použití

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Po startovacím paketu odešle zpět každý protokolový rámec.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Pokud není čekající čtení, odešle odpověď okamžitě, čímž se vyhne zpožděnému ACK.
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

Pro běh na více jader použijte `#[hio::main(core_cnt = 2, mode = "each")]`; každé jádro spustí stejnou logiku vazby pro sdílení adresy. Úplný příklad najdete v `examples/echo.rs`.

## API

### Naslouchání

- `Listener::bind_tcp`: váže TCP pomocí `bind_reused`; více jader může vázat stejnou adresu.
- `Listener::bind_uds`: váže soket unixové domény; `uds_path(port)` vrátí výchozí cestu PostgreSQL.
- `Listener::accept`: přijme spojení a v případě potřeby dokončí vyjednávání `SSLRequest`/TLS, přičemž vrátí `Incoming::Conn` nebo `Incoming::Cancel`.
- `Listener::serve`: zpracovává každou relaci přímo; souběžné relace jsou rovnoměrně směrovány do `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje kanály rámeců, TLS, `TlsMode`, směrování zrušení, časový limit startu a `TCP_NODELAY` (výchozí zapnutí); `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` odpovídají `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT` (všechny výchoze vypnuty) – pokud backend danou možnost nepodporuje, zaznamená se ladící záznam bez přerušení přijímání; `effective_tls_mode` hlásí skutečně uplatňovanou zásadu.
- Posluchače nenastavují `SO_RCVBUF`/`SO_SNDBUF`; přijímací a odesílací vyrovnávací paměti jsou ponechány automatickému ladění jádra.

### Relace

- `Conn::read_startup`: načte startovní paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typované I/O rámů.
- `PgStream::buffered_in`: počet bajtů požadavků ve vyrovnávací paměti, které dosud nebyly spotřebovány.
- `PgStream::pending_out`: počet bajtů odpovědí čekajících na vyprazdnění.
- `Conn::into_idle` / `Conn::from_idle`: dehydratují a obnoví nečinná spojení; `PgStream::into_idle` vrací `Error::IdleWouldBlock`, pokud v odesílací nebo přijímací paměti zbývají data.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrovaný, smíšený a vynucený TLS; `Require` odmítá nešifrovaný start a mapuje se na `28000`.
- `TlsSource::pem` / `der`: zdroj certifikátu, podporující soubory PEM nebo DER vygenerované během běhu.
- `TlsAcceptorSlot::new` / `with_pool`: vytvoří akceptor pro toto jádro se sdíleným polem vyrovnávacích pamětí.
- `TlsAcceptorSlot::reload` / `install`: načte znovu nebo nahradí certifikát.
- `TlsAcceptorSlot::arm_reload`: automatická výměna za provozu po signálu SIGHUP.

### Zrušení a ukončení

- `CancelReq`: POD pevné velikosti nesoucí pid, délku klíče a 256bajtový buffer klíče; `new` validuje délku 4–256 bajtů, `secret_slice` vrací platný prefix.
- `CancelHub::new`: vytvoří pro každé jádro bezuzamknutí schránku.
- `CancelHub::pid_for` / `owner_of` / `route`: přidělí, lokalizuje a směruje kompletní `CancelReq` podle pid; `route_u32` je kompatibilní se staršími voláními s nulovým klíčem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: zaregistruje relaci na tomto jádře s validací v konstantním čase; záznamy ukládají pouze 16bajtový MAC; `register_u32` je kompatibilní se staršími voláními.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bezstavově odvozuje `CancelKey` z `pid`, `conn_epoch` a verze protokolu; nečinné relace nemusí ukládat klíče.
- `is_ktls_close_notify`: detekuje `EIO` na hranicích záznamů kTLS.
- `serve_cancel`: zpracovává žádosti o zrušení na jádře, kde relace pobývá; selhání validace nevyvolá `AbortToken`.
- `Shutdown`: klonuje sdílenou spínač SIGINT/SIGTERM a vysílání ukončení; `wait` blokuje do doručení události, `trigger` iniciuje ručně.

### Klient

- `connect_tcp`: Happy Eyeballs v2, nejprve vyřeší jméno hostitele pro obě IP adresní rodiny a poté střídavě otevírá spojení.
- `connect_uds`: připojení k místnímu soketu.
- `dial`: vybere rovnoměrně podle `Endpoint`.
- `ReplCfg`, `PgReplClient`: zahájení pomocí `replication=database`, ověřování SCRAM-SHA-256, volitelný TLS v uživatelském prostoru (bez extrakce klíčů); `start_replication` odesílá `START_REPLICATION` a zpracovává až do `CopyBothResponse`, poté vyměňuje `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; `stream_mut` umožňuje ostatním replikačním příkazům znovu používat stejný kanál rámců.

## Klíčové aspekty návrhu

Čtecí vyrovnávací paměti jsou pronajímány z `BufPool`: první blok je pevně stanoven na 4 KiB a pokud rámec dorazí během jednoho nebo dvou čtení, je přímo vypůjčen bez kopírování jednotlivých rámců. Rámce překračující limit 64 KiB fondu přecházejí na vyrovnávací paměť v haldě, jejíž kapacita se zdvojnásobuje podle aktuální velikosti a čtení mají amortizovanou složitost O(n); po úplném spotřebování se uvolní vyrovnávací paměti přesahující 4 čtecí bloky. Zapisovací vyrovnávací paměti se vrací ihned po vyprázdnění a nečinná spojení neudržují žádné vyrovnávací paměti v uživatelském prostoru.

Zápisy se seskupují podle rámců. Když várka překročí kapacitu prvního segmentu, otevře se druhý segment místo kopírování celého prvního segmentu do větší vyrovnávací paměti; vyprázdnění předává oba segmenty jedinému `writev` prostřednictvím `hio_buf::IoPair`, takže pipelined odpovědi obvykle vedou k jedinému systémovému volání.

Konfigurace TLS jsou v rustls uchovávány za `Arc` — jediné sdílené rozhraní v tomto balíku; po navázání spojení si každé jádro uchovává pouze `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Žádosti o zrušení mohou dorazit na libovolné jádro; `CancelHub` vybírá doručovací schránku pouze podle PID, aniž by zavedl zámky. Cílové jádro ověří 16byteový MAC nebo odvozený klíč pomocí konstantního časového porovnání a teprve po ověření `AbortSource` tohoto jádra informuje relaci.

Přímé TLS používá `MSG_PEEK` k průzkumu jediného bajtu bez spotřebování přijímací fronty; handshaky, ověřování i replikační rámce znovu využívají stejný `PgStream` a fond vyrovnávacích pamětí pro každé jádro.
