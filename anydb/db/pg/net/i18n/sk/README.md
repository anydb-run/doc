# anydb_pg_net

Vrstva sieťového prístupu systému anydb: každé pracovné jadro hio nezávisle počúva na TCP aj Unixových doménových soketoch, dokončí dohadovanie spustenia PostgreSQL a upgradovanie na TLS a poskytne opakovane použiteľné rámikované toky, zrušenie smerované medzi jadrami aj funkciu elegantného vypnutia.

Jednojadrový runtime založený na [hio](https://atomgit.com/net3/hio); horúce cesty nezdieľajú medzi vláknami žiadny stav. Vypínanie je riadené počúvaním signálov a vysielaním oznámenia o uzavretí s nulovým bufferom — bez periodickej dotazovacej slučky.

## Funkcie

- Každé jadro počúva na tej istej TCP adrese prostredníctvom `bind_reused`; jadro rozdeľuje pripojenia do frontov jednotlivých jadier. Rovnaké rozhranie podporuje aj lokálne sokety v tvare `/tmp/.s.PGSQL.<port>`.
- Spúšťací balík akceptuje ľubovoľnú podverziu hlavnej verzie 3; podverzie vyššie než 3.2 sa prenesú na server na spätné spracovanie, server odošle `NegotiateProtocolVersion`. Transportná vrstva ich vopred neodmietne.
- `SSLRequest` sa na mieste upgraduje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); pripojenia zdieľajú pool buffrov `NetCore::shared_pool()` jednotlivých jadier.
- Ak je prvý bajt `0x16`, ide o priame TLS (`sslnegotiation=direct`): najprv sa vykoná peek, takže tieto bajty zostanú vo vstupnom fronte jadra; TLS vrstva priamo prečíta ClientHello bez nutnosti dopĺňať prefix ani čakať na `SSLRequest`.
- Po zapnutí funkcie `tls` v `hio` prechádza prevádzka na kTLS: po dokončení dohadovania sa kľúč šifrovania prevádzky odovzdá jadru a stav TLS v používateľskom priestore sa vynuluje; `-EIO` hlásené jadrom na hraniciach záznamov (pri `close_notify` druhej strany) sa normalizuje na čisté EOF.
- `NetCfg::tls_mode` ponúka `Disabled`, `Allow` a `Require`: ak nie je nakonfigurovaný certifikát, `Allow` sa degraduje na `Disabled`, čím sa umožní spustenie bez certifikátov; pri nešifrovanom `StartupMessage` vráti `Require` SQLSTATE `28000`.
- Certifikáty TLS možno hotovo nahrádzať podľa jadra prostredníctvom `TlsAcceptorSlot`; SIGHUP spustí opätovné načítanie súborov, prebiehajúce dohadovanie však pokračuje so starými certifikátmi.
- `PgStream` si pri prvom načítaní požičia z poolu buffrov jeden 4 KiB blok; bežné rámiky sa nekopírujú. V nečinnom stave neudržiava žiadny čítať ani zapisovať buffery; čakanie v nečinnosti obopína iba `AsyncReadable::readable()`, časový limit nezruší prebiehajúce `io.read`.
- Nešifrované aj kTLS pripojenia možno pomocou `into_idle` uviesť do `IdleState` a umiestniť do `hio::idle::IdleTcpSet`; `from_idle` obnoví ďalšie načítavanie a ak v bufferoch zostávajú bajty, vráti `WouldBlock`. Prvé načítanie nešifrovaných údajov prejde cez `recv_managed()`.
- `CancelHub` smeruje `CancelReq` na jadro relácie pomocou `pid % core_cnt`; `CancelRegistry` ukladá iba 16-bajtový MAC s kľúčom, `derive_cancel_secret` však bez stavu odvádza kľúč z `pid`, generácie pripojenia a verzie protokolu.
- `Shutdown` sa aktivuje cez `watch_shutdown_with` a vysielanie uzavretia kanála `hio::chan`; `wait()` nepoužíva intervaly dotazovania.
- Klient zjednotil logiku vytáčania pre `connect_tcp` (Happy Eyeballs v2) aj `connect_uds`; `PgReplClient` poskytuje odchoďové logické replikačné pripojenia.

## Použitie

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Odráža každý protokolový rámec po initializačnom pakete.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ak nie sú žiadne údaje na načítanie, okamžite sa odošle späť, aby sa zabránilo oneskorenému potvrdeniu.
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

Pre viacjadrový runtime použite `#[hio::main(core_cnt = 2, mode = "each")]`; každé jadro vykoná rovnakú logiku viazania, aby zdieľalo adresu. Úplný príklad nájdete v `examples/echo.rs`.

## API

### Počúvanie

- `Listener::bind_tcp`: viaže TCP pomocou `bind_reused`; viacero jadier sa môže viazať na tú istú adresu.
- `Listener::bind_uds`: viaže Unixový doménový soket; `uds_path(port)` generuje predvolenú cestu PostgreSQL.
- `Listener::accept`: prijme spojenie a podľa potreby dokončí dohodu `SSLRequest`/TLS, pričom vráti `Incoming::Conn` alebo `Incoming::Cancel`.
- `Listener::serve`: spracúva relácie postupne; súběžné relácie sa jednotne prideľujú do `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje rámikové kanály, TLS, `TlsMode`, smerovanie zrušenia, časový limit spustenia a `TCP_NODELAY` (predvolene zapnuté); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` zodpovedajú `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT` a predvolene sú vypnuté — ak backend danú možnosť nepodporuje, zaznamená sa iba ladenie a prijímanie pripojení sa neprerušuje; `effective_tls_mode` hlási skutočne účinnú stratégiu.
- Počúvač nenastavuje `SO_RCVBUF`/`SO_SNDBUF`; vstupné aj výstupné buffery necháva automaticky optimalizovať jadru.

### Relácie

- `Conn::read_startup`: načíta spúšťací balík.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O s typovanými rámikmi.
- `PgStream::buffered_in`: počet(bufforovaných, ale ešte nespracovaných) požiadavkových bajtov.
- `PgStream::pending_out`: počet bajtov odpovedí čakajúcich na vylatie.
- `Conn::into_idle` / `Conn::from_idle`: extrahuje a obnoví stav nečinného pripojenia; ak vo výstupnom alebo vstupnom bufferi zostávajú údaje, `PgStream::into_idle` vráti `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrovaný, zmiešaný a povinný TLS; `Require` odmieta nešifrované spustenie a mapuje ho na `28000`.
- `TlsSource::pem` / `der`: zdroj certifikátu podporujúci súbory PEM alebo DER vygenerované počas behu programu.
- `TlsAcceptorSlot::new` / `with_pool`: vytvorí TLS akceptor pre toto jadro so zdieľaným poľom vyrovnávacích pamätí.
- `TlsAcceptorSlot::reload` / `install`: preloží alebo vymení certifikáty.
- `TlsAcceptorSlot::arm_reload`: po prijatí SIGHUP automaticky vykoná výmenu za chodu.

### Zrušenie a ukončenie

- `CancelReq`: POD pevnej veľkosti obsahujúci pid, dĺžku kľúča a 256-bajtovú vyrovnávaciu pamäť kľúča; `new` overí dĺžku od 4 do 256 bajtov, `secret_slice` vráti platný prefix.
- `CancelHub::new`: pre každé jadro vytvorí bezblokovaciu doručovaciu schránku.
- `CancelHub::pid_for` / `owner_of` / `route`: podľa pid pridelí, lokalizuje a nasmeruje celý `CancelReq`; `route_u32` je kompatibilný so staršími volaniami bez kľúča.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: na danom jadre zaregistruje reláciu s overovaním s konštantným časom; položka uchováva iba 16-bajtový MAC; `register_u32` je kompatibilný so staršími volaniami.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bez stavu odvodí `CancelKey` z `pid`, `conn_epoch` a verzie protokolu; nečinné relácie nemusia kľúče ukladať.
- `is_ktls_close_notify`: na hraniciach záznamov kTLS deteguje `EIO`.
- `serve_cancel`: spracuje žiadosti o zrušenie na jadre, na ktorom sa relácia nachádza; neúspešné overenie nespustí `AbortToken`.
- `Shutdown`: klonuje zdieľané západky SIGINT/SIGTERM a vysielanie oznámení o ukončení; `wait` blokujúce čakanie riadi udalosťami, `trigger` ho spustí manuálne.

### Klient

- `connect_tcp`: Happy Eyeballs v2, najprv rozoberie názov hostiteľa pre podporu obojvrstvového pripojenia a následne striedavo vytvára spojenia.
- `connect_uds`: pripojí sa k lokálnemu soketu.
- `dial`: vyberie sa rovnomerne na základe `Endpoint`.
- `ReplCfg`, `PgReplClient`: spustí sa s `replication=database`, používa autentifikáciu SCRAM-SHA-256 a voliteľne TLS v používateľskom priestore (bez extrakcie kľúčov); `start_replication` odošle `START_REPLICATION` a spracuje vstup až po `CopyBothResponse`, následne vymieňa `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; `stream_mut` umožňuje ďalším replikačným príkazom opätovne využiť rovnaký kanál rámikov.

## Hlavné návrhové prvky

Vyrovnávacie pamäte na čítanie sa prenajímajú z `BufPool`: prvý blok má pevnú veľkosť 4 KiB a ak rámik dorazí počas jedného alebo

Zápis sa spracúva dávkovo po rámcoch. Keď dávka prekročí kapacitu prvej časti, vytvorí sa druhá časť namiesto kopírovania celej prvej časti do väčšieho buffera; operácia flush cez `hio_buf::IoPair` odovzdá obe časti jedinému `writev`, takže pipelineová odozva zvyčajne vyžaduje iba jedno systémové volanie.

Konfiguráciu TLS udržiava rustls v `Arc` — ide o jedinú hranicu zdieľania v tomto crate; po nadviazaní spojenia si každé jadro uchováva iba `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Požiadavka na zrušenie môže doraziť na ľubovoľné jadro; `CancelHub` vyberá doručovaciu schránku iba podľa pid a nevyžaduje žiadne zámky. Cieľové jadro overí 16-bajtový MAC alebo odvodený kľúč porovnaním v konštantnom čase a až po úspešnom overení dané jadro prostredníctvom svojho `AbortSource` upozorní sesiu.

Priamy TLS využíva `MSG_PEEK` na zistenie jedného bajtu bez spotrebovania prijímacej fronty; handshake, autentizácia aj rámce replikácie používajú rovnaký `PgStream` a bufforový pool pre každé jadro.
