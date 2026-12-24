# anydb_pg_net

Síťová přístupová vrstva anydb: Každé pracovní jádro hio samostatně naslouchá na TCP a Unix doménových soketech, dokončuje dohodu o spuštění PostgreSQL a upgrade TLS a poskytuje opatně použitelné rámikované proudy, zrušení směrování mezi jádry i možnost elegantního vypnutí.

Jednojádrový runtime založený na [hio](https://atomgit.com/net3/hio); na kritické cestě se mezi vlákny nesdílí žádný stav. Vypínání je řízeno nasloucháním na signály a broadcastem uzavření s nulovým vyrovnávacím polem — bez periodického dotazování.

## Funkce

- Každé jádro naslouchá na stejné TCP adrese prostřednictvím `bind_reused`; kernel spojení rozděluje mezi fronty jednotlivých jader. Stejný rozhraní podporuje také lokální sokety ve tvaru `/tmp/.s.PGSQL.<port>`.
- Spouštěcí balíček přijímá libovolnou dílčí verzi hlavní verze 3; dílčí verze vyšší než 3.2 se předávají serveru k vyřízení zpětné kompatibility, který odešle `NegotiateProtocolVersion`. Transportní vrstva je předem neodmítá.
- `SSLRequest` se na místě upgrade na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); spojení sdílejí vyrovnávací pole `NetCore::shared_pool()` jednotlivých jader.
- Pokud je první bajt `0x16`, jedná se o přímé TLS (`sslnegotiation=direct`): nejprve se provede peek, takže tyto bajty zůstanou v kernelové přijímací frontě; vrstva TLS přímo přečte ClientHello, aniž by bylo nutné skládat prefix nebo čekat na `SSLRequest`.
- Po zapnutí funkce `tls` v `hio` se provoz přepne na kTLS: po dokončení handshake se provozní klíče předají kernelu a TLS stav v uživatelském prostoru se vynuluje; `-EIO` hlášené kernelem na hranicích záznamů (při `close_notify` protistrany) se normalizuje na čisté EOF.
- `NetCfg::tls_mode` nabízí `Disabled`, `Allow` a `Require`: při nekonfigurovaném certifikátu se `Allow` degraduje na `Disabled`, což umožňuje spuštění bez certifikátů; u nešifrovaného `StartupMessage` vrátí `Require` SQLSTATE `28000`.
- TLS certifikáty lze za provozu podle jader měnit prostřednictvím `TlsAcceptorSlot`; SIGHUP spustí opětovné načtení souborů, zatímco probíhající handshake nadále používá staré certifikáty.
- `PgStream` si při prvním čtení půjčí z vyrovnávacího pole blok o velikosti 4 KiB; běžné rámiky se nekopírují. V nečinném stavu nedrží žádné čtecí ani zapisovací vyrovnávací pole; čekání na nečinnost obklopuje pouze `AsyncReadable::readable()` a timeout nezruší probíhající `io.read`.
- Nešifrovaná i kTLS spojení lze prostřednictvím `into_idle` převést do `IdleState` a umístit do `hio::idle::IdleTcpSet`; `from_idle` obnoví následující čtení a pokud ve vyrovnávacím poli zůstaly bajty, vrátí `WouldBlock`. První čtení nešifrovaného provozu projde `recv_managed()`.
- `CancelHub` směruje `CancelReq` na jádro relace pomocí `pid % core_cnt`; `CancelRegistry` ukládá pouze 16bajtový MAC s klíčem, zatímco `derive_cancel_secret` bezstavově odvozuje klíč z `pid`, generace spojení a verze protokolu.
- `Shutdown` je probuzen broadcastem uzavření z `watch_shutdown_with` a `hio::chan`; `wait()` nepoužívá intervaly dotazování.
- Klient sjednocuje logiku navazování spojení `connect_tcp` (Happy Eyeballs v2) a `connect_uds`; `PgReplClient` poskytuje odchozí spojení logické replikace.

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
    // Při absenci dat k přečtení okamžitě odešlete odpověď, aby se zabránilo zpožděnému potvrzení.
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

Pro vícejádrový runtime použijte `#[hio::main(core_cnt = 2, mode = "each")]`; každé jádro provede stejnou logiku vazby, aby sdílelo adresu. Úplný příklad najdete v `examples/echo.rs`.

## API

### Naslouchání

- `Listener::bind_tcp`: Váže se na TCP prostřednictvím `bind_reused`; stejnou adresu může navázat více jader.
- `Listener::bind_uds`: Naváže Unix doménový soket; `uds_path(port)` generuje výchozí cestu PostgreSQL.
- `Listener::accept`: přijme spojení a v případě potřeby dokončí vyjednávání `SSLRequest`/TLS, přičemž vrátí `Incoming::Conn` nebo `Incoming::Cancel`.
- `Listener::serve`: Zpracovává relace v pořadí; souběžné relace jsou jednotně přidělovány do `anydb_net::CoreServer`.
- `NetCfg`: Konfiguruje rámikované kanály, TLS, `TlsMode`, zrušení směrování, časový limit spuštění a `TCP_NODELAY` (výchozí zapnuto); `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` odpovídají `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT` a jsou výchozí všechny vypnuty — pokud backend danou možnost nepodporuje, pouze se zaznamená ladící zpráva a přijímání spojení se nepřeruší; `effective_tls_mode` hlásí skutečně použitou strategii.
- Posluchač nenastavuje `SO_RCVBUF`/`SO_SNDBUF`; přijímací a odesílací vyrovnávací pole nechává automaticky optimalizovat kernelu.

### Relace

- `Conn::read_startup`: Čte spouštěcí balíček.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O pro rámiky s typem.
- `PgStream::buffered_in`: Počet načtených, ale dosud nezpracovaných požadavkových bajtů.
- `PgStream::pending_out`: Počet odpovědních bajtů čekajících na odeslání.
- `Conn::into_idle` / `Conn::from_idle`: Extrahuje a obnovuje stav nečinného spojení; pokud ve vysílacím nebo přijímacím vyrovnávacím poli zůstává zbývající data, vrátí `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Nešifrovaný, smíšený a povinný TLS; `Require` odmítá nešifrované spuštění a mapuje ho na `28000`.
- `TlsSource::pem` / `der`: zdroj certifikátu, podporující soubory PEM nebo DER vygenerované během běhu.
- `TlsAcceptorSlot::new` / `with_pool`: Vytvoří TLS akceptor pro toto jádro a sdílí pool vyrovnávacích pamětí.
- `TlsAcceptorSlot::reload` / `install`: Přeloží nebo nahradí certifikát.
- `TlsAcceptorSlot::arm_reload`: Automaticky provede horkou výměnu po obdržení signálu SIGHUP.

### Zrušení a ukončení

- `CancelReq`: POD pevné velikosti obsahující pid, délku klíče a 256bajtovou vyrovnávací paměť pro klíč; `new` ověří délku od 4 do 256 bajtů, `secret_slice` vrátí platný prefix.
- `CancelHub::new`: Pro každé jádro vytvoří schránku bez uzávěrek.
- `CancelHub::pid_for` / `owner_of` / `route`: Podle pid přiřadí, lokalizuje a směruje úplný `CancelReq`; `route_u32` je kompatibilní se staršími voláními s nulovým klíčem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Zaregistruje relaci na tomto jádře s ověřováním s konstantním časem; položka ukládá pouze 16bajtový MAC; `register_u32` je kompatibilní se staršími voláními.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Bezstavově odvozuje `CancelKey` z `pid`, `conn_epoch` a verze protokolu; nečinné relace nemusí ukládat klíč.
- `is_ktls_close_notify`: Detekuje `EIO` na hranici záznamu kTLS.
- `serve_cancel`: Zpracuje žádost o zrušení na jádře, kde relace běží; neúspěšné ověření nevyvolá `AbortToken`.
- `Shutdown`: Klonuje sdílenou západku SIGINT/SIGTERM a oznámení o ukončení; `wait` blokuje na základě událostí a `trigger` spouští ručně.

### Klient

- `connect_tcp`: Happy Eyeballs v2; nejprve rozluští název hostitele pro podporu dual-stack a poté střídavě navazuje spojení.
- `connect_uds`: Naváže spojení na místní soket.
- `dial`: Vybere rovnoměrně na základě `Endpoint`.
- `ReplCfg`, `PgReplClient`: Spustí se s `replication=database`, používá ověřování SCRAM-SHA-256 a volitelné TLS v uživatelském prostoru (bez extrakce klíče); `start_replication` odešle `START_REPLICATION` a zpracovává do `CopyBothResponse`, poté vyměňuje `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; `stream_mut` umožňuje dalším replikačním příkazům znovu použít stejný kanál rámců.

## Klíčové návrhové prvky

Čtecí buffer se půjčuje z `BufPool`: první blok má pevnou velikost 4 KiB; pokud rámeček dorazí během jednoho či dvou čtení, buffer se přímo vypůjčí bez kopírování rámeček po rámečku. Rámce překračující limit poolu 64 KiB přejdou na buffer na haldě, jehož kapacita se zdvojnásobuje podle aktuální velikosti; amortizovaná složitost čtení je O(n). Po úplném spotřebování se buffer obsahující více než 4 čtecí bloky uvolní. Zapisovací buffer se vrátí ihned po vyprázdnění a nečinné spojení si v uživatelském prostoru žádný buffer neuchovává.

Zápis se zpracovává dávkově podle rámců. Když dávka překročí kapacitu prvního segmentu, vytvoří se druhý segment namísto kopírování celého prvního segmentu do většího bufferu; operace vyprázdnění předá oba segmenty prostřednictvím `hio_buf::IoPair` jedinému `writev`, takže pipelineová odezva obvykle vyžaduje pouze jeden systémový hovor.

Konfiguraci TLS spravuje rustls pomocí `Arc` – jedná se o jedinou sdílenou hranici v tomto crate; po navázání spojení si každé jádro uchovává pouze `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Žádost o zrušení může dopadnout na libovolné jádro; `CancelHub` vybírá schránku pouze podle pid a nevyžaduje žádné uzávěrky. Cílové jádro ověří 16bajtový MAC nebo odvozený klíč porovnáním s konstantním časem a teprve po úspěšném ověření oznámí relaci prostřednictvím `AbortSource` daného jádra.

Přímé TLS využívá `MSG_PEEK` k prozkoumání jednoho bajtu, aniž by spotřebovalo frontu příjmu; handshake, ověřování i replikační rámečky znovu používají stejný `PgStream` a pool bufferů pro každé jádro.
