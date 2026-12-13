# anydb_sysview

PostgreSQL 19:n virtuaalinen järjestelmähakemisto: `pg_catalog` ja `information_schema` syntetisoidaan reaaliajassa – ei kirjoitusta levylle, ei kopiointia, ei synkronoinnin odotusta.

Se ratkaisee järjestelmätaulujen paisumisen monivuokraajaympäristöissä: miljoona taulua ei synnytä miljoonaa fyysistä hakemistoriviä, vaan asiakkaan näkemät kohteet vastaavat aina kulloista hakemistoa.

## Skannaus

`VirtualSysTableScan` tuottaa rivit lohkoittain suoratoistona. Luettelonmuodostuksen aikana muistinkulutus pysyy vakiona; predikaatit `oid = X`, `attrelid = X` tai `(relnamespace, relname)` kääntyy yhdeksi `SYS_META_OID`-pistehaussa eikä koko nimitilaa käydä läpi.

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

`SessionAuth`-komponentin `RoleScope` määrää fyysisen näkyvyysalueen: tietokantatason rooli näkee vain oman tietokantansa, vuokran ylläpitäjä koko vuokran ja klusterin superkäyttäjä useiden vuokrien yli. Vuokkien välinen eristys ei perustu SQL:n `WHERE`-lauseeseen.

Staattiset sanakirjat generoidaan käännösaikana: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` jne. Kyselyt eivät allokoi kasavalmuistia.

## Hakemistojen kattavuus

- Ydinhakemistot sisältävät PG 17/18/19 -versioiden sarakkeenkehityksen: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (kuvastaa taulun rivien turvallisuuskatkaisinta), `pg_attribute.attgenerated` sekä implisiittiset `tableoid` ja `xmin`.
- Jonojen, rajoitusten, oletusarvojen, käytäntöjen ja laukaisimien OID:t generoidaan samasta snapshot-tason allokaatiotaulusta kiinteässä järjestyksessä: FNV-1a-siemen ja lineaarinen sondaus. Ensin varataan jo tallennetut OID:t, jolloin useat kohteet eivät koskaan saa samaa numeroa.
- `pg_roles`, `pg_user`, `pg_authid` ja `pg_db_role_setting` syntetisoidaan vuokran roolihakemistosta: yhteysraja, voimassaoloaika ja oikeusliput otetaan roolin metatiedoista, ja tietokannan sekä roolin aikakattojen projisio muodostaa asetusrivin; jos lähteetiedot eivät sisällä roolimetatietoja, palautetaan istunnon oma rooli.
- `pg_database.datconnlimit` kuvastaa tietokannan yhteysrajan; `0` (perintä/rajamaton) kartoitetaan arvoon `-1`.
- Seurantanäkymät kattavat pgAdmin 4 -kojelaudan ja objektipuun: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` jne. `rolbypassrls` kuvastaa roolin todellista `BYPASSRLS`-ominaisuutta; superkäyttäjillä se palautetaan tosiarvoon.
- Koko `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` jne.
- `pg_trigger` generoi ulkoavaimista sisäisiä laukaisumerkkejä; `pg_policy`/`pg_policies` projisoi käytäntökomennot, suvaitsevaisen tai rajoitetun tilan sekä rooliluettelon, ja `pg_policies.schemaname` ratkaistaan taulun nimitilan perusteella. `information_schema.triggers` ja `information_schema.sequences` syntetisoidaan reaaliajassa taulu- ja jonohakemistoista.

## Laskutuksenäkymät

`pg_stat_tenant_usage` (9001) – `pg_billing_current` (9005) ovat vain lukea -virtuaalinäkymiä, eikä ne vaadi vuokraakohtaista tallennustilaa.

`storage_byte_sec` käyttää `u128`-tyyppiä ja viivästettyä siirtoa: tyhjillään olevia tietokantoja ei kirjoiteta tyhjään säiliöön, ja lukuessa nykyinen looginen koko kerrotaan kuluneilla sekunneilla. `pg_stat_tenant_usage` yhdistää saman vuokran kaikki näkyvät tietokannat yhdeksi riviksi, ja `pg_billing_current`-näkymän `storage_gb_month` sekä `storage_gib_month` lasketaan samoin siirrettyihin tavukokonaisuuksiin perustuen.

## Järjestelmäfunktiot

`SysFuncEval` arvioi `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` sekä oikeus- ja kuvailufunktiot. Laukaisimet, säännöt ja osituskuvaus hakee `MetaSource`-komponentin valinnaisilla metodeilla OID:n perusteella. Indeksien ja rajoitusten haku kattaa istunnon näkyvyysalueen (vuokran ylläpitäjät ja klusterin superkäyttäjät voivat hakea useiden tietokantojen yli); puuttuessa palautetaan "ei löytynyt" -virhe. `pg_get_viewdef` hyväksyy myös näkymän OID:n. `pg_database_size` etsii nykyisen näkyvän tietokannosta ja sisällyttää indekseiden tavut laskelmaan. `set_config`-funktion muutokset näkyvät samassa istunnossa.
