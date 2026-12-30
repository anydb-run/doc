# anydb_fts

Tři sekundární schopnosti anydb: plnětextové vyhledávání, zabezpečení na úrovni řádků a oznámení o událostech clusteru.

Tři subsystémy jsou navzájem nezávislé a všechny jsou navrženy podle principu vlastnictví jednoho jádra: relace, mezipaměť plánů a držitele úložiště se nesdílejí mezi vlákny, mezi jádry se zprávy předávají pouze prostřednictvím `hio_mesh`.

## Plnětextové vyhledávání

`TsVector` ukládá tokeny, jejich pozice a váhy seřazené podle slovníkového pořadí; `TsQuery` podporuje operátory `&`, `|`, `!` a frázové operátory podle pozice `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Anglická konfigurace odstraňuje stop slova, ale počítání pozic pokračuje normálně, takže vzdálenost mezi slovy ve frázích přes stop slova odpovídá PostgreSQL. Tokenizace provádí pouze převod ASCII znaků na malá písmena; vícebajtové znaky se ponechávají v původní bajtové podobě.

Invertní index neukládá celý posting list do jednoho klíče. Všechny řádky sdílejí předponu `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` umožňuje ne-SQL enginům nahradit ji logickou předponou `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 fragment`: komprimovaný fragment, jehož hodnotou je `roaring::RoaringBitmap`; každý fragment obsahuje nejvýše `2^16` posunů dokumentů.
- `\x02 || doc_id`: kompaktní řádek mapující dokument na držitele; `\x03 || typ || držitel`: mapování držitele na číslo dokumentu.
- `\x04 || token || \x01 || doc_id`: inkrementální hodnoty `+1` / `-1` při online zápisu.
- `\x06 || doc_id`: kompletní `tsvector`, který se načítá pouze při přesné kontrole frází nebo řazení.
- `\x07 || doc_id`: řádek statistik BM25 kódující délku dokumentu a četnost každého tokenu; při řazení není třeba znovu načítat celý vektor.

Čísla dokumentů přiděluje posloupnost `GinDoc` v `anydb_autoid`; restartování, mazání ani komprese je nevracejí zpět.

Booleovské vyhodnocování nejprve zkompiluje dotaz do postfixového programu a poté jej iterativně provede, aniž by pro každý uzel vytvářelo zabalené future. `Not` skenuje řádky dokumentů pomocí streamového doplňku a již předem nematerializuje všechny dokumenty; záporné položky v `And` se přímo odečítají od výsledku předchozí položky. Negace frází a negace s váhou stále vyžadují přesnou kontrolu podle pozice nebo váhy, proto se zachovává úplná množina kandidátů a ta se zužuje zpětným ověřením proti tabulce. Zpětné ověřování načítá vektory a držitele po stránkách dle `SCAN_PAGE`, takže široké dotazy nemají všechny vektory současně v paměti.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

V produkčním prostředí `TiKvGinStore` váže `GinStore` k aktuálnímu `SqlTxn`; každá metoda čtení a zápisu nejprve zkontroluje a použije `TimeoutBudget` volajícího a po vypršení rozpočtu před odesláním hromadných požadavků vrátí `Error::Timeout`. Zbytek implementace `GinStore` lze použít pro vestavěná řešení a testování.

## Zabezpečení na úrovni řádků

`RlsPolicy` odpovídá jednomu řádku v `pg_policy`. `RlsPlanner::compile` zkompiluje `RlsRequest` na `using`, `check`, bezpečnostní bariéru a klíč mezipaměti plánu.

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

Pravidla kombinace odpovídají PostgreSQL: politiky `PERMISSIVE` se nejprve spojí pomocí `OR`, politiky `RESTRICTIVE` poté pomocí `AND` a obě skupiny se mezi sebou spojí pomocí `AND`. Pokud není k dispozici žádná použitelná uvolněná politika, přístup se výchoze odmítne. Prázdné `role_li` politiky označuje `PUBLIC`.

`WITH CHECK` se vztahuje na `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` a `COPY FROM`. Pokud příkaz UPDATE neobsahuje `WITH CHECK`, použije se `USING`. Neúspěšné ověření vrátí `Error::RlsViolation` se SQLSTATE `42501`; chyba uvádí první politiku, která skutečně přispěla výrazem `WITH CHECK`, nikoli politiku, která se podílela pouze na `USING` nebo byla použita jen pro `SELECT`.

Bariéra `LEAKPROOF` rozděluje predikát politiky na dvě části:

- `barrier.pushdown` obsahuje pouze leakproof výrazy a lze ji bezpečně posunout dolů do úložiště nebo indexu;
- `barrier.local` obsahuje zbývající výrazy a musí být vyhodnocena nad bariérou.

Uživatelsky poskytnuté podmínky, které nejsou leakproof, se nikdy nevyhodnotí před predikátem politiky; výraz `1 / (secret - 10)` tak nevidí řádky skryté politikou. `AND` se rozkládá po položkách; jakmile některá větev `OR` obsahuje ne-leakproof výraz, celý `OR` zůstává lokální.


Klíč mezipaměti plánu `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` obsahuje platnou roli po rozboru bezpečnostního kontextu zobrazení a také doménu režimu A, která byla pevně začleněna do predikátu. Zobrazení `SECURITY DEFINER` porovnává politiky podle role vlastníka a prostřednictvím `SecurityMode::definer` explicitně přenáší příznaky vlastníka `bypass_rls`/`is_owner`; volající s `BYPASSRLS` nebo s identitou vlastníka tabulky proto nemohou zvýšit oprávnění této funkce. `SECURITY INVOKER` používá příznaky samotného volajícího.

Příkazy `INSERT ... ON CONFLICT DO UPDATE` a `MERGE` mohou v jediném příkazu projít více větvemi. `RlsPlan::branch_check_li` a `branch_using_li` uchovávají pro každou akci samostatný predikát; `enforce_branch` a `visible_branch` ověřují pouze skutečně provedenou větev, zatímco `enforce` zachovává konzervativní `AND` všech větví.

`FilterPlan::barrier` označuje, zda je po sloučení predikátu politiky s uživatelskými podmínkami stále potřeba bariéra; i když jsou všechny politiky leakproof, tento příznak zůstává pravdivý, pokud uživatelské podmínky leakproof nejsou.

## Oznámení clusteru

`NotifyBuffer` dočasně ukládá `NOTIFY` během transakce:

- maximální velikost užitečného zatížení je 8000 bajtů a názvu kanálu 63 bajtů;
- ve stejné transakci se duplikáty `(kanál, užitečné zatížení)` odstraňují;
- `SAVEPOINT` zaznamenává hloubku; `RELEASE` sloučí oznámení z vnitřní úrovně s rodičovskou úrovní, zatímco `ROLLBACK TO` pouze zahodí oznámení z vnitřních úrovní;
- `commit_buffer` zapíše oznámení o přežití do `MutationOverlay` stejné transakce pouze tehdy, když volající provede `COMMIT`.

Klíč pro `SYS_NOTIFY_LOG` je:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Všechny skeny i GC začínají předponou `(org_id, database_id)` a nejsou viditelné napříč organizacemi. Časové kbelíky se rozdělují podle fyzických milisekund TSO každých 60 sekund; GC odstraňuje pouze celé kbelíky a nedotýká se aktuálního kbelíku.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` při konstrukci přijímá startovní `now_tso` a odebírání zahajuje od tohoto časového razítka; dřívější historii nepřehrává. `poll` pokaždé znovu skenuje od této vodní hladiny a odstraňuje duplikáty podle trvalých klíčů: klíče jsou seřazeny podle `start_ts`, transakce jsou však viditelné v pořadí potvrzení – pokud by se vodní hladina řídila pořadím klíčů, dlouhé transakce potvrzené později byly by trvale přeskočeny. Soubor pro odstraňování duplikátů je cenou za tuto korektnost; `advance_since_ts` posouvá vodní hladinu na bezpečnou hranici potvrzení pro GC a odstraňuje všechny klíče pod touto hranicí, takže velikost souboru zůstává i při dlouhodobém odběru omezená.

`poll` vloží rámec `'A'` do fronty cílové relace a prostřednictvím `CoreWakeGate` v `WakeMatrix` probudí odpovídající Worker Core; běžící jádro nevyvolává systémové volání, skutečné probuzení nastává pouze při přechodu ze spánku. `drain_core_frame_li` předá všechna připravená rámce jednoho jádra Infra Core, která je odešle přes mesh; `SessionNotifyQueue` nakonec vlastní samotný Worker Core a uvolní ji voláním `ready_for_query`.

Rámce každé relace se odesílají pouze na hranici `ReadyForQuery('I')`. Na hranicích `T` nebo `E` se nadále ukládají do mezipaměti, takže oznámení nebudou zasunuta mezi více řádky `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Omezení použití

- Jedno jádro vlastní jeden index i jednu sadu odběrů kanálů; pisatelé nesdílejí paměť, mezi jádry se přenáší prostřednictvím `hio_mesh`.
- Poloha v dokumentu se používá jako `u16`, takže jeden dokument dokáže reprezentovat 16383 pozic tokenů.
- Tokenizace skládá pouze ASCII velká a malá písmena; tokenizátor neprovádí stemming a konfigurace `english` pouze odfiltrovává stop slova.
- Operandy polohových frází musí být tokeny nebo řetězce frází; booleovské podvýrazy zapojené do `<->` nemohou poskytnout rozsah poloh.
- `NotifyHub` odebírá podle vodní hladiny na úrovni Hubu a pomocí odstraňování duplikátů podle klíčů zaručuje, že později potvrzené transakce nebudou ztraceny; samotný trvalý protokol není frontou v pořadí potvrzení.
- `drain_core_frame_li` je bodem předání mezi jádry: rámce opouštějí mapování Hubu a přes mesh dorazí k Workerovi, který vlastní danou relaci.
- GC pracuje v jednotkách celých časových kbelíků a aktuální kbelík se předčasně nečistí.

## Testy

`engine/fts/tests/` pokrývá:

- Průnik vysokofrekvenčních slov napříč shardy a kompresní slučování. Test začíná přidělovat čísla dokumentů těsně před hranicí shardů a ověřuje automatické slučování, ruční vyprázdnění přírůstku i shodu množin zásahů před a po slučování;
- Fráze `<->` a vzdálenost `<N>`, tombstone a rekonstrukce;
- Kombinace uvolněného a přísného RLS, výchozí odmítnutí, `42501` u `WITH CHECK`, ověření větví ON CONFLICT/`MERGE`, bariéra `LEAKPROOF`, rozsah schématu A a klíč mezipaměti plánu;
- Odstraňování duplikátů oznámení, vrácení `SAVEPOINT`, zapis protokolu potvrzení/vrácení, izolace organizace a databáze, nepřehrávání historie při spuštění, později potvrzené transakce, předávání rámců mezi jádry, probuzení jádra ze spánku a hranice rámců `ReadyForQuery('I')`.
