# anydb_sysview

Virtuálny systémový adresár PostgreSQL 19: syntetizuje `pg_catalog` a `information_schema` v reálnom čase, bez zapisovania na disk, bez kopírovania, bez čakania na synchronizáciu.

Rieši problém nadmernej veľkosti systémových tabuliek v scenároch s viacerými organizáciami: milión tabuliek nevytvorí milión riadkov fyzického adresára a objekty, ktoré vidí klient, sú vždy v súlade s aktuálnym adresárom.

## Skenovanie

`VirtualSysTableScan` vracia riadky blokovo a v prúde. Počas enumerácie zostáva spotreba pamäte konštantná; predikáty `oid = X`, `attrelid = X` alebo `(relnamespace, relname)` sa analyzujú ako jeden bodový dopyt `SYS_META_OID` a nescenuje sa celý priestor mien.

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

`RoleScope` v `SessionAuth` určuje fyzicky viditeľný rozsah: úloha na úrovni databázy má čítací prístup iba k aktuálnej databáze, správca organizácie k celej organizácii a superužívateľ klastra naprieč organizáciami. Izolácia naprieč organizáciami nie je závislá od SQL podmienky `WHERE`.

Statické slovníky sa generujú v compile-time: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` a ďalšie; dopyty nepridelujú žiadnu pamäť na haldé.

## Prekrytie adresárov

- Jadrové adresáre zahŕňajú evolúciu stĺpcov v PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` odrážajúci prepínač riadkového zabezpečenia tabuľky, `pg_attribute.attgenerated`, ako aj implicitné `tableoid` a `xmin`.
- OID sekvencií, obmedzení, predvolených hodnôt, pravidiel a spúšťačov generuje rovnaká tabuľka alokácie na úrovni snímky v pevnom poradí: semeno FNV-1a s lineárnym sondovaním, najprv sa zachovajú už uložené OID; viacero objektov nikdy nezíska rovnaké číslo.
- `pg_roles`, `pg_user`, `pg_authid` a `pg_db_role_setting` sa syntetizujú z adresára organizačných úloh: horná hranica počtu pripojení, platnosť a príznaky oprávnení sa preberajú z metadát úlohy, pričom časové limity databázy a úlohy sa premietnu do riadkov nastavení; ak zdroj neposkytuje metadáta úlohy, použije sa úloha samotnej relácie.
- `pg_database.datconnlimit` odráža hornú hranicu pripojení databázy; hodnota `0` (dedená / bez obmedzenia) sa mapuje na `-1`.
- Monitorovacie zobrazenia pokrývajú riadiaci panel aj strom objektov v pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` a ďalšie. `rolbypassrls` odráža skutočnú vlastnosť `BYPASSRLS` úlohy; v prípade superužívateľa sa vráti `true`.
- Úplná sada `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` a ďalšie.
- `pg_trigger` generuje interné riadky spúšťačov z vonkajších kľúčov; `pg_policy`/`pg_policies` premietajú príkazy pravidiel, voľný alebo obmedzený režim a zoznamy úloh; `pg_policies.schemaname` sa určí zo schémy, ktorej tabuľka patrí. `information_schema.triggers` a `information_schema.sequences` sa v reálnom čase syntetizujú z adresárov tabuliek a sekvencií.

## Zobrazenia fakturácie

`pg_stat_org_usage`（9001）až `pg_billing_current`（9005）sú iba na čítanie virtuálne zobrazenia s nulovou spotrebou úložného priestoru pre každú organizáciu.

`storage_byte_sec` používa `u128` a odložený prenos: nečinné databázy nezapisujú prázdne bloky, pri čítaní sa aktuálna logická veľkosť vynásobí počtom uplynutých sekúnd. `pg_stat_org_usage` zoskupuje všetky viditeľné databázy v rovnakej organizácii do jedného riadka; `storage_gb_month` a `storage_gib_month` v `pg_billing_current` sa rovnakým spôsobom vypočítavajú na základe prenesených bajtosekúnd.

## Systémové funkcie

`SysFuncEval` vyhodnocuje `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` a funkcie pre oprávnenia aj popisy. Deskriptory spúšťačov, pravidiel a častí sa podľa OID vyhľadávajú pomocou voliteľných metód `MetaSource`; vyhľadávanie indexov a obmedzení pokrýva viditeľný rozsah relácie (správcovia organizácií a superužívatelia klastra môžu pristupovať naprieč databázami), pričom pri chýbajúcej položke sa vráti chyba, že nebola nájdená. `pg_get_viewdef` prijíma aj OID zobrazenia; `pg_database_size` vyhľadáva v aktuálnej viditeľnej databáze a započítava aj bajty indexov. Zmeny vykonané pomocou `set_config` sú viditeľné v rámci rovnakej relácie.
