# anydb_fts

Tri sekundárne schopnosti anydb: plnoúplné textové vyhľadávanie, riadková bezpečnosť a clusterové udalostné notifikácie.

Tri subsystémy sú od seba nezávislé a všetky sú navrhnuté podľa modelu single-core ownership: relácie, cache plánov a úchyt úložiska sa cez vlákna nezdieľajú; medzi jadrami sa posielajú správy výhradne cez `hio_mesh`.

## Plnoúplné textové vyhľadávanie

`TsVector` ukladá tokeny usporiadané podľa slovníkového poradia spolu s pozíciami a váhami; `TsQuery` podporuje `&`, `|`, `!` a pozíciálne frázy `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Anglická konfigurácia zahoduje stop words, ale pozíčné počítanie pokračuje nezmenene, takže vzdialenosť fráz cez stop words zodpovedá PostgreSQLu. Tokenizácia vykonáva len prepísanie ASCII na malé písmeno; viacbytové znaky sa zachovávajú v pôvodných bajtoch.

Inverzný index neumiestňuje celú posting list do jedného kľúča. Všetky záznamy zdieľajú prefix `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` umožňuje engineom, ktoré nie sú SQL, použiť logický prefix `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 shard`: kompresovaný shard, hodnota je `roaring::RoaringBitmap`, každý shard má maximálne `2^16` dokumentových offsetov.
- `\x02 || doc_id`: kompaktný riadok odkazujúci z dokumentu na úchyt; `\x03 || typ || úchyt`: odkaz z úchytu na číslo dokumentu.
- `\x04 || token || \x01 || doc_id`: online zápisové inkrementy `+1` / `-1`.
- `\x06 || doc_id`: kompletný `tsvector`, číta sa len pri presnej validácii fráz alebo zoradenia.
- `\x07 || doc_id`: štatistický riadok BM25, kóduje dĺžku dokumentu a frekvenciu každého tokenu; pre zoradenie sa nemusí prečítať celý vektor.

Dokumentové čísla prideluje séria `GinDoc` v `anydb_autoid`; reštart, odstraňovanie a kompresia ich nikdy neznižujú.

Bólovské vyhodnocovanie najprv preloží dotaz na postfixový program a potom ho vykonáva iteratívne, bez vytvárania zabalených future pre každý uzol. `Not` používa streamovú komplementárnu sken dokumentových riadkov bez predchádzajúcej materializácie všetkých dokumentov; negatívne členy `And` sa odčítavajú priamo z výsledku predchádzajúceho člena. Negácia fráz a váhová negácia stále vyžadujú presnú validáciu podľa pozície alebo váhy, preto sa zachováva celá množina kandidátov, ktorú zúži revalidácia do tabuľky. Revalidácia do tabuľky číta vektory a úchyty stránkovane podľa `SCAN_PAGE`; široké dotazy nebudú súčasne držať všetky vektory v pamäti.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

V produkčnom prostredí `TiKvGinStore` viaže `GinStore` na aktuálne `SqlTxn`; každá metóda čítania a zápisu najprv skontroluje a aplikuje `TimeoutBudget` volajúceho, a vypršaný rozpočet vráti `Error::Timeout` pred odoslaním dávkovej požiadavky. Ostatné implementácie `GinStore` slúžia na zabudovanie a testovanie.

## Riadková bezpečnosť

`RlsPolicy` zodpovedá jednému riadku `pg_policy`. `RlsPlanner::compile` preloží jeden `RlsRequest` na `using`, `check`, bezpečnostnú bariéru a kľúč cache plánov.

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

Kompozičné pravidlá sú v súlade s PostgreSQLom: `PERMISSIVE` politiky sa najprv spoja pomocou `OR`, `RESTRICTIVE` potom pomocou `AND`, medzi tými dvoma skupinami `AND`. Ak neexistuje žiadna aplikovateľná permissívna politika, predvolene sa zamietne. Prázdny `role_li` politiky označuje `PUBLIC`.

`WITH CHECK` pokrýva `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` a `COPY FROM`. Ak aktualizácia neobsahuje `WITH CHECK`, použije sa `USING`. Neúspešná validácia vráti `Error::RlsViolation` so SQLSTATE `42501`; chybová hláška identifikuje prvú politiku, ktorá skutočne prispela výrazom `WITH CHECK`, nie politiku len zapojenú do `USING` alebo len použitú pre `SELECT`.

`LEAKPROOF` bariéra rozdelí policy predikát na dve časti:

- `barrier.pushdown` obsahuje len leakproof výrazy, ktoré možno bezpečne presunúť do úložiska alebo indexu;
- `barrier.local` obsahuje zvyšné výrazy, ktoré musia byť vyhodnotené nad bariérou.

Neleakproof podmienka poskytnutá používateľom sa nikdy nevykoná pred policy predikátom; `1 / (secret - 10)` nevidí riadky skryté politikou. `AND` sa rozdelí člen po člene; ak v `OR` je aspoň jeden ne-leakproof odnož, celý `OR` zostáva lokálne.


Kľúč cache plánov `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` obsahuje efektívnu rolu po vyriešení bezpečnostného kontextu pohľadu a rozsah režimu A zapísaný do predikátu. Pohľad `SECURITY DEFINER` spája politiky podľa roly vlastníka a explicitne prenáša cez `SecurityMode::definer` praporky `bypass_rls`/`is_owner` vlastníka, takže volajúci s `BYPASSRLS` alebo vlastníctvom tabuľky nemôže zosilniť práva funkcie; `SECURITY INVOKER` používa vlastné praporky volajúceho.

`INSERT ... ON CONFLICT DO UPDATE` aj `MERGE` v jednom vyjadrení môžu prejsť cez viacero odnoží. `RlsPlan::branch_check_li` a `branch_using_li` uchovávajú nezávislé predikáty pre každú akciu; `enforce_branch` a `visible_branch` validujú len skutočne vykonanú odnož, `enforce` zachováva konzervatívny `AND` pre všetky odnože.

`FilterPlan::barrier` udáva, či po zlúčení policy predikátu s používateľskou podmienkou je bariéra stále potrebná; aj keď všetky politiky sú leakproof, ak používateľská podmienka nie je leakproof, táto vlajka zostáva pravdivá.

## Clusterové notifikácie

`NotifyBuffer` dočasne ukladá `NOTIFY` v rámci transakcie:

- Maximálna veľkosť payloadu 8000 bajtov, maximálna dĺžka mena kanála 63 bajtov;
- Odstránenie duplicit `(kanál, payload)` v rámci tej istej transakcie;
- `SAVEPOINT` zaznamená hĺbku, `RELEASE` zlúči vnútorné notifikácie do nadradenej vrstvy, `ROLLBACK TO` zahodí len vnútornú vrstvu;
- `commit_buffer` zapíše oznámenie o prežití do `MutationOverlay` tej istej transakcie iba vtedy, keď volajúca strana vyvolá `COMMIT`.

Kľúč `SYS_NOTIFY_LOG` má tieto časti:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Všetky skeny a GC začínajú od predpony `(org_id, database_id)` a nie sú viditeľné medzi organizáciami. Časové kocky sa delia podľa fyzických milisekúnd TSO každých 60 sekúnd; GC odstraňuje iba celé kocky a nedotýka sa aktuálnej kocky.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` pri konštrukcii prijíma počiatočný `now_tso` a od tohto časového pečiatkového okamihu začína odoberať, pričom neprehráva staršiu históriu. `poll` zakaždým znova skenuje od tejto vodnej hladiny a odstraňuje duplikáty podľa trvalo uložených kľúčov: kľúče sú zoradené podľa `start_ts`, transakcie sú však viditeľné v poradí potvrdenia; ak by sa na vodnú hladinu použilo poradie kľúčov, neskôr potvrdené dlhé transakcie by sa navždy preskočili. Množina na odstraňovanie duplikátov je cenou za túto správnosť; `advance_since_ts` posúva vodnú hladinu na bezpečnú hranicu potvrdenia pre GC a odstráni všetky kľúče pod touto hranicou, čím udržuje veľkosť množiny pri dlhodobom odbere obmedzenou.

`poll` vloží rámec `'A'` do čakacej fronty cieľovej relácie a prostredníctvom `CoreWakeGate` v `WakeMatrix` prebudí príslušné Worker Core. Bežiace jadrá nevyvolávajú systémové hovory; k skutočnému prebudeniu dôjde iba pri prechode zo spánku. `drain_core_frame_li` odovzdá všetky čakajúce rámce jedného jadra Infra Core, ktoré ich odošle prostredníctvom mesh; `SessionNotifyQueue` napokon zostáva vo vlastníctve samotného Worker Core a uvoľňuje sa volaním `ready_for_query`.

Rámce každej relácie sa odosielajú iba na hranici `ReadyForQuery('I')`. Hranice `T` alebo `E` zostávajú v vyrovnávacej pamäti, takže oznámenia sa nevkladajú medzi viaceré riadky `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Obmedzenia použitia

- Jedno jadro vlastní jeden index a jednu množinu odberov kanálov; pisári nezdieľajú pamäť a medzi jadrami odovzdávajú dáta prostredníctvom `hio_mesh`.
- Polohy v dokumente sa používajú ako `u16`; jeden dokument môže reprezentovať 16383 polôh tokenov.
- Tokenizácia sploňuje iba veľké a malé písmená ASCII; tokenizér nevykonáva stemming a konfigurácia `english` iba odfiltrováva stop slová.
- Operandy polohových fráz musia byť tokeny alebo reťazce fráz; booleovské podvýrazy zapojené do `<->` nedokážu určiť rozsah polôh.
- `NotifyHub` odoberá podľa vodnej hladiny na úrovni Hubu a odstraňovaním duplikátov podľa kľúčov zaručí, že neskôr potvrdené transakcie sa nestratia; trvalo uložený denník sám osebe nie je frontou v poradí potvrdení.
- `drain_core_frame_li` je bodom odovzdávania medzi jadrami: rámce opúšťajú mapovanie Hubu a prostredníctvom mesh dorazia k Workerovi, ktorý vlastní príslušnú reláciu.
- GC pracuje v celých časových kockách a aktuálna kocka sa predčasne nečistí.

## Testovanie

`engine/fts/tests/` pokrýva:

- Prienik vysokofrekvenčných slov medzi fragmentmi a kompresné zlúčenie. Test začína prideľovať čísla dokumentov tesne pred hranicou fragmentov a overuje automatické zlúčenie, manuálne vymazanie prírastkov a konzistentnosť množín zásahov pred a po zlúčení;
- Frázy `<->` a vzdialenosť `<N>`, náhrobné značky a rekonštrukcia;
- Kombinácie uvoľneného a prísneho RLS, predvolené odmietnutie, `42501` pri `WITH CHECK`, overenie vetvení ON CONFLICT/`MERGE`, bariéra `LEAKPROOF`, rozsah schémy A a kľúče vyrovnávacej pamäte plánov;
- Odstraňovanie duplikátov oznámení, návraty pomocou `SAVEPOINT`, zapisovanie denníkov pri potvrdení a vrátení transakcie, izolácia organizácií a databáz, neprehrávanie histórie pri spustení, neskôr potvrdené transakcie, odovzdávanie rámcov medzi jadrami, prebúdzanie spiacich jadier a hranice rámcov `ReadyForQuery('I')`.
