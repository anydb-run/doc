# anydb_pg_net

Sieťová prístupová vrstva anydb: každé pracovné jadro hio nezávisle počúva na TCP a Unix doménových soketoch, dokončuje dohadovanie spustenia PostgreSQL a upgrade TLS a poskytuje opakovane použiteľné framené prúdy, medzijadrové smerovanie zrušení a elegantné ukončenie.

Jednojadrový runtime založený na [hio](https://atomgit.com/net3/hio), horúca cesta nezdieľa stav medzi vláknami. Ukončenie je riadené sledovaním signálov a broadcastom uzavretia s nulovým bufferom, bez časovaného vypočúvania.

## Funkcie

- Každé jadro počúva na rovnakej TCP adrese pomocou `bind_reused`, kernel rozdeľuje pripojenia do frontov jednotlivých jadier; rovnaké rozhranie podporuje aj lokálne sokety v tvare `/tmp/.s.PGSQL.<port>`.
- Spúšťací balík akceptuje ľubovoľnú podverziu hlavnej verzie 3; podverzie vyššie než 3.2 sa odovzdajú serveru na spätné spracovanie a pošle sa `NegotiateProtocolVersion`, transportná vrstva ich vopred neodmietne.
- `SSLRequest` sa na mieste upgraduje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), pripojenie zdieľa vyrovnávací pool `NetCore::shared_pool()` daného jadra.
- Ak je prvý bajt `0x16`, spracovanie prebieha ako priamy TLS (`sslnegotiation=direct`): najprv sa vykoná peek sondovanie, bajty zostanú v kernelovom prijímacom fronte, TLS vrstva priamo prečíta ClientHello bez potreby skladania predpony alebo čakania na `SSLRequest`.
- Po zapnutí funkcie `tls` v `hio` sa používa kTLS: po dokončení rukovania sa kľúč toku odovzdá kernelu a stav TLS v používateľskom režime sa vynuluje; `-EIO` (protiľahlý `close_notify`) hlásený kernelom na hranici záznamu sa normalizuje na bežný EOF.
- `NetCfg::tls_mode` ponúka `Disabled`, `Allow` a `Require`: ak nie je nakonfigurovaný certifikát, `Allow` degraduje na `Disabled`, čím je možné spustenie bez certifikátov; `Require` vráti pre nešifrovaný `StartupMessage` SQLSTATE `28000`.
- Certifikáty TLS sa na jednom jadre horúco vymieňajú cez `TlsAcceptorSlot`; SIGHUP spustí opätovné načítanie súborov, pričom prebiehajúce rukovanie pokračuje so starým certifikátom.
- `PgStream` si požičia 4 KiB blok z vyrovnávacieho poolu až pri prvom čítaní; bežné rámce sa nekopírujú. V nečinnom stave nedrží čitateľské ani zapisovacie buffere a čakanie na nečinnosť zahŕňa iba `AsyncReadable::readable()`; časový limit nezruší prebiehajúce `io.read`.
- Nešifrované aj kTLS pripojenia možno pomocou `into_idle` dehydratovať na `IdleState` a zaparkovať do `hio::idle::IdleTcpSet`; `from_idle` obnoví ďalšie čítanie a ak zostávajú buffrové bajty, vráti `WouldBlock`. Prvé čítanie nešifrovaného pripojenia prebieha cez `recv_managed()`.
- `CancelHub` smeruje `CancelReq` na jadro, na ktorom sa relácia nachádza, podľa vzorca `pid % core_cnt`; `CancelRegistry` uchováva iba 16-bajtový MAC s kľúčom a `derive_cancel_secret` dokáže bez stavu odvodiť kľúč na základe `pid`, generácie pripojenia a verzie protokolu.
- `Shutdown` sa prebudí broadcastom uzavretia z `watch_shutdown_with` a `hio::chan`; `wait()` nepoužíva interval vypočúvania.
- Klienti jednotne používajú `connect_tcp` (Happy Eyeballs v2) a `connect_uds` na vytáčanie; `PgReplClient` poskytuje odchozie pripojenia pre logickú replikáciu.

## Použitie

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo každého protokolkového rámca po spúšťacom balíku.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ak nie sú žiadne čakajúce požiadavky na čítanie, odpoveď sa napíše okamžite, aby sa zabránilo oneskorenému ACK.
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

Vo viaceradrovom prostredí použite `#[hio::main(core_cnt = 2, mode = "each")]`; každé jadro stačí spustiť rovnakú logiku viazania, aby sa adresa mohla opätovne použiť. Úplný príklad nájdete v `examples/echo.rs`.

## Rozhrania

### Počúvanie

- `Listener::bind_tcp`: viaže TCP pomocou `bind_reused`; viacero jadier môže viazať rovnakú adresu.
- `Listener::bind_uds`: viaže Unix doménový soket; `uds_path(port)` vráti predvolenú cestu PostgreSQL.
- `Listener::accept`: prijíma pripojenia a podľa potreby dokončí dohadovanie `SSLRequest`/TLS; vráti `Incoming::Conn` alebo `Incoming::Cancel`.
- `Listener::serve`: inline spracováva každú reláciu; súbežné relácie jednotne odovzdá na plánovanie do `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje rámčekové kanály, TLS, `TlsMode`, smerovanie zrušení, časový limit spustenia a `TCP_NODELAY` (predvolene zapnuté); `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` zodpovedajú `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT`, predvolene vypnuté; ak ich backend nepodporuje, zaznamená sa iba ladenie a prijímanie sa nepreruší; `effective_tls_mode` uvádza skutočne použitú stratégiu.
- Počúvanie nenastavuje `SO_RCVBUF`/`SO_SNDBUF`, prijímacie a odosielacie buffere sa prepúšťajú na automatickú optimalizáciu kernelom.

### Relácie

- `Conn::read_startup`: číta spúšťací balík.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typovo usporiadané čítanie a zápis rámcov.
- `PgStream::buffered_in`: počet buffrovaných, ale nespotrebovaných bajtov požiadaviek.
- `PgStream::pending_out`: počet bajtov odpovedí čakajúcich na flush.
- `Conn::into_idle` / `Conn::from_idle`: dehydratácia a obnovenie nečinných pripojení; `PgStream::into_idle` vráti `Error::IdleWouldBlock`, ak stále existujú odosielacie alebo prijímacie buffere.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrovaný, zmiešaný a povinný TLS; `Require` odmieta nešifrované spustenie a mapuje na `28000`.
- `TlsSource::pem` / `der`: Zdroj certifikátu, podporuje súbory PEM alebo DER generované počas behu.
- `TlsAcceptorSlot::new` / `with_pool`: Vytvorí akceptor pre dané jadro a zdieľa vyrovnávací pulz.
- `TlsAcceptorSlot::reload` / `install`: Znova načíta alebo vymení certifikát.
- `TlsAcceptorSlot::arm_reload`: Automatická hot-swap pri signáli SIGHUP.

### Zrušenie a ukončenie

- `CancelReq`: POD s pevnou dĺžkou, nesie pid, dĺžku tajného kľúča a 256-bajtový buffer kľúča; `new` overí rozsah 4 až 256 bajtov, `secret_slice` vezme platný prefix.
- `CancelHub::new`: Vytvorí bezzámkovú poštovú schránku pre každé jadro.
- `CancelHub::pid_for` / `owner_of` / `route`: Pridelí, lokalizuje a nasmeruje celý `CancelReq` podľa pid; `route_u32` je kompatibilný so staršími volaniami s nulovým kľúčom.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrácia relácie na danom jadre a overovanie v konštantnom čase; položka uchováva iba 16-bajtový MAC; `register_u32` je kompatibilný so staršími volaniami.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Bezstavovo odvodi `CancelKey` podľa `pid`, `conn_epoch` a verzie protokolu; nečinné relácie si nemusí uchovávať kľúč.
- `is_ktls_close_notify`: Rozoznáva `EIO` na hraniciach záznamov kTLS.
- `serve_cancel`: Spracuje žiadosť o zrušenie na jadre, kde relácia beží; neúspešné overenie nespustí `AbortToken`.
- `Shutdown`: Kopíruje zdieľaný zámok pre SIGINT/SIGTERM a vysielanie ukončenia; `wait` čaká pod udalosťami, `trigger` spúšťa ručne.

### Klient

- `connect_tcp`: Happy Eyeballs v2; názov sa najprv rozrieši v oboch protokolových stackoch a potom sa spoje pretekajú striedavo.
- `connect_uds`: Nadviazanie spojenia cez lokálny soket.
- `dial`: Jednotne vyberie spôsob spojenia podľa `Endpoint`.
- `ReplCfg`, `PgReplClient`: Spustí sa s `replication=database` a overí sa pomocou SCRAM-SHA-256; voliteľne používa TLS v používateľskom režime (bez aktivácie extrakcie kľúčov). `start_replication` odošle `START_REPLICATION` a spracúva vstup až po `CopyBothResponse`, následne odosiela a prijíma `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; `stream_mut` umožňuje ostatným replikačným príkazom opätovne využiť rovnaký kanál rámikov.

## Hlavné návrhové body

Čítací buffer sa požičiava z `BufPool`: prvý blok má pevnú veľkosť 4 KiB a ak rámik dorazí počas jedného až dvoch čítaní, buffer sa priamo požičia bez kopírovania rámik po rámiku. Rámiky presahujúce limit pulzu 64 KiB sa presúvajú do heapového buffera, ktorého kapacita sa zdvojnásobí podľa aktuálnej veľkosti; čítanie má amortizovanú zložitosť O(n). Po úplnom spotrebovaní sa uvoľnia buffery obsahujúce viac než 4 čítacie bloky, zápisné buffery sa vrátia ihneď po flushovaní a nečinné spojenia neobsadzujú buffer v používateľskom režime.

Zápisná strana hromadne akumuluje podľa rámikov. Keď dávka prekročí kapacitu prvej časti, vytvorí sa druhá časť a prvá sa už nekopíruje ako celok do väčšieho buffera. Pri flushovaní odovzdá `hio_buf::IoPair` obe časti jedinému volaniu `writev`, takže spracovanie odozvy v potrubí zvyčajne vygeneruje iba jedno systémové volanie.

Konfiguráciu TLS udržiava rustls pomocou `Arc`, čo je jediná hranica zdieľania v tomto crate; po nadviazaní spojenia si každé jadro uchováva iba `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Žiadosti o zrušenie môžu dopadnúť na ľubovoľné jadro. `CancelHub` vyberá poštovú schránku iba podľa pid a nevyžaduje zámky; cieľové jadro v konštantnom čase overí 16-bajtový MAC alebo odvodený kľúč a až po úspešnom overení oznámi relácii prostredníctvom `AbortSource` na danom jadre.

Priame TLS používa `MSG_PEEK` iba na sondovanie jedného bajtu, pričom nevyčerpáva prijímaciu frontu; handshake, overovanie aj replikačné rámiky využívajú rovnaký `PgStream` a pulz bufferov priradených ku každému jadru.
