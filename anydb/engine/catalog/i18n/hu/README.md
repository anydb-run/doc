# anydb_catalog

Az anydb végtelen `u64`-es könyvtára, egysávos fizikai elrendezése `phys_table_id` és millimásodperces érvénytelenítése.

Az `OrgId -> DatabaseId -> SchemaId -> TableId` négyszintű névtérnek nincs felső határa; a metadatat a `phys_table_id` értéke `1..=1023` közötti fenntartott rendszeres táblákban tárolják. Az egyes objektumok igény szerinti pontszerű lekérdezéséhez a memóriában tartott elemek száma kizárólag a gyakran használt táblák számától függ.


## Használat

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

A globális azonosítókat egységesen az `anydb_autoid::SysIdAllocator` osztja ki; a könyvtári réteg többé nem rendelkezik helyi kiosztóval.

## Interfészek

### Névtér és rendszeres táblák

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: a `(org, database, schema, table)` szerint szervezett pontkérdezési sorok.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` fordított keresés; a `1..=16383` tartományt fixen a beépített bootstrap-objektumoknak foglalták le, a felhasználói objektumok `16384`-től indulnak.
- A CDC metaadat-intervalluma `[SYS_META_DB, 64)`, amely adatbázisokat, sémákat, objektumokat, fordított OID-t, szereptáblázatokat és szervezeti rendszertáblázatokat tartalmaz; a `meta_stream_range` kilenc bájtás táblaelőtagot használ határként, egyidejűleg lefedve a `_r` sor- és `_i` indexteret.
- A koordináló táblák `[64, 71]` helyre esnek: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; a nagy aktivitású `SYS_SSI_EPOCH=72`. Egyikük sem kerül a CDC metaadatfolyamba.
- Nem-CDC rendszerszekció `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; az `is_system_key` az egész szakaszt lefedi, a kulcs-kódecél `org_id_be || db_id_be || ... || node_id`-vel zár, és zárolásmentes, csomópontonkénti frissítést tesz lehetővé.
- `SYS_AUTOID`: autoinkrementális ablak vízszintsora, a kulcs `(org, database, seq)`; az `autoid_org_prefix` / `autoid_org_end` a szervezetenkénti tisztítás pontos intervallumát adja meg.
- `SYS_GC_LEASE`: Keyspace-enkénti GC-koordinátor-lease. A birtokos 128 bites folyamat-egyedi azonosító, a lejárat a PD TSO fizikai milliszekundumos értékét használja; a `Catalog::acquire_gc_lease` ugyanazzal a `start_ts`-sal hajtja végre az olvasást, a lejárat-ellenőrzést és a CAS-írást, a hiányzó sorok az `Assertion::NotExist`-en keresztül folynak.
- `SYS_NODE_LEASE`: csomópont-szívlég, amely rögzíti a csomópontszámot, a lease-birtokost, az alkalmazott séma verzióját és a legrégebbi aktív tranzakció `start_ts`-ét.

Minden rendszertáblázat követi a `b't' || encode_i64(id) || b"_r"` mintát; a TiKV-tranzakció, Row v2 és CDC közvetlenül használható. A katalógus és az autoinkrementálási réteg közös commit-magot használ: ha egyetlen régióra korlátozódik és a kulcsszám nem lépi túl a korlátot, egyfázisú commitot próbál; `already_committed_ts` találatnál azonnal sikeres; egyfázisú függő állapotban csak olvasható szonda ellenőrzi a főkulcs állapotát; a második fázisba lépve már nem küld rollback-parancsot a mellék kulcsokra.

### Egysávos fizikai elrendezése `phys_table_id`

- A fizikai táblák, sémák, nézetek, sorozatok, OID-k, sorszámozások, GIN-dokumentszámok, GC-feladatszámok és DDL-állományszámok egységesen az `anydb_autoid` állapotmentes, monoton ablakából jönnek; minden számítási csomópont a közös vízszintsort használja.

### Gyorsítótár és érvénytelenítés

- `BoundedLru`: `hio_slab::Slab`-slotok és behatolható kétoldalláncolt lista; a találat, beszúrás és evikció mind O(1); a slot-tábla és az index igény szerint nő, inaktív visszavonáskor vágás és konténer-elszabadítás.
- `CatalogCache`: `Rc<TableMeta>`-t és dialektuskiterjesztéseket tárol, találatkor nulla másolás; a `get_cached` közvetlenül a megosztott bejegyzést adja vissza.
- `CatalogInvalidation`: csak öt `u64`-et tartalmazó `Copy` üzenet, az `hio` mesh-en keresztül magok közötti szétsugárzásra alkalmas; `table_id == 0` esetén a teljes gyorsítótár törlésére utal, egyébként csak a céltáblát evikálja. Az `apply_invalidation` csak `&self`-et kölcsönöz.
- `MetaStream::invalidation`: a kilenc bájtás metaadat-intervallumban lévő CDC-eseményeket érvénytelenítő üzenetekbe vetíti; a nem-metaadat kulcsok nulla-allokációval áthagyottak.

### Metaadatmodell

- `ColumnMeta`: `col_id >= 1`, a `default_val` a Row v2 nulla-újraírású oszloppótlását támogatja; az `attgenerated` megkülönbözteti a normál, tárolt generált és virtuális generált oszlopokat.
- `ConstraintMeta`: a PostgreSQL 17+ első osztályú `NOT NULL` korlátozást (`contype = 'n'`) és a `conenforced`, `conperiod` mezőket támogatja.
- `IndexMeta`: az indexkifejezés byte-jait, a `nulls_not_distinct`-et, az `INCLUDE`-oszlopokat és az online állapotot tárolja.
- `OrgMeta`: a `timeout_ceiling` a szervezeten belüli felső korlát, a `max_conn` a szervezeti kapcsolatok számát korlátozza (`0` = korlátlan), a `require_tls` szervezetenkénti TLS-kötelezettséget biztosít.
- `DatabaseMeta`: a név, tulajdonos és rendezési információk mellett új elemként a `timeout_ceiling` és `max_conn` került hozzá; írásnál nem lehet lazaabb, mint a szülő szervezet.
- `RoleMeta`: `(org_id, role_id)` alapján tárolja, `(org_id, name)` névindexet használ; tartalmazza a `scope`-ot, `allowed_db_id`-t, a bejelentkezési és adatbáziskészítési / szerepkörkészítési / audit / replikációs zászlókat, a `conn_limit`-et, a `rolvaliduntil`-t, a SCRAM-hitelesítőt és a `timeout_ceiling`-et. Különböző szervezetek ugyanolyan nevű szerepkörökkel (pl. `app`, `readonly`) rendelkezhetnek.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: írásnál ellenőrzi, hogy a leszármazott szint ne legyen lazaabb a szerveznél; a határátlépés SQLSTATE `42501`-t, azonos szervezeten belüli megegyező név `42710`-et ad; a létrehozás és az átnevezés nem létezik-ellenőrzéssel garantálja a névindex egyediségét, a törlés és az átnevezés szinkronban karbantartja a névindexet.
- `TableMeta.tier_policy`: hideg-meleg rétegzés és írpolitika, alapértelmezés: `HOT_ONLY`.
- `DatabaseMeta`: kiegészíti a `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype` mezőket.
- A kódolásnak csak egy kanonikus kompakt formátuma van: a rögzített magmezők után opcionális dialektus TLV-fanney következik. A tömboszlopok egyszerre tartalmazzák a konkrét `*Array` és az `AnyArray + elem_type` ábrázolást is; az `elem_type` veszteségmentesen visszajelent.
- Minden összetett írművelet ugyanazon `start_ts` keretében végzi el az olvasási ellenőrzést és az előírást; a `register_table` az írás előtt rögzíti a megfigyelt érvénytelenségi szintet, a kötelezés után frissességi sorrendben tölti vissza a gyorsítótárat.
