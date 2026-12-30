# anydb_fts

Capacitățile de nivel secundar ale anydb: căutare full-text, securitate la nivel de rând și notificări de evenimente la nivel de cluster.

Cele trei subsisteme sunt independente unele de altele, toate fiind proiectate pe proprietate de nucă unică: sesiunile, memoria cache de planuri și manejele de stocare nu sunt partajate între fire de execuție, iar între nucă se transmit exclusiv mesaje prin `hio_mesh`.

## Căutare full-text

`TsVector` stochează termeni, poziții și ponderi aranjați în ordine lexicografică; `TsQuery` suportă fraze poziționale cu `&`, `|`, `!` și `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Configurarea pentru engleză elimină cuvintele de oprire, dar numărătoarea pozițiilor avansează normal, astfel încât distanța frazelor peste cuvintele de oprire corespunde celei din PostgreSQL. Tokenizarea efectuează doar reducerea la minuscule ASCII; caractele multibyte sunt păstrate pe octeții originali.

Indicele invers nu pune întreaga listă de posting într-o singură cheie. Toate liniile împărtășesc prefixul `t{phys}_i{idx}{scope}`, iar `ShardedGin::with_prefix` permite motoarelor non-SQL să înlocuiască cu prefixul logic `v{org}{db}V{ver}`:

- `\x00 || termen || \x01 || fragment u48`: fragmente comprimate, valoarea fiind `roaring::RoaringBitmap`, fiecare fragment conținând cel mult `2^16` offseturi de documente.
- `\x02 || doc_id`: linii compacte de la document la manej; `\x03 || tip || manej`: de la manej la numărul de document.
- `\x04 || termen || \x01 || doc_id`: incrementuri de scriere online `+1` / `-1`.
- `\x06 || doc_id`: `tsvector` complet, citit doar la verificarea exactă a frazelor sau a ordonării.
- `\x07 || doc_id`: linii statistice BM25, care codifică lungimea documentului și frecvența fiecărui termen, astfel încât ordonarea nu necesită recitirea vectorului complet.

Numerele de document sunt alocate de secvența `GinDoc` din `anydb_autoid`; restartul, ștergerea și compactarea nu le inversează niciodată.

Evaluarea booleană compilează mai întâi interogarea într-un program sufix, apoi îl execută iterativ, fără a crea un future împachetat pentru fiecare nod. `Not` scanează liniile de documente prin complementaritate în flux, fără a materializa mai întâi toate documentele; termenii negativi din `And` sunt dedusși direct din rezultatul termenului anterior. Negarea frazelor și negarea ponderată necesită totuși verificare exactă pe poziție sau pe greutate, așadar se păstrează candidații din mulțimea completă, iar verificarea prin revenire la tabel îi restrânge. Verificarea prin revenire la tabel citește vectorii și manejele pe pagini de `SCAN_PAGE`, astfel încât interogările largi nu mențin simultan toți vectorii în memorie.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

În mediu de producție, `TiKvGinStore` leagă `GinStore` de `SqlTxn` curent; fiecare metodă de citire/scriere verifică și aplică întâi `TimeoutBudget`-ul apelantului, iar bugetele expirate returnează `Error::Timeout` înainte de trimiterea cererilor în lot. Celelalte implementări ale `GinStore` pot fi folosite pentru integrare și testare.

## Securitate la nivel de rând

`RlsPolicy` corespunde unei linii din `pg_policy`. `RlsPlanner::compile` compilează un `RlsRequest` în `using`, `check`, barieră de securitate și cheie de memorie cache de planuri.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Regulile de combinare sunt compatibile cu PostgreSQL: politicile `PERMISSIVE` se combină mai întâi cu `OR`, apoi politicile `RESTRICTIVE` cu `AND`, iar între cele două grupuri se folosește `AND`. Când nu există nicio politică permisivă aplicabilă, se refuză implicit. Un `role_li` gol al politicii înseamnă `PUBLIC`.

`WITH CHECK` acoperă `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` și `COPY FROM`. Dacă o instrucțiune de actualizare nu specifică `WITH CHECK`, se revine la `USING`. Eșecul verificării returnează `Error::RlsViolation`, cu SQLSTATE `42501`; eroarea raportează prima politică care a contribut cu o expresie `WITH CHECK`, nu una care participă doar la `USING` sau este folosită exclusiv pentru `SELECT`.

Bariera `LEAKPROOF` împarte predicatul politicii în două părți:

- `barrier.pushdown` conține doar expresii leakproof, care pot fi pushate în siguranță către stocare sau index;
- `barrier.local` conține expresiile rămase și trebuie evaluat deasupra barierei.

Condițiile non-leakproof furnizate de utilizator nu se execută niciodată înainte de predicatul politicii; `1 / (secret - 10)` nu vede liniile ascunse de politică. `AND` se descompune termen cu termen, iar dacă un ramură din `OR` este non-leakproof, întregul `OR` rămâne local.


Cheia de memorie cache de planuri `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` include rolul efectiv după rezolvarea contextului de securitate al vederii, precum și domeniul modul A fixat în predicat. Vederile `SECURITY DEFINER` potrivesc politicile după rolul proprietar și poartă explicit, prin `SecurityMode::definer`, flagurile `bypass_rls`/`is_owner` ale proprietarului, astfel încât un apelant cu `BYPASSRLS` sau identitate de proprietar al tabelului nu poate escalada privilegiile funcției; `SECURITY INVOKER` folosește propriile flaguri ale apelantului.

O instrucțiune `INSERT ... ON CONFLICT DO UPDATE` sau `MERGE` poate parcurge mai multe ramuri. `RlsPlan::branch_check_li` și `branch_using_li` păstrează un predicat independent pentru fiecare acțiune; `enforce_branch` și `visible_branch` verifică doar ramura efectiv executată, iar `enforce` păstrează `AND` conservator pentru toate ramurile.

`FilterPlan::barrier` indică dacă bbaraia este încă necesară după combinarea predicatului politicii cu condițiile utilizatorului; chiar dacă toate politicile sunt leakproof, flagul rămâne adevărat atâta timp ce condițiile utilizatorului nu sunt leakproof.

## Notificări de cluster

`NotifyBuffer` stochează provizoriu `NOTIFY` în cadrul unei tranzacții:

- Limita de sarcină este de 8000 de octeți, limita numelui de canal este de 63 de octeți;
- Deduplicare a `(canal, sarcină)` în aceeași tranzacție;
- `SAVEPOINT` înregistrează adâncimea, `RELEASE` unifică notificările din straturile interioare în stratul părinte, iar `ROLLBACK TO` elimină doar cele din straturile interioare;
- `commit_buffer` scrie notificarea de supraviețuire în `MutationOverlay`-ul aceleiași tranzacții doar atunci când apelantul execută `COMMIT`.

Cheia pentru `SYS_NOTIFY_LOG` este:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Toate scanările și GC-ul încep de la prefixul `(org_id, database_id)` și nu sunt vizibile între organizații. Intervalele de timp sunt împărțite în segmente de 60 de secunde, măsurate în milisecunde fizice TSO; GC-ul șterge doar segmente întregi și nu atinge segmentul curent.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

La creare, `NotifyHub` primește `now_tso` de pornire și începe abonarea de la acest timestamp, fără a retransmite istoricul anterior. Fiecare apel `poll` reia scanarea de la acest nivel și elimină duplicatele pe baza cheilor persistente: cheile sunt sortate după `start_ts`, dar tranzacțiile devin vizibile în ordinea confirmării; dacă ordinea cheilor ar fi folosită ca nivel, tranzacțiile lungi confirmate târziu ar fi omise permanent. Colecția de deduplicare reprezintă prețul plătit pentru această corectitudine; `advance_since_ts` avansează nivelul până la limita de confirmare sigură pentru GC și curăță toate cheile de sub această limită, menținând astfel dimensiunea colecției mărginită în cazul abonărilor pe termen lung.

`poll` plasează cadrul `'A'` în coada sesiunii țintă, apoi trezește Worker Core-ul corespunzător prin `CoreWakeGate` din `WakeMatrix`; nucleele în execuție nu generează apeluri de sistem, trezirea reală având loc doar la ieșirea din starea de somn. `drain_core_frame_li` transferă toate cadrele așteptate ale unui nucleu către Infra Core, care le trimite prin mesh; în final, `SessionNotifyQueue` este deținut de Worker Core-ul însuși și eliberat prin apelarea `ready_for_query`.

Cadrele fiecărei sesiuni sunt trimise doar la limita `ReadyForQuery('I')`. La limitele `T` sau `E` acestea rămân în cache, astfel încât notificările nu se inserează între mai multe rânduri `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Constrângeri de utilizare

- Un index și o colecție de abonamente la canale sunt deținute de un singur nucleu; scriitorii nu partajează memoria, iar comunicarea între nuclee se face prin `hio_mesh`.
- Pozițiile din document folosesc `u16`, permițând unui singur document să reprezinte 16383 de poziții de termeni.
- Tokenizarea reduce doar literele mari și mici din ASCII; tokenizatorul nu efectuează stemming, iar configurația `english` filtrează doar cuvintele oprite.
- Operanzii pentru frazele de poziție trebuie să fie termeni sau lanțuri de fraze; subexpresiile booleene care participă la `<->` nu pot furniza un interval de poziții.
- `NotifyHub` se abonează pe baza nivelului la nivel de Hub și se bazează pe deduplicarea cheilor pentru a garanta că tranzacțiile confirmate târziu nu sunt pierdute; jurnalul persistent în sine nu este o coadă ordonată după confirmare.
- `drain_core_frame_li` este punctul de predare între nuclee: cadrele părăsesc maparea Hub-ului și ajung, prin mesh, la Worker-ul care deține sesiunea respectivă.
- GC-ul operează pe segmente de timp întregi; segmentul curent nu este curățat în avans.

## Testare

`engine/fts/tests/` acoperă:

- Intersecția termenilor frecventi între shard-uri și fuziunea prin compresie. Testul începe alocarea numerelor de documente de dinainte de granița shard-urilor și verifică fuziunea automată, golirea manuală incrementală, precum și coerența colecțiilor de potriviri înainte și după fuziune;
- Fraze `<->` și distanță `<N>`, marcaje funerare și reconstrucție;
- Combinații RLS relaxate/stricte, refuz implicit, `42501` din `WITH CHECK`, validarea ramurilor ON CONFLICT/`MERGE`, bariera `LEAKPROOF`, domeniul de aplicare al modelului A și cheia de cache a planului;
- Deduplicarea notificărilor, rollback-ul `SAVEPOINT`, scrierea în jurnal la confirmare/rollback, izolarea organizațiilor și a bazelor de date, neretransmiterea istoricului la pornire, tranzacții confirmate târziu, predarea cadrelor între nuclee, trezirea nucleelor în stare de somn și limitele de cadre `ReadyForQuery('I')`.
