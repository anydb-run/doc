# anydb_sysview

PostgreSQL 19 se virtuele stelselkatalogusse: in reële tyd word `pg_catalog` en `information_schema` saamgestel, sonder om op skyf te skryf, te kopieer of vir sinchronisering te wag.

Dit los die probleem van opgeblase stelseltabelle in multi-organisasiescenario's op: 'n miljoen tabelle genereer nie 'n miljoen reëls in die fisiese katalogus nie, en die objekte wat die kliënt sien, stem altyd met die tansige katalogus ooreen.

## Skandering

`VirtualSysTableScan` lewer rye stroomsgewys per blok. Tydens oplysing bly die geheuegebruik konstant; predikate soos `oid = X`, `attrelid = X` of `(relnamespace, relname)` word ontleed tot 'n enkele `SYS_META_OID`-sleutelsoektog en loop nie die hele naamruimte deur nie.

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

Die `RoleScope` van `SessionAuth` bepaal die fisiese sigbaarheidsgebied: databasisvlak-rolle kan slegs die huidige databasis lees, organisasie-administrateurs kan die hele organisasie lees en kluster-supergebruikers werk oor organisasies heen. Isolering oor organisasies is nie van SQL `WHERE` afhanklik nie.

Statiese woordeboeke word tydens kompilasie gegenereer: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` en meer; navrae ken geen heuggeheue toe nie.

## Katalogusdekking

- Die kernkatalogus bevat die evolusie van kolomme in PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` wat die tabel se rybeveiligingsskakelaar weerspieël, `pg_attribute.attgenerated`, asook implisiete `tableoid` en `xmin`.
- Die OID's van sekvensse, beperkings, verstekwaardes, beleide en triggers word deur dieselfde skootvlak-toewysingstabel in 'n vaste volgorde gegenereer: FNV-1a-seed met lineêre sondering, met reeds gestoorde OID's wat eerste behoue word, sodat verskeie objekte nooit dieselfde OID kry nie.
- `pg_roles`, `pg_user`, `pg_authid` en `pg_db_role_setting` word uit die organisasierol-katalogus saamgestel: verbindingslimiete, geldigheidsduur en toestemmingsvlagte word uit die rolmeta-data afgelei, en die oorbreeklimiete vir databasisse en rolle word onderskeidelik as instellingsreëls geprojekteer; indien die bron geen rolmeta-data verskaf nie, word teruggespring na die sessie se eie rol.
- `pg_database.datconnlimit` weerspieël die databasis se verbindingslimiet; `0` (oorgeërf/ongebonde) word na `-1` toegewys.
- Moniteringsbeskouings dek pgAdmin 4 se paneelbord en objekboom: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` en meer. `rolbypassrls` weerspieël die rol se werklike `BYPASSRLS`-eienskap; supergebruikers val terug op waar.
- Die volledige `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` en meer.
- `pg_trigger` genereer interne triggerrye uit buitenste sleutels; `pg_policy`/`pg_policies` projekteer beleidsopdragte, verslapte of beperkte modusse en rollyste, en `pg_policies.schemaname` word uit die tabel se eienaarsskema ontleed; `information_schema.triggers` en `information_schema.sequences` word in reële tyd uit die tabel- en sekvenskatalogusse saamgestel.

## Faktureringsbeskouings

`pg_stat_org_usage`（9001）tot `pg_billing_current`（9005）is slegs-lees-virtuele aansigte met nul berging per organisasie.

`storage_byte_sec` gebruik `u128` en vertraagde opspaar: onaktiewe databasisse skryf nie leë tenks nie; tydens leeswording word die huidige logiese grootte met die verstreke sekondes vermenigvuldig. `pg_stat_org_usage` voeg alle sigbare databasisse binne dieselfde organisasie in een reël saam; `storage_gb_month` en `storage_gib_month` in `pg_billing_current` word eweneens op grond van die oorgedraagde byt-sekondes bereken.

## Stelselfunksies

`SysFuncEval` evalueer `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` en toestemmings- en beskrywingsfunksies ens. Beskrywers van triggers, reëls en partisies word via die opsionele metodes van `MetaSource` volgens OID opgevoer; soeke na indekse en beperkings dek die sigbare werkingsgebied van die sessie (organisasie-administrateurs en kluster-supergebruikers kan oor databasisse heen soek), en indien iets ontbreek, word 'n "nie gevind"-fout teruggegee. `pg_get_viewdef` aanvaar ook die OID van 'n aansig; `pg_database_size` soek binne die tans sigbare databasis en sluit indekse se byte in. Wysigings deur `set_config` is binne dieselfde sessie sigbaar.
