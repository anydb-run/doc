# anydb_fts

Az anydb három másodlagos képessége: teljes szöveges keresés, sor szintű biztonság és klaszteres eseményértesítés.

A három alrendszer egymástól független, és mindegyiket magtulajdonos-alapon tervezték: az ülések, a tervgyorsítótár és a tárolási fogantyúk nem oszthatók meg szálak között, magok között kizárólag az `hio_mesh` közvetíti az üzeneteket.

## Teljes szöveges keresés

A `TsVector` szótár szerinti sorrendben rendszerezett tokeneket, pozíciókat és súlyokat tárol; a `TsQuery` támogatja az `&`, `|`, `!` operátorokat és a `<->` pozícióalapú kifejezéseket.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Az angol konfiguráció eldobja a stopszavakat, de a pozíciószámlálás továbbra is folytatódik, így a stopszavakon átívelő kifejezések távolsága megegyezik a PostgreSQLével. A szegmentálás csak ASCII kisbetűs konverziót végez; a többbájtos karaktereket változatlanul, eredeti bájaikban őrzi meg.

A fordított index nem helyez egy teljes posting listát egyetlen kulcsba. Minden sor megosztja a `t{phys}_i{idx}{scope}` előtagot; a `ShardedGin::with_prefix` lehetővé teszi, hogy a nem SQL-motorok `v{org}{db}V{ver}` logikai előtagot használjanak:

- `\x00 || token || \x01 || u48-as fragmentum`: tömörített fragmentum, amelynek értéke `roaring::RoaringBitmap`; minden fragmentum legfeljebb `2^16` dokumentumeltolást tartalmazhat.
- `\x02 || doc_id`: a dokumentumhoz tartozó fogantyú tömör sora; `\x03 || típus || fogantyú`: a fogantyúhoz tartozó dokumentumszám.
- `\x04 || token || \x01 || doc_id`: online írás esetén alkalmazott `+1` / `-1` értékű többlet.
- `\x06 || doc_id`: teljes `tsvector`, amelyet csak kifejezések vagy pontos rendezési ellenőrzés esetén olvasnak be.
- `\x07 || doc_id`: BM25-statisztikai sor, amely a dokumentumhosszt és az egyes tokenek gyakoriságát kódolja, így rendezéskor nem kell újra betölteni a teljes vektort.

A dokumentumszámokat az `anydb_autoid` `GinDoc` szekvenciája osztja ki; újraindítás, törlés vagy tömörítés esetén sem állnak vissza.

A boole-i kiértékelés először utófix alakú programra fordítja a lekérdezést, majd iteratívan hajtja végre, anélkül, hogy minden csomóponthoz csomagolt future-t hozna létre. A `Not` folyamatos komplementer-olvasással vizsgálja végig a dokumentumsorokat, így nem kell előre materializálni az összes dokumentumot; az `And` negatív tételeit közvetlenül levonja az előző tétel eredményéből. A kifejezések és a súlyozott tételek negálásakor továbbra is pozíció- vagy súlyalapú pontos ellenőrzés szükséges, ezért a teljes jelöltkészlet megmarad, és a táblázatba való visszakeresés során szűkítik le. A visszakeresés a `SCAN_PAGE` lapozás szerint olvassa be a vektorokat és fogantyúkat, így széles lekérdezések esetén sem kerül egyszerre minden vektor a memóriába.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

A termelési környezetben a `TiKvGinStore` a `GinStore`-t a jelenlegi `SqlTxn`-hez köti; minden olvasási és írási művelet először ellenőrzi és alkalmazza a hívó fél `TimeoutBudget`-ját, a lejárt időkeret esetén pedig a tömeges kérések elküldése előtt `Error::Timeout` hibát ad vissza. A `GinStore` fennmaradó megvalósítása beágyazott környezetekben és teszteléshez is használható.

## Sor szintű biztonság

Az `RlsPolicy` egy `pg_policy` sorának felel meg. Az `RlsPlanner::compile` egy `RlsRequest`-t `using`, `check`, biztonsági korlát és tervgyorsítótár-kulcs elemekre fordít le.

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

A kombinációs szabályok megegyeznek a PostgreSQLével: a `PERMISSIVE` stratégiák először `OR`-t hajtanak végre, a `RESTRICTIVE` stratégiák pedig `AND`-t; a két csoport között `AND` érvényesül. Ha egyetlen alkalmazható laza stratégia sincs, az alapértelmezés szerint megtagadás következik. Ha egy stratégia `role_li` mezője üres, az a `PUBLIC` szerepet jelöli.

A `WITH CHECK` az `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` és `COPY FROM` műveletekre terjed ki. Ha egy frissítő utasítás nem tartalmaz `WITH CHECK`-et, visszatér az `USING`-hez. Az ellenőrzés sikertelenségekor `Error::RlsViolation` hiba adódik, SQLSTATE értéke `42501`; a hibajelentés az első olyan stratégiát jelöli meg, amely ténylegesen hozzájárult a `WITH CHECK` kifejezéshez, nem pedig azokat, amelyek csak az `USING`-ben vettek részt vagy kizárólag `SELECT` esetén használatosak.

A `LEAKPROOF` korlát a stratégia predikátumát két részre bontja:

- A `barrier.pushdown` kizárólag leakproof kifejezéseket tartalmaz, ezért biztonságosan lefelé tolható a tárolóba vagy az indexbe;
- A `barrier.local` a fennmaradó kifejezéseket tartalmazza, és a korlát felett kell kiértékelni.

A felhasználó által megadott, nem leakproof feltételek soha nem kerülnek a stratégia predikátuma elé; az `1 / (secret - 10)` sem láthatja meg a stratégia által elrejtett sorokat. Az `AND` tételeit egyenként bontják szét; ha egy `OR` bármelyik ága nem leakproof, az egész `OR` helyben marad.


A `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` tervgyorsítótár-kulcs tartalmazza a nézet biztonsági kontextusának feloldása után érvényes szerepet, valamint a predikátumba rögzített A módus hatókörét. A `SECURITY DEFINER` nézetek a tulajdonos szerep alapján választják ki a megfelelő stratégiát, és a `SecurityMode::definer` segítségével kifejezetten továbbítják a tulajdonos `bypass_rls`/`is_owner` jelzőit; ezért még a `BYPASSRLS`-szel rendelkező vagy táblatulajdonosként azonosított hívó sem emelheti ezen függvény jogosultságait. A `SECURITY INVOKER` a hívó saját jelzőit használja.

Egy `INSERT ... ON CONFLICT DO UPDATE` vagy `MERGE` utasítás több ágon is végrehajtható. Az `RlsPlan::branch_check_li` és a `branch_using_li` minden művelethez külön predikátumot tart nyilván; az `enforce_branch` és a `visible_branch` csak a ténylegesen végrehajtott ágat ellenőrzi, míg az `enforce` minden ág konzervatív `AND`-jét megőrzi.

A `FilterPlan::barrier` azt jelzi, hogy a stratégia predikátumának és a felhasználói feltételeknek az egyesítése után továbbra is szükség van-e korlátra; még akkor is igaz marad, ha a stratégia teljesen leakproof, amennyiben a felhasználói feltételek nem leakproof-ek.

## Klaszteres értesítések

A `NotifyBuffer` tranzakción belül ideiglenesen tárolja a `NOTIFY` üzeneteket:

- A terhelés felső határa 8000 bájt, a csatornanévé 63 bájt;
- Ugyanazon tranzakción belül az `(csatorna, terhelés)` párokat deduplikálja;
- A `SAVEPOINT` rögzíti a mélységet; a `RELEASE` a belső értesítéseket egyesíti a szülő szinttel, a `ROLLBACK TO` pedig kizárólag a belső szint értesítéseit dobja el;
- A `commit_buffer` csak akkor írja be az életben maradás-értesítést ugyanazon tranzakció `MutationOverlay`-jébe, ha a hívó fél végrehajtja a `COMMIT`-et.

A `SYS_NOTIFY_LOG` kulcsai:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Minden szkennelés és GC a `(org_id, database_id)` prefixszel kezdődik, és szervezeten át nem látható. Az idődobozokat a TSO fizikai millimásodpercei alapján 60 másodpercenként osztjuk fel; a GC csak a teljes dobozokat törli, a jelenlegi dobozhoz nem nyúl hozzá.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

A `NotifyHub` konstrukciójakor megkapja a beindításkori `now_tso` értéket, és ettől az időbélyegtől kezd előfizetni, a korábbi történelmi adatokat nem játsza vissza. A `poll` minden alkalommal erről a vízállásról kezdi újra a szkennelést, és a tartósított kulcsok alapján eltávolítja a duplikátumokat: a kulcsok `start_ts` szerint rendezettek, a tranzakciók azonban a beküldési sorrendben válnak láthatóvá. Ha a vízálláshoz a kulcsrendet használnánk, a később beküldött, hosszú tranzakciók végleg kimaradnának. A deduplikációs gyűjtemény ennek a helyességnek az ára; az `advance_since_ts` a vízállást a GC-biztonságos beküldési határig emeli, majd az alatti összes kulcsot megtisztítja, így hosszú távú előfizetés esetén a gyűjtemény mérete korlátozott marad.

A `poll` az `'A'` képkockát a cél munkamenet sorába helyezi, majd a `WakeMatrix` `CoreWakeGate`-jén keresztül felébreszti a megfelelő Worker Core-ot. A futó mag nem generál rendszerhívást; csak az alvásba lépés vagy ébredés peremén történik meg a tényleges felébresztés. A `drain_core_frame_li` egy mag összes elküldésre váró képkockáját átadja az Infra Core-nak, amely a meshen keresztül továbbítja őket. Végül a `SessionNotifyQueue`-t maga a Worker Core tartja, és a `ready_for_query` hívásával adja ki.

Minden munkamenet képkockája csak a `ReadyForQuery('I')` peremén kerül kiküldésre. A `T` vagy `E` peremeken továbbra is gyorsítótárazva maradnak, így az értesítések nem kerülhetnek több `DataRow` közé.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Használati korlátozások

- Egy indexet és egy csatorna-előfizetési gyűjteményt egyetlen mag birtokol; az írók nem osztják meg a memóriát, a magok közötti átadás pedig a `hio_mesh` segítségével történik.
- A dokumentum-helyzetekhez `u16`-ot használunk, így egyetlen dokumentum 16383 tokenpozíciót képes reprezentálni.
- A szegmentálás csak az ASCII nagy- és kisbetűit egyesíti; a szegmentáló nem végez törzs-visszavezetést, az `english` konfiguráció pedig kizárólag a talanavakat szűri ki.
- A pozíciós kifejezések operandusai tokenek vagy tokenláncok kell, hogy legyenek; ha egy booleai alkifejezés részt vesz a `<->` műveletben, nem adható meg pozícióintervallum.
- A `NotifyHub` hubszintű vízállás alapján előfizet, a kulcsokon keresztüli deduplikáció pedig garantálja, hogy a később beküldött tranzakciók ne vesszenek el; a tartósított napló önmagában nem a beküldési sorrend szerinti sor.
- A `drain_core_frame_li` a magok közötti átadás pontja: a képkockák elhagyják a Hub leképezését, majd a meshen keresztül eljutnak az adott munkamenetet birtokló Workerhez.
- A GC teljes idődobozokban dolgozik, a jelenlegi dobozt pedig nem tisztítja meg előre.

## Tesztek

Az `engine/fts/tests/` könyvtár a következőket fedezi:

- Frakciók közötti gyakori szavak metszete és tömörített egyesítés. A teszt a frakcióhatár előtt kezdi a dokumentumszámok kiosztását, majd ellenőrzi az automatikus egyesítést, a kézi inkrementális törlést, valamint hogy az egyesítés előtti és utáni találati gyűjtemény megegyezik;
- Kifejezés `<->` és távolság `<N>`, sírlap és újraépítés;
- RLS laza/szigorú kombinációk, alapértelmezett elutasítás, `WITH CHECK` `42501`-es eset, ON CONFLICT/`MERGE` elágazások ellenőrzése, `LEAKPROOF` gát, A sémahatály és a tervek gyorsítótárazási kulcsai;
- Értesítések deduplikációja, `SAVEPOINT` visszavonás, beküldés/visszavonás naplózása, szervezeti és adatbázis-izoláció, beindításkori történelmi adatok nem-visszajátszása, később beküldött tranzakciók, magok közötti képkocka-átadás, alvó magok felébresztése, `ReadyForQuery('I')` képkockaperem.
