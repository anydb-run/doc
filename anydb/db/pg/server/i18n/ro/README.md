# anydb_pg_server

Mașina de stări a sesiunii PostgreSQL 19 din anydb: autentificare și conectare, dirijare protocoale SQL și replicare, cinci tipuri de expirare, parkare conexiuni inactivate.

## Ce problemă rezolvă

`pg/net` se ocupă doar de trimiterea și primirea de octeți și de negocierea TLS; motorul expune doar interfețe SQL și de replicare, iar între cele două mai lipsește un strat de mașină de stări a protocolului. Acest crate completează acest strat: analizează `StartupMessage` într-o cerere de autentificare, finalizează autentificarea SCRAM-SHA-256 prin rutare organizată, apoi distribuie pachetele ulterioare către `SqlSessionSpi` sau `ReplHandlerSpi` în funcție de sintaxă.

Sesiunea rămâne întotdeauna pe același nucleu `hio` care a acceptat conexiunea. În timpul rularii nu există blocaje inter-nucleu, variabile atomice sau stare de sesiune partajată; conexiunile inactivate nu rețin nici măcar sarcini sau cronometre.

## Arhitectură

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadate despre organizații, baze de date și roluri
      |
      +-- SqlSessionSpi      interogări simple, interogări extinse, execuție și revenire
      +-- ReplHandlerSpi     comenzi replication=database și flux CopyBoth
```

`Server<S, R, A>` este generic pe trei SPI-uri: `S` execută SQL, `R` procesează replicarea, `A` analizează metadatele de autentificare și verifică cota de conexiuni. De asemenea, `SessionOpenSpi` creează instanțele `S` și `R` după autentificarea reușită.

`Server::stat()` returnează `ServerStat` pentru nucleul curent, unde `active()` este numărul de sesiuni înregistrate, iar `idle()` este numărul de conexiuni parcate; ambele sunt contoare `Cell`, pe care un punct de administrare de pe același reactor le poate citi direct.

## Oprire grațioasă

După activarea `stop`, sarcina de acceptare iese, iar `Server::run` efectuează în ordine:

1. extrage fiecare conexiune din tabela de inactivitate, trimite `FATAL 57P01` (`terminating connection due to administrator command`), apoi închide și eliberează slotul;
2. așteaptă finalizarea sesiunilor active în intervalul `ServerCfg::shutdown_grace` (implicit 30 de secunde);
3. la expirare, invocă `CancelRegistry::abort_all` pentru sesiunile încă înregistrate, determinând executorul să revină;
4. Sesiunile care așteaptă între două cadre monitorizează și un jeton de anulare, astfel încât oprirea sau anularea poate trezi citirea și poate reveni înainte; sesiunile încă blocate sunt anulate prin mânerul de sarcină, garantând că oprirea nu așteaptă la infinit.

## Utilizare

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Se construiește o singură dată pe nucleu; CancelCfg este opțional, pentru CancelRequest inter-nucleu.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener este legat de apelant folosind configurația net, vezi examples și testele de integrare.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` transformă `Disabled` în „fără certificat, `SSLRequest` primește `N`", iar respingerea pentru `Require` e amânată la faza de pachet de pornire, astfel încât se poate returna clientului `28000` în loc să se deconecteze direct.

## Pornire și autentificare

`StartupMessage` acceptă `user`, `database`, `options`, `org` și `replication=database`.

Versiunea majoră trebuie să fie 3; dacă versiunea minoră depășește 3.2, se revine la 3.2 și se trimite mai întâi `NegotiateProtocolVersion`. Parametrii de pornire necunoscuți care încep cu `_pq_.` sunt raportați de asemenea prin acest mesaj, astfel încât clientul poate determina ce extensii de protocol nu au fost acceptate.

Sursa organizației se rezolvă în ordinea priorității:

1. `<org>.domain` din SNI TLS;
2. `options -c org=...` sau `-c anydb.org=...`;
3. nume de rol compus `<role>@<org>`;
4. organizația implicită din configurația unei singure organizații sau a unei implementări încorporate.

`EngineAuthSpi` returnează roluri, baze de date și limite de timp izolate la nivel de organizație, sub forma `(org_id, name)`; apoi se verifică `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, iar în caz de depășire se returnează `53300`.

Autentificarea folosește întotdeauna SCRAM-SHA-256; verifierul provine din `OrgRole.credential` al rolului. Dacă `rolvaliduntil` al rolului (`OrgRole.valid_until_us`) a expirat, se respinge tot cu `28P01`; clientul nu poate distinge între o parolă greșită și expirarea acreditivelor. După succes, se transmit în ordinea PG 19: `server_version=19.0`, `server_version_num=190000`, codificarea, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` și `is_superuser`, apoi `BackendKeyData` și primul `ReadyForQuery`.

`SessionIdentity` se scrie o singură dată la autentificare și este partajat ca `Rc<SessionIdentity>` între sesiunile active și cele parcate; numele bazei de date este denumirea nudă, identic cu `pg_database.datname` din catalog.

## Protocol de interogare

Interogările simple se împart pe punctul și de nivel superior; împărțirea folosește analizatorul lexical al `anydb_parser`, deci semicolononele din ghilimele, referințe dolare, comentarii și șiruri cu escape nu se divid greșit. O eroare la o enunțioare oprește enunțurile următoare.

Interogările extinse suportă `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` și `Sync`. După o eroare, pachetele sunt ignorate până la `Sync`; când `Execute` atinge `max_row`, se răspunde `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` returnează `25001` în afara unui bloc de tranzacție, iar în interiorul unei tranzacții se delegă executorului pentru asocierea snapshot-ului de cluster.

## Dirijare replicare

Conexiunea `replication=database` nu este transferată integral către stratul de replicare. Fiecare fragment de interogare simplă este mai întâi verificat pentru a stabili dacă este o comandă de replicare: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` etc. intră în `ReplHandlerSpi`, iar restul rămân SQL. Aceeași conexiune poate executa succesiv `BEGIN`, `COPY ... TO STDOUT` și `START_REPLICATION`, pentru a se adapta la `CreateSubscription` și tablesync din PG 19.

Fluxul returnat de `START_REPLICATION` este codificat cu `CopyBothResponse`, `CopyData`, `CopyDone` și `CommandComplete`, citind în același timp `StandbyStatusUpdate` trimis de partea de abonare.

## Depășire de timp

Toate cele cinci GUC-uri sunt calculate prin `EffectiveTimeout::resolve(session, org, database, role)`, fiecare nivel luând cea mai mică valoare nenulă. `0` indică doar că respectivul nivel nu este configurat și nu poate anula limita nivelului superior; nu există o limită globală rigidă la nivel de rulare.

| GUC | SQLSTATE | Nivel |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, cronometrat doar în timpul așteptării efective a blocării, cu prioritate când expiră simultan cu instrucțiunea |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Depășirea de timp, anularea și deconectarea declanșează mai întâi `AbortToken`, apoi apelează `abort_and_rollback()` pentru a elibera blocările pesimiste și tranzacțiile nesubminate.

Limitele organizației, bazei de date și rolului sunt scrise la autentificare în `SessionIdentity`, care este imuabil; după fiecare `SET`, valorile sunt recalculate conform acestor limite. O conexiune deja autentificată trebuie să se reconecteze pentru a percepe o reducere ulterioară a limitelor din metadate.

Sesiunea expune, de asemenea, `anydb.on_conflict_defer_autoid` (implicit `on`), răspunsul fiind dat direct prin `SET`, `SHOW`, `RESET`.

## Conexiuni inactive

O sesiune intră în stare de deshidratare când este în `ReadyForQuery('I')` și ambele buffere de citire/scriere sunt goale:

- Socket-ul și structura compactă `PgIdleSession` sunt stocate în `anydb_net::IdleConnPool`; această structură are o limită de 112 octeți, iar informațiile de autentificare sunt partajate prin `Rc<SessionIdentity>`, fără a copia identitatea;
- Conexiunile stocate nu păstrează sarcini ale executorului, temporizatoare sau înregistrări de anulare active; în `IdleCancel` se păstrează doar sursa de anulare și o cheie de lungime fixă;
- `GucDelta` și `PrepTable` sunt deținute la cerere prin `Box`; în hibernarea profundă sunt serializate în `DehydratedOverlay` și decodificate la restaurare;
- O dată pe secundă se execută o scanare grosieră pentru `idle_session_timeout`; la o potrivire, conexiunea este recuperată și se trimite `FATAL 57P05`;
- Când conexiunea devine din nou citibilă, este preluată din colecția de conexiuni inactive, se redeschide executorul, se restaurează GUC-urile și instrucțiunile pregătite cu nume, apoi se reia procesarea mesajelor. Căile de preluare și închidere reutilizează `StreamCfg`-ul listenerului, fără a reveni la configurația implicită.

Socket-urile locale nu au o cale de stocare, prin urmare `ServerCfg.idle_park` este dezactivat automat pentru ele, iar sesiunea rămâne activă.

## Anulare

Conexiunile active stochează în `CancelRegistry` un MAC de lungime fixă al cheii. Protocolul 3.0 folosește o cheie de 4 octeți, iar protocolul 3.2 folosește o cheie derivată de 16 octeți; verificarea se face întotdeauna în timp constant.

Conexiunile inactive nu păstrează intrări în `CancelRegistry`, ci doar o intrare stocată care conține sursa de anulare și o cheie de lungime fixă: la primirea unui `CancelRequest`, cheia este derivată din nou și comparată pe baza `pid`, `conn_epoch` și a versiunii de protocol. Anularea este livrată prin `CancelHub` către nucleul căruia îi aparține conexiunea, trezind instrucțiunea așteptată; conexiunile stocate primesc `57014` la următoarea scanare și se închid.

## Securitatea transferului

- `Disabled`: fără certificat, `SSLRequest` răspunde cu `N`, acceptând text clar.
- `Allow`: același listener acceptă atât text clar, cât și TLS, suportând începutul cu `0x16` pentru TLS direct din PG 17 și descărcarea TLS la nivel de kernel.
- `Require`: pornirea în text clar returnează `28000`; și `require_tls` al organizației returnează tot `28000`.

SNI este transmis de componenta de integrare a transportului în timpul `serve_conn`. Listener-ul actual din `pg/net` nu expune SNI; în mediul de producție, punctul de intrare folosește organizația implicită sau `options`/nume de rol compus pentru rutare; în teste, SNI este transmis direct pentru a suprascrie prioritățile.

## Testare

Testele de integrare folosesc conexiuni TCP și TLS reale de tip loopback și implementează executori simulați pentru trei SPI-uri:

- pornire, vârfuri de parametri, `user@org`, `options`, SNI, SCRAM și `28P01`;
- oprire la eroare în cazul mai multor instrucțiuni, câmpuri complete `ErrorResponse`, starea de interogare extinsă `'E'` și recuperare prin `Sync`, `PortalSuspended`;
- amestecarea de SQL și comenzi de replicare pe aceeași conexiune cu `replication=database`;
- cele cinci limite de timp, depășirea limitelor organizației și ocolirea valorii zero, închidere FATAL;
- cele două căi pentru `CancelRequest` — activă și stocată, chei eronate, 3.0 și 3.2;
- stocare/preluare în `IdleTcpSet`, restaurarea GUC-urilor și a instrucțiunilor pregătite, serializarea paginii în hibernare profundă;
- upgrade TLS, TLS direct și răspuns `N` pentru `Disabled`.

Rulare:

```text
cargo nextest run -p anydb_pg_server
```
