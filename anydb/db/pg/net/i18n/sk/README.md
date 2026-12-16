# anydb_pg_net

Sieťová prístupová vrstva systému anydb: každé jadro hio workeru nezávisle načúva na TCP a Unixových doménových soketoch, dokončuje dohodu o spustení PostgreSQL a prechod na TLS a poskytuje opakovane použiteľné rámikované prúdy, smerovanie zrušenia medzi jadrami a plynulé ukončenie.

Jednojadrové runtime založené na [hio](https://atomgit.com/net3/hio); horúce cesty nezdieľajú žiadny stav medzi vláknami. Ukončenie je riadené sledovaním signálov a vysielaním uzavretia s nulovou vyrovnávacou pamäťou — bez periodického vyzvedania.

## Funkcie

- Každé jadro načúva na rovnakej TCP adrese pomocou `bind_reused`; operačné jadro rozdeľuje pripojenia do radov priradených jednotlivým jadram. To isté rozhranie podporuje aj lokálne sokety v tvare `/tmp/.s.PGSQL.<port>`.
- Spúšťací paket akceptuje akúkoľvek menšiu verziu hlavnej verzie 3; menšie verzie nad 3.2 sa odovzdávajú serveru na záložný postup, ktorý odošle `NegotiateProtocolVersion`. Transportná vrstva ich neodmieta predčasne.
- `SSLRequest` sa na mieste aktualizuje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); pripojenia zdieľajú vyrovnávací pulz `NetCore::shared_pool()` priradený jednotlivému jadru.
- Ak je prvý bajt `0x16`, platí priame TLS (`sslnegotiation=direct`): najprv sa bajt prezrie, aby zostal v prijímacej fronte jadra; vrstva TLS načíta ClientHello priamo, bez spájania predpony alebo čakania na `SSLRequest`.
- Pri zapnutej funkcii `tls` v `hio` prechádza prevádzka cez kTLS: po dokončení rukoväťovania sa kľúče prevádzky odovzdajú jadru a stav TLS v používateľskom priestore sa vynuluje; chyba `-EIO` hlásená jadrom na hraniciach záznamov (peer `close_notify`) sa normalizuje na čisté EOF.
- `NetCfg::tls_mode` ponúka hodnoty `Disabled`, `Allow` a `Require`: ak nie je nakonfigurovaný žiadny certifikát, `Allow` sa degraduje na `Disabled`, čo umožňuje spustenie bez certifikátu; `Require` vracia SQLSTATE `28000` pri nešifrovanom `StartupMessage`.
- Certifikáty TLS sa vymieňajú za chodu pre každé jadro pomocou `TlsAcceptorSlot`; signál SIGHUP spustí opätovné načítanie súboru, zatiaľ čo rozrobené rukoväťovania pokračujú so starým certifikátom.
- `PgStream` si požičia 4 KiB blok z vyrovnávacieho pulzu až pri prvom načítaní; bežné rámiky sa nekopírujú. V nečinnom stave sa neuchovávajú žiadne čítacie ani zapisovacie vyrovnávacie pamäte; čakanie v nečinnosti obopína iba `AsyncReadable::readable()` a časový limit nezruší rozrobené `io.read`.
- Nešifrované aj kTLS pripojenia možno dehydratovať na `IdleState` pomocou `into_idle` a umiestniť do `hio::idle::IdleTcpSet`; `from_idle` obnoví nasledujúce načítania a vráti `WouldBlock`, ak zostali vyrovnávané bajty. Prvé nešifrované načítanie prejde cez `recv_managed()`.
- `CancelHub` smeruje `CancelReq` do jadra relácie prostredníctvom `pid % core_cnt`; `CancelRegistry` ukladá iba 16-bajtový kľúčovaný MAC a `derive_cancel_secret` odvodzuje kľúče bez uchovávania stavu z `pid`, generácie spojenia a verzie protokolu.
- `Shutdown` sa aktivuje pomocou `watch_shutdown_with` a vysielania uzavretia kanála `hio::chan`; `wait()` nepoužíva žiadny interval preberania.
- Klient zjednocuje volania `connect_tcp` (Happy Eyeballs v2) a `connect_uds`; `PgReplClient` poskytuje odchozie spojenia logického replikovania.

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
    // Ak nie sú žiadne čakajúce čítania, odpoveď sa odošle okamžite, čím sa zabráni oneskorenému potvrdeniu.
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

Pri runtime prostredí s viacerými jadrami použite `#[hio::main(core_cnt = 2, mode = "each")]`; každé jadro spustí rovnakú logiku viazania, aby zdieľalo adresu. Úplný príklad nájdete v `examples/echo.rs`.

## API

### Počúvanie

- `Listener::bind_tcp`: viaže TCP prostredníctvom `bind_reused`; viacero jadier môže viazať rovnakú adresu.
- `Listener::bind_uds`: viaže soket Unixovej domény; `uds_path(port)` vráti predvolenú cestu PostgreSQL.
- `Listener::accept`: prijme spojenie a podľa potreby dokončí dohodu `SSLRequest`/TLS, pričom vráti `Incoming::Conn` alebo `Incoming::Cancel`.
- `Listener::serve`: spracováva každú reláciu inline; súbežné relácie sú jednotne distribuované do `anydb_net::CoreServer`.
- `NetCfg`: konfiguruje kanály rámcov, TLS, `TlsMode`, smerovanie zrušenia, časový limit inicializácie a `TCP_NODELAY` (predvolene zapnutý); `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` zodpovedajú `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT`, pričom všetky sú predvolene vypnuté. Ak backend danú možnosť nepodporuje, zaznamená sa ladený záznam bez prerušovania prijímania spojení; `effective_tls_mode` uvádza skutočnú uplatňovanú zásadu.
- Uvádzače nenastavujú `SO_RCVBUF`/`SO_SNDBUF`; prijímacie a odosielacie vyrovnávacie pamäte sa ponechávajú automatickému ladeniu jadra.

### Relácie

- `Conn::read_startup`: načíta štartovací paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typovo určený vstupno-výstupný prenos rámcov.
- `PgStream::buffered_in`: počet bajtov požiadaviek uložených vo vyrovnávacej pamäti, ktoré ešte neboli spracované.
- `PgStream::pending_out`: počet bajtov odpovedí čakajúcich na odoslanie.
- `Conn::into_idle` / `Conn::from_idle`: deaktivujú a obnovia nečinné spojenia; `PgStream::into_idle` vráti `Error::IdleWouldBlock`, ak sa vo vyrovnávacích pamätiach stále nachádzajú údaje na odoslanie alebo prijatie.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrovan
- `TlsSource::pem` / `der`: zdroj certifikátu podporujúci súbory PEM alebo DER vygenerované počas behu programu.
- `TlsAcceptorSlot::new` / `with_pool`: vytvorí akceptér pre toto jadro so zdieľanou zásobníkovou pamäťou.
- `TlsAcceptorSlot::reload` / `install`: načíta certifikát nanovo alebo ho vymení.
- `TlsAcceptorSlot::arm_reload`: automatická výmena za chodu po prijatí signálu SIGHUP.

### Zrušenie a ukončenie

- `CancelReq`: POD pevnej veľkosti obsahujúci pid, dĺžku kľúča a 256-bajtovú vyrovnávaciu pamäť kľúča; `new` overí rozsah od 4 do 256 bajtov a `secret_slice` vráti platný predponový úsek.
- `CancelHub::new`: vytvorí pre každé jadro bezblokovaciu doručovaciu schránku.
- `CancelHub::pid_for` / `owner_of` / `route`: alokuje, vyhľadá a smeruje úplný `CancelReq` podľa pid; `route_u32` je kompatibilný so staršími volaniami bez kľúča.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: zaregistruje reláciu na tomto jadre s overovaním s konštantným časom; záznamy uchovávajú iba 16-bajtový MAC; `register_u32` je kompatibilný so staršími volaniami.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bez uchovávania stavu odvodí `CancelKey` z `pid`, `conn_epoch` a verzie protokolu; nečinné relácie nemusia kľúče ukladať.
- `is_ktls_close_notify`: deteguje `EIO` na hraniciach záznamov kTLS.
- `serve_cancel`: spracúva žiadosti o zrušenie na jadre, na ktorom relácia prebieha; zlyhania overenia nevyvolajú `AbortToken`.
- `Shutdown`: klonuje zdieľaný zámok signálov SIGINT/SIGTERM a odošle vysielanie ukončenia; `wait` blokuje až po udalosti a `trigger` ho iniciuje manuálne.

### Klient

- `connect_tcp`: Happy Eyeballs v2, najprv vyrieši názov hostiteľa pre oba adresné priestory a potom striedavo vytvára spojenia.
- `connect_uds`: nadviaže spojenie s lokálnym soketom.
- `dial`: vyberie jednotne podľa `Endpoint`.
- `ReplCfg`, `PgReplClient`: začína sa s `replication=database`, autentifikáciou SCRAM-SHA-256 a voliteľným TLS v používateľskom priestore (bez extrakcie kľúčov); `start_replication` odosiela `START_REPLICATION` a konzumuje až do `CopyBothResponse`, potom vymieňa `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; `stream_mut` umožňuje iným repikačným príkazom opätovne použiť ten istý kanál rámcov.

## Kľúčové prvky dizajnu

Čítacie buffery sa vyberajú z `BufPool`: prvý blok je fixný na 4 KiB a keď rámcik prísť v rámci jedného alebo dvoch čítaní, požičia sa priamo bez kopírovania rámcika po rámciku. Rámciky presahujúce 64 KiB limit poolu sa prepnú na heap bufferoz, pričom kapacita sa zdvojnásobuje podľa aktuálnej veľkosti a čítanie má amortizovanú komplexitu O(n); po úplnom spotrebovaní sa buffery presahujúce 4 čítacie bloky uvoľnia. Zápiskové buffery sa vrátia ihneď po flush a neaktívne spojenia neudržiavajú žiadne buffery v používateľskom priestore.

Zápisy sa združujú rámcik po rámcik. Keď sa skupina presiahne kapacitu prvého segmentu, otvorí sa druhý segment namiesto toho, aby sa celý prvý segment skopíroval do väčšieho buffera; flush odovzdá oba segmenty do jediného `writev` cez `hio_buf::IoPair`, takže pipelinované odpovede zvyčajne viedu k jednému systémovému volaniu.

TLS konfigurácie sú držané rustls za `Arc` — jediným zdieľaným rozhraním v tomto crate; po nadviazaní spojenia každé jadro uchováva iba `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Storno žiadosti môžu dopadnúť na ľubovoľné jadro; `CancelHub` vyberá poštovú schránku iba podľa pid, bez zavádzania zámkov. Cieľové jadro overí 16-bajtový MAC alebo odvodený kľúč porovnaním v konštantnom čase a až po overení notifikuje `AbortSource` tohto jadra reláciu.

Priamy TLS používa `MSG_PEEK` na skúmanie jedného bajtu bez konzumácie príjmovej fronty; handshake, autentifikácia aj repikačné rámciky všetky opätovne používajú ten istý `PgStream` a bufferoz pool na jadro.
