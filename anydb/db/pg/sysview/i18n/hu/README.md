# anydb_sysview

PostgreSQL 19 virtuális rendszerkönyvtára: valós időben állítja elő a `pg_catalog` és az `information_schema` tartalmát, anélkül, hogy lemezen tárolná, másolná vagy szinkronizálásra várná.

Megoldja a rendszertablók duzzadását a többbérlős környezetekben: egymillió tábla esetén sem keletkezik egymillió soros fizikai könyvtár, az ügyfelek által látható objektumok pedig mindig megegyeznek az aktuális könyvtárral.

## Vizsgálat

A `VirtualSysTableScan` blokkfolyamként adja ki a sorokat. Enumerálás közben a memóriaigény állandó; az `oid = X`, `attrelid = X` vagy `(relnamespace, relname)` predikátumokat egyetlen `SYS_META_OID` pontlekérdezésként értékeli ki, így nem járja végig a teljes névteret.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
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

A `SessionAuth` `RoleScope`-a határozza meg a fizikailag látható tartományt: az adatbázisszintű szerepkörök csak az aktuális adatbázist olvashatják, a bérlőrendszergazdák a teljes bérlőt, a klaszterszintű szuperfelhasználók pedig bérlők között is hozzáférhetnek. A bérlők közötti elkülönítés nem SQL-es `WHERE`-klauzulákon alapul.

A statikus szótárak fordításkor készülnek el: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` és mások; lekérdezésük nem foglal dinamikus memóriát.

## Könyvtár-lefedettség

- A központi könyvtár tartalmazza a PG 17/18/19 oszlopevolúcióját: a `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, a táblák sorbiztonsági kapcsolóit tükröző `pg_class.relrowsecurity`, `pg_attribute.attgenerated`, valamint az implicit `tableoid` és `xmin`.
- A sorozatok, korlátozások, alapértelmezések, szabályzatok és triggerek OID-jeit ugyanaz a pillanatképzett kiosztólista állítja elő rögzített sorrendben: FNV-1a mag és lineáris szondálás; először fenntartja a már tárolt OID-eket, így több objektum sosem kap azonos számot.
- A `pg_roles`, `pg_user`, `pg_authid` és `pg_db_role_setting` a bérlői szerepkörök könyvtárából áll elő: a kapcsolati korlátok, érvényességi idők és jogosultsági jelölők a szerepkörök metaadataiból származnak, az adatbázis- és szerepkör-időkorlátok pedig külön-külön jelennek meg beállítássorokként; ha a forrás nem szolgáltat szerepkör-metaadatokat, a saját munkamenet szerepkörére tér vissza.
- A `pg_database.datconnlimit` az adatbázis kapcsolati korlátját tükrözi; a `0` (öröklött/korlátlan) értéket `-1`-re képezi le.
- A figyelőnézetek lefedik a pgAdmin 4 irányítópultját és objektumfáját: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` és mások. A `rolbypassrls` a szerepkör tényleges `BYPASSRLS` tulajdonságát tükrözi; szuperfelhasználók esetén `true`-ra tér vissza.
- A teljes `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` és mások.
- A `pg_trigger` külső kulcsokból állít elő belső trigger-sorokat; a `pg_policy`/`pg_policies` a szabályzati parancsokat, a laza vagy szigorú módot, valamint a szerepkörlistát jeleníti meg, a `pg_policies.schemaname` pedig a táblát tulajdonlő séma alapján oldódik fel. Az `information_schema.triggers` és az `information_schema.sequences` a tábla- és sorozatkönyvtárakból valós időben áll elő.

## Díjszámítási nézetek

A `pg_stat_tenant_usage` (9001) a `pg_billing_current`-ig (9005) csak olvasható virtuális nézetek, bérlőnként nulla tárhelyigénnyel.

A `storage_byte_sec` `u128` értékeket és késleltetett átváltást használ: az inaktív adatbázisok nem írnak üres tárolóblokkokat, olvasáskor pedig a jelenlegi logikai méretet megszorozza az eltelt másodpercek számával. A `pg_stat_tenant_usage` ugyanazon bérlő összes látható adatbázisát egyetlen sorba összesíti; a `pg_billing_current` `storage_gb_month` és `storage_gib_month` értékei szintén az átváltott bájt-másodpercek alapján számítanak ki.

## Rendszerfüggvények

A `SysFuncEval` értékeli a `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` függvényeket, valamint a jogosultsági és leíró függvényeket. A trigger-, szabály- és partícióleírók a `MetaSource` opcionális módszerein keresztül lekérdezhetők OID alapján; az index- és korlátozás-keresések lefedik a munkamenet látható tartományát (bérlőrendszergazdák és klaszterszintű szuperfelhasználók adatbázisokon átívelően is kereshetnek), hiány esetén pedig „nem található" hibát ad vissza. A `pg_get_viewdef` a nézet OID-jét is elfogadja; a `pg_database_size` az aktuálisan látható adatbázist keresi meg, és az indexek bájtjait is beszámítja. A `set_config` módosításai ugyanazon munkameneten belül láthatóvá válnak.
