# anydb_fts

anydb:s tre sekundära förmågor: fulltextsökning, radnivåsäkerhet och meddelanden om klusterevenemang.

De tre delsystemen är oberoende av varandra och utformade med ägande per kärna: sessioner, plan-cache och lagringshandtag delas inte mellan trådar, och mellan kärnor skickas endast meddelanden via `hio_mesh`.

## Fulltextsökning

`TsVector` lagrar token, positioner och vikter i ordboksordning; `TsQuery` stöder `&`, `|`, `!` och positionfraser med `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Den engelska konfigurationen bortser stoppord, men positionsräknaren fortsätter som vanligt, så avståndet mellan token över stoppord blir detsamma som i PostgreSQL. Ordsegmenteringen utför endast ASCII-litetskonvertering; flerbitstecken behålls i sin ursprungliga byteform.

Det inversa indexet placerar inte en hel posting list i en enda nyckel. Alla rader delar prefixet `t{phys}_i{idx}{scope}`, och `ShardedGin::with_prefix` tillåter icke-SQL-motorer att istället använda prefixlogiken `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48-fragment`: komprimerade fragment där värdet är en `roaring::RoaringBitmap`, med högst `2^16` dokumentoffsets per fragment.
- `\x02 || doc_id`: en kompakt rad från dokument till handtag; `\x03 || typ || handtag`: från handtag till dokumentnummer.
- `\x04 || token || \x01 || doc_id`: inkrement på `+1` / `-1` för online-skrivningar.
- `\x06 || doc_id`: en komplett `tsvector` som endast läses vid exakt validering av fraser eller sortering.
- `\x07 || doc_id`: BM25-statistikrad som kodar dokumentlängd och termfrekvens för varje token, så att sortering inte behöver läsa om hela vektorn.

Dokumentnummer allokeras av `GinDoc`-sekvensen i `anydb_autoid` och återställs aldrig vid omstart, radering eller komprimering.

Boolesk utvärdering kompilerar först frågan till ett postfixprogram och exekverar det sedan iterativt, utan att skapa inkapslade futures för varje nod. `Not` skannar dokumentraderna med en strömbaserad komplementoperation och materialiserar inte längre alla dokument i förväg; negativa termer i `And` subtraheras direkt från föregående terms resultat. Negation av fraser och viktade termer kräver fortfarande exakt validering utifrån position eller vikt, så alla kandidater behålls och filtreras genom återgång till tabellen. Återgång till tabellen läser vektorer och handtag sidvis enligt `SCAN_PAGE`, så breda frågor håller inte alla vektorer i minnet samtidigt.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

I produktionsmiljö binder `TiKvGinStore` `GinStore` till den aktuella `SqlTxn`; varje läs- och skrivmetod kontrollerar och tillämpar först anroparens `TimeoutBudget`, och en utgången budget returnerar `Error::Timeout` innan batchförfrågningar skickas. Övriga `GinStore`-implementationer kan användas för inbäddning och testning.

## Radnivåsäkerhet

`RlsPolicy` motsvarar en rad i `pg_policy`. `RlsPlanner::compile` kompilerar en `RlsRequest` till `using`, `check`, en säkerhetsbarriär och en plan-cache-nyckel.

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

Kombinationsreglerna följer samma principer som PostgreSQL: `PERMISSIVE`-policyer kombineras först med `OR`, `RESTRICTIVE`-policyer med `AND`, och de två grupperna kombineras med `AND`. Om ingen tillämplig permissiv policy finns nekas åtkomst som standard. En tom `role_li` i en policy representerar `PUBLIC`.

`WITH CHECK` omfattar `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` och `COPY FROM`. Om en uppdateringsinstruktion inte anger `WITH CHECK` återgår den till `USING`. En misslyckad validering returnerar `Error::RlsViolation` med SQLSTATE `42501`; felmeddelandet anger den första policy som faktiskt bidrog med ett `WITH CHECK`-uttryck, inte en policy som endast deltog i `USING` eller endast användes för `SELECT`.

`LEAKPROOF`-barriären delar upp policyns predikat i två delar:

- `barrier.pushdown` innehåller endast leakproof-uttryck och kan säkert skjutas ner till lagringen eller indexet;
- `barrier.local` innehåller övriga uttryck och måste utvärderas ovanför barriären.

Användarangedda icke-leakproof-villkor exekveras aldrig före policyns predikat; `1 / (secret - 10)` kan inte se de rader som döljs av policyn. `And` delas upp term för term, och om en enda gren i en `Or` är icke-leakproof stannar hela `Or` lokalt.


Plan-cache-nyckeln `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` innehåller den effektiva rollen efter tolkning av vyns säkerhetskontext samt det mönster-A-omfång som fastställts i predikatet. Vyer med `SECURITY DEFINER` matchar policyer utifrån ägarrollen och bär explicit ägarens `bypass_rls`/`is_owner`-flaggor via `SecurityMode::definer`, varför varken anropare med `BYPASSRLS` eller tabellägare kan höja behörigheterna för funktionen; `SECURITY INVOKER` använder anroparens egna flaggor.

`INSERT ... ON CONFLICT DO UPDATE` och `MERGE` kan i en och samma instruktion följa flera grenar. `RlsPlan::branch_check_li` och `branch_using_li` behåller separata predikat för varje åtgärd; `enforce_branch` och `visible_branch` validerar endast den gren som faktiskt exekveras, medan `enforce` behåller en konservativ `AND`-kombination av alla grenar.

`FilterPlan::barrier` anger om en barriär fortfarande behövs efter att policyns predikat och användarens villkor slagits samman. Även om policyn är helt leakproof är flaggan sann så länge användarens villkor inte är leakproof.

## Klustermeddelanden

`NotifyBuffer` buffrar tillfälligt `NOTIFY`-meddelanden inom en transaktion:

- maximal nyttolast på 8000 byte och maximalt 63 byte för kanalnamn;
- (kanal, nyttolast) dedupliceras inom samma transaktion;
- `SAVEPOINT` registrerar djupet; `RELEASE` slår samman meddelanden från inre nivåer med den överordnade nivån, medan `ROLLBACK TO` endast kastar bort meddelanden från inre nivåer;
- `commit_buffer` skriver endast livsmeddelanden till `MutationOverlay` för samma transaktion när anroparen anropar `COMMIT`.

Nycklarna för `SYS_NOTIFY_LOG` är:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Alla skanningar och GC börjar med prefixet `(org_id, database_id)` och är inte synliga mellan organisationer. Tidsintervallen delas upp enligt TSO i fysiska millisekunder om 60 sekunder. GC tar endast bort hela intervall och rör inte det aktuella intervallet.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Vid konstruktionen tar `NotifyHub` emot en startande `now_tso` och börjar prenumerera från den tidsstämpeln utan att spela upp tidigare historik. `poll` skannar om från den nivån varje gång och avlägsnar dubbletter baserat på de persistenta nycklarna: nycklarna sorteras efter `start_ts`, men transaktioner blir synliga i den ordning de commitas. Om nyckelordningen används som vattennivå kommer sena, långvariga transaktioner att hoppas över permanent. Samlingen av avlägsnade dubbletter är priset för denna korrekthet; `advance_since_ts` flyttar vattennivån fram till den commit-gräns som är säker för GC och rensar alla nycklar under gränsen, så att samlingens storlek förblir begränsad vid långvarig prenumeration.

`poll` placerar ram `'A'` i mål-sessionens kö och väcker sedan motsvarande Worker Core via `CoreWakeGate` i `WakeMatrix`. En kärna som körs genererar inga systemanrop; endast vid insomningskanten sker en verklig väckning. `drain_core_frame_li` överlämnar alla väntande ramar från en kärna till Infra Core, som skickar dem via mesh. Slutligen innehas `SessionNotifyQueue` av Worker Core själv, som anropar `ready_for_query` för att frigöra den.

Ramar för varje session skickas endast vid gränsen `ReadyForQuery('I')`. Vid gränser `T` eller `E` fortsätter de att cachas, så meddelanden infogas inte mitt bland flera `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Användningsbegränsningar

- Ett index och en samling kanalprenumerationer ägs av en enda kärna. Skrivare delar inte minne, utan leverans mellan kärnor sker via `hio_mesh`.
- Dokumentpositioner använder `u16`, vilket gör att ett dokument kan representera 16383 tokenpositioner.
- Tokeniseringen normaliserar endast ASCII-skriftläge; tokeniseraren utför ingen stamning, och konfigurationen `english` filtrerar endast stoppord.
- Operanderna för positionsfraser måste vara tokener eller kedjor av fraser; när booleska deluttryck ingår i `<->` kan inga positionsintervall anges.
- `NotifyHub` prenumererar enligt vattennivån på Hub-nivå och använder nyckelbaserad avdubblettering för att säkerställa att sena transaktioner inte går förlorade; den persistenta loggen i sig är inte en kö i commit-ordning.
- `drain_core_frame_li` är överlämningspunkten mellan kärnor: ramarna lämnar Hub-mappningen och når via mesh den Worker som äger sessionen.
- GC utförs i enheter av hela tidsintervall; det aktuella intervallet rensas inte i förväg.

## Testning

`engine/fts/tests/` täcker:

- Snitt och komprimerad sammanslagning av högfrekventa ord över shard-gränser. Testet börjar allokera dokumentnummer före shard-gränsen och verifierar automatisk sammanslagning, inkrementell rensning vid manuell tömning samt att träffmängderna är identiska före och efter sammanslagning;
- Fraser med `<->` och avstånd med `<N>`, tombstones och återuppbyggnad;
- Kombinationer av RLS i löst och strikt läge, standardavvisning, `42501` för `WITH CHECK`, grenvalidering för ON CONFLICT/`MERGE`, `LEAKPROOF`-barriärer, omfång för mönster A samt nycklar för plan-cache;
- Avdubblettering av meddelanden, rollback av `SAVEPOINT`, skrivning av loggar vid commit/rollback, isolering av organisationer och databaser, att start-historik inte spelas upp, sena transaktioner, överlämnande av ramar mellan kärnor, väckning av sovande kärnor samt ramgränser för `ReadyForQuery('I')`.
