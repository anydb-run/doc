# anydb_pg_net

Síťová přístupová vrstva anydb: každé pracovní jádro hio samostatně naslouchá na TCP a Unix doménové sokety, dokončí dohadování o spuštění PostgreSQL a úpravu TLS a poskytuje opakovatelně použitelné proudy s rozdělením na rámce, mezi-jádrové směrování zrušení a elegantní vypnutí.

Jednovláknový runtime založený na [hio](https://atomgit.com/net3/hio), na kritické cestě nesdílí stav mezi vlákny. Ukončení řídí signál watch a broadcast s nulovým bufferem při zavírání, bez periodického polling.

## Funkce

- Každé jádro naslouchá na stejné TCP adrese pomocí `bind_reused`; jádro rozděluje připojení do front jednotlivých jader. Stejné rozhraní podporuje také lokální sokety ve formátu `/tmp/.s.PGSQL.<port>`.
- Startovací paket přijímá libovolnou revizi hlavní verze 3; revize vyšší než 3.2 se předají serveru k zpětnému zpracování a odešle se `NegotiateProtocolVersion`; transportní vrstva je předem neodmítne.
- `SSLRequest` se in-place povýší na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); připojení sdílí buffer pool `NetCore::shared_pool()` příslušného jádra.
- Je-li první bajt `0x16`, zpracovává se jako přímé TLS (`sslnegotiation=direct`): nejdříve se provede peek, bajty zůstanou v přijímací frontě jádra, vrstva TLS přímo přečte ClientHello bez nutnosti skládání prefixu ani čekání na `SSLRequest`.
- Po zapnutí funkce `tls` v `hio` se používá kTLS: po dokončení handshake se klíč toku předá jádru a stav TLS v uživatelském prostoru se vynuluje; `-EIO` hlášené jádrem na hranici záznamu (`close_notify` protistrany) se normalizuje na běžné EOF.
- `NetCfg::tls_mode` nabízí `Disabled`, `Allow`, `Require`: při nekonfigurovaném certifikátu se `Allow` degraduje na `Disabled`, lze spustit bez certifikátů; `Require` vrací pro nešifrovaný `StartupMessage` SQLSTATE `28000`.
- Certifikáty TLS lze na jednom jádře dynamicky vyměnit prostřednictvím `TlsAcceptorSlot`; SIGHUP spustí přečtení souborů, probíhající handshake nadále používá starý certifikát.
- `PgStream` si při prvním čtení vypůjčí z buffer poolu blok o 4 KiB; běžné rámce se nekopírují. V nečinném stavu nedrží čtecí ani zapisovací buffery, čekání na nečinnost zahrnuje pouze `AsyncReadable::readable()`; časový limit nezruší probíhající `io.read`.
- Nešifrovaná i kTLS připojení lze pomocí `into_idle` dehydratovat do `IdleState` a zaparkovat do `hio::idle::IdleTcpSet`; `from_idle` obnoví další čtení a pokud zůstávají bufrované bajty, vrátí `WouldBlock`. První čtení nešifrovaného provozu probíhá přes `recv_managed()`.
- `CancelHub` směruje `CancelReq` na jádro, kde běží relace, podle `pid % core_cnt`; `CancelRegistry` uchovává pouze 16bajtový keyed MAC, `derive_cancel_secret` dokáže bezstavově odvodit klíč na základě `pid`, generace připojení a verze protokolu.
- `Shutdown` budi `watch_shutdown_with` a broadcastem zavření `hio::chan`; `wait()` nenastavuje interval polling.
- Klientská strana unifikuje `connect_tcp` (Happy Eyeballs v2) a `connect_uds` pro navazování spojení; `PgReplClient` poskytuje odchozí logické replikační připojení.

## Použití

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo každého protokolového rámcu po startovacím paketu.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Bez čekajících požadavků se odpověď odešle okamžitě, aby se předešlo zpoždění ACK.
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

Vícejádrový runtime používá `#[hio::main(core_cnt = 2, mode = "each")]`; každé jádro spustí stejnou logiku vazby a adresu lze opakovat. Úplný příklad viz `examples/echo.rs`.

## Rozhraní

### Naslouchání

- `Listener::bind_tcp`: `bind_reused` naváže vazbu na TCP, více jader může navázat vazbu na stejnou adresu.
- `Listener::bind_uds`: naváže vazbu na Unix domain socket; `uds_path(port)` vrací výchozí cestu PostgreSQL.
- `Listener::accept`: přijme připojení a při potřebě dokončí dohodu `SSLRequest`/TLS, vrací `Incoming::Conn` nebo `Incoming::Cancel`.
- `Listener::serve`: inline zpracovává každou relaci; souběžné relace svěřuje do režie `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje kanál rámce, TLS, `TlsMode`, směrování zrušení, časový limit spuštění a `TCP_NODELAY` (výchozí zapnutí); `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` odpovídají `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT`, výchozí vypnuto, při nepodporování volby backendem se pouze zaznamená ladící zpráva bez přerušení přijímání; `effective_tls_mode` uvádí skutečně použitou strategii.
- Naslouchání nenastavuje `SO_RCVBUF`/`SO_SNDBUF`; přijímací a odesílací buffery jsou svěřeny automatickému ladění jádrem.

### Relace

- `Conn::read_startup`: načte startovací paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typované čtení a zápis rámce.
- `PgStream::buffered_in`: počet bufrovaných, ale nespotřebovaných bajtů požadavku.
- `PgStream::pending_out`: počet bajtů odpovědi čekajících na flush.
- `Conn::into_idle` / `Conn::from_idle`: dehydratace a obnovení nečinného připojení; `PgStream::into_idle` vrací `Error::IdleWouldBlock`, pokud zůstávají odesílací nebo přijímací buffery.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrovaný, smíšený a povinný TLS; `Require` odmítne nešifrované spuštění a mapuje `28000`.
- `TlsSource::pem` / `der`：Zdroj certifikátu, podporuje soubory PEM nebo DER vygenerované za běhu.
- `TlsAcceptorSlot::new` / `with_pool`：Vytvoří akceptor pro dané jádro a sdílí buffer pool.
- `TlsAcceptorSlot::reload` / `install`：Přečte certifikát znovu nebo ho nahradí.
- `TlsAcceptorSlot::arm_reload`：Automatická výměna při SIGHUP.

### Zrušení a vypnutí

- `CancelReq`：POD pevné délky, nese pid, délku klíče a 256bajtový buffer klíče; `new` ověřuje 4 až 256 bajtů, `secret_slice` získá platný prefix.
- `CancelHub::new`：Pro každé jádro vytvoří bezzámkovou doručovací schránku.
- `CancelHub::pid_for` / `owner_of` / `route`：Podle pid přiřadí, lokalizuje a směruje úplný `CancelReq`; `route_u32` je kompatibilní se staršími voláními s nulovým klíčem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Registrace relace pro dané jádro a ověření s konstantním časem; položka ukládá pouze 16bajtový MAC; `register_u32` je kompatibilní se staršími voláními.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Bez stavu odvozuje `CancelKey` podle `pid`, `conn_epoch` a verze protokolu; nečinné relace nemusí ukládat klíč.
- `is_ktls_close_notify`：Rozpozná `EIO` na hranici záznamu kTLS.
- `serve_cancel`：Spotřebuje žádost o zrušení na jádře, kde relace běží; neúspěšné ověření nevyvolá `AbortToken`.
- `Shutdown`：Klonuje sdílený závor SIGINT/SIGTERM a oznámení o vypnutí; `wait` čeká řízeno událostmi, `trigger` spustí ručně.

### Klient

- `connect_tcp`：Happy Eyeballs v2; název se nejprve vyřeší pro oba protokoly a poté se probíhá střídavý závod.
- `connect_uds`：Naváže spojení prostřednictvím lokálního soketu.
- `dial`：Vybere spojení podle `Endpoint`.
- `ReplCfg`, `PgReplClient`：Spustí se s `replication=database` a ověřením SCRAM-SHA-256; volitelný TLS v uživatelském prostoru (bez aktivace extrakce klíčů); `start_replication` odešle `START_REPLICATION` a zpracovává zprávy až do `CopyBothResponse`, poté odesílá a přijímá `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; `stream_mut` umožňuje ostatním replikačním příkazům znovu použít stejný kanál pro rámce.

## Klíčové aspekty návrhu

Čtecí buffer se půjčuje z `BufPool`: první blok má pevnou velikost 4 KiB, pokud rámec dorazí během jednoho až dvou čtení, buffer se přímo použije bez kopírování po rámcích. Rámce překračující limit poolu 64 KiB se přesouvají do bufferu na haldě, jehož kapacita se zdvojnásobí podle aktuální velikosti; čtení má amortizovanou složitost O(n). Po úplném spotřebování se buffer obsahující více než 4 čtecí bloky uvolní, zápisový buffer se vrátí ihned po flush a nečinné spojení nezabírá buffer v uživatelském prostoru.

Zápis se hromadí do dávek podle rámců. Pokud dávka překročí kapacitu první části, vytvoří se druhá část a první část se již nekopíruje do většího bufferu. Při flush se obě části předají pomocí `hio_buf::IoPair` jedinému volání `writev`, takže reakce v pipeline obvykle vyvolá pouze jeden systémový hovor.

Konfiguraci TLS spravuje rustls prostřednictvím `Arc`, což je jediná sdílená hranice tohoto crate; po vytvoření spojení si každé jádro uchovává pouze `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Žádost o zrušení může dopadnout na libovolné jádro. `CancelHub` vybírá doručovací schránku pouze podle pid a neuvádí zámky; cílové jádro s konstantním časem porovnává a ověřuje 16bajtový MAC nebo odvozený klíč, až po úspěšném ověření oznámí relaci prostřednictvím `AbortSource` daného jádra.

Přímé TLS používá `MSG_PEEK` pouze k prozkoumání jednoho bajtu, aniž by spotřebovávalo data v přijímací frontě. Handshake, ověřování i replikační rámce sdílejí stejný `PgStream` a bufferové pooly pro jednotlivá jádra.
