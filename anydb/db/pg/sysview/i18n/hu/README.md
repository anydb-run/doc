# anydb_sysview

PostgreSQL 19 virtuális rendszerkönyvtára: valós időben állítja elő a `pg_catalog` és az `information_schema` tartalmát, anélkül, hogy lemezen tárolná, másolná vagy szinkronizálásra várná.

Megoldja a rendszertáblák duzzadásának problémáját többszervezeti környezetekben: egymillió tábla nem eredményez egymillió soros fizikai könyvtárat; az ügyfél által látható objektumok mindig megegyeznek az aktuális könyvtár tartalmával.

## Vizsgálat

A `VirtualSysTableScan` blokkfolyamként adja ki a sorokat. Enumerálás közben a memóriaigény állandó; az `oid = X`, `attrelid = X` vagy `(relnamespace, relname)` predikátumokat egyetlen `SYS_META_OID` pontlekérdezésként értékeli ki, így nem járja végig a teljes névteret.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

A `SessionAuth` `RoleScope`-ja határozza meg a fizikailag látható tartományt: az adatbázisszintű szerepkörök kizárólag az aktuális adatbázist olvassák, a szervezeti rendszergazdák a teljes szervezetet, a klaszterszintű szuperfelhasználók pedig szervezetek között is hozzáférnek. A szervezetek közötti elkülönítés nem SQL `WHERE`-feltételeken alapul.

A statikus szótárak fordításkor készülnek el: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` és mások; lekérdezésük nem foglal dinamikus memóriát.

## Könyvtár-lefedettség

- A központi könyvtár tartalmazza a PG 17/18/19 oszlopevolúcióját: a `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, a táblák sorbiztonsági kapcsolóit tükröző `pg_class.relrowsecurity`, `pg_attribute.attgenerated`, valamint az implicit `tableoid` és `xmin`.
- A sorozatok, korlátozások, alapértelmezések, szabályzatok és triggerek OID-jeit ugyanaz a pillanatképzett kiosztólista állítja elő rögzített sorrendben: FNV-1a mag és lineáris szondálás; először fenntartja a már tárolt OID-eket, így több objektum sosem kap azonos számot.
- A `pg_roles`, `pg_user`, `pg_authid` és `pg_db_role_setting` a szervezeti szerepköri könyvtárból áll össze: a csatlakozási korlátok, az érvényességi idő és a jogosultsági jelölők a szerepkör-metadátumokból származnak; az adatbázis- és a szerepkör-időtúllépési korlátok külön-külön beállítássorokként jelennek meg. Ha a forrás nem szolgáltat szerepkör-metadátumot, a rendszer visszalép a munkamenet saját szerepkörére.
- A `pg_database.datconnlimit` az adatbázis kapcsolati korlátját tükrözi; a `0` (öröklött/korlátlan) értéket `-1`-re képezi le.
- A figyelőnézetek lefedik a pgAdmin 4 irányítópultját és objektumfáját: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` és mások. A `rolbypassrls` a szerepkör tényleges `BYPASSRLS` tulajdonságát tükrözi; szuperfelhasználók esetén `true`-ra tér vissza.
- A teljes `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` és mások.
- A `pg_trigger` külső kulcsokból állít elő belső trigger-sorokat; a `pg_policy`/`pg_policies` a szabályzati parancsokat, a laza vagy szigorú módot, valamint a szerepkörlistát jeleníti meg, a `pg_policies.schemaname` pedig a táblát tulajdonlő séma alapján oldódik fel. Az `information_schema.triggers` és az `information_schema.sequences` a tábla- és sorozatkönyvtárakból valós időben áll elő.

## Díjszámítási nézetek

A `pg_stat_org_usage` (9001)-től a `pg_billing_current` (9005)-ig terjedő nézetek kizárólagosan olvasható virtuális nézetek, szervezetenként nulla tárhelyet foglalnak.

A `storage_byte_sec` `u128`-at és késleltetett átváltást alkalmaz: az inaktív adatbázisok nem írnak üres tárolóblokkokat, olvasáskor az aktuális logikai méretet megszorozzák az eltelt másodpercek számával. A `pg_stat_org_usage` az azonos szervezethez tartozó összes látható adatbázis adatait egyetlen sorba aggregálja; a `pg_billing_current` `storage_gb_month` és `storage_gib_month` mezői szintén az átváltás utáni bájt-másodpercek alapján számítanak.

## Rendszerfüggvények

A `SysFuncEval` a `version()`, a `current_database()`, a `current_setting()`, a `set_config()`, a `format_type()`, a `pg_get_expr()`, a `pg_get_viewdef()`, a `pg_get_triggerdef()`, a `pg_get_ruledef()`, a `pg_get_partkeydef()`, a `pg_get_partbounddef()`, a `pg_size_pretty()`, valamint a jogosultsági és leírási függvények értékelését végzi. A triggerek, a szabályok és a partícióleírók a `MetaSource` opcionális módszerein keresztül, OID alapján kérhetők vissza; az indexek és a korlátozások keresése lefedi a munkamenet látható tartományát (a szervezeti rendszergazdák és a klaszterszintű szuperfelhasználók adatbázisokon átívelően is kereshetnek), hiány esetén „nem található" hiba kerül visszaadásra. A `pg_get_viewdef` a nézet OID-jét is elfogadja; a `pg_database_size` az aktuálisan látható adatbázisban keres, és az indexek méretét is beszámítja. A `set_config` módosításai ugyanabban a munkamenetben láthatóvá válnak.
