# anydb_sysview

Virtualni sistemski direktorij PostgreSQLa 19: u stvarnom vremenu sintetizira `pg_catalog` i `information_schema`, bez pisanja na disk, kopiranja ili čekanja na sinkronizaciju.

Rješava problem rasta sustavnih tablica u okruženjima s više organizacija: milijun tablica neće stvoriti milijun redova u fizičkom katalogu, a objekti koje klijent vidi uvijek će odgovarati trenutačnom katalogu.

## Skeniranje

`VirtualSysTableScan` strujno ispisuje retke po blokovima. Tijekom enumeracije potrošnja memorije ostaje konstantna; predikati `oid = X`, `attrelid = X` ili `(relnamespace, relname)` razlažu se u jednu točkovnu provjeru `SYS_META_OID`, bez prolaska kroz cijeli prostor imena.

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

`RoleScope` u `SessionAuth` određuje fizički vidljivi opseg: uloge na razini baze mogu čitati samo trenutačnu bazu, organizacijski administratori čitaju cijelu organizaciju, a superkorisnici klastera imaju pristup više organizacija. Izolacija između organizacija ne ovisi o SQL uvjetu `WHERE`.

Statički rječnici generiraju se tijekom kompilacije: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` i drugi; upiti ne dodjeljuju memoriju na hrpi.

## Prekrivanje direktorija

- Glavni direktorij obuhvaća evoluciju stupaca u PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` koji odražava prekidač za sigurnost redaka tablice, `pg_attribute.attgenerated`, kao i implicitne `tableoid` i `xmin`.
- OID-ovi sekvenci, ograničenja, zadanih vrijednosti, pravila i okidača generiraju se iz iste tablice dodjele na razini snimke, u fiksnom redoslijedu: uz sjeme FNV-1a i linearno sondiranje, najprije se zadržavaju već pohranjeni OID-ovi, tako da se OID-ovi više objekata nikada ne ponavljaju.
- `pg_roles`, `pg_user`, `pg_authid` i `pg_db_role_setting` sintetiziraju se iz kataloga organizacijskih uloga: ograničenja veza, rokovi valjanosti i zastorice dopuštenja preuzimaju se iz metapodataka uloga, dok se vremenska ograničenja za bazu i ulogu projiciraju kao retci postavki. Ako izvor ne pruža metapodatke uloge, umjesto njih se koristi uloga same sesije.
- `pg_database.datconnlimit` odražava gornju granicu veza baze; vrijednost `0` (nasljeđivanje/bez ograničenja) preslikava se na `-1`.
- Pregledne tablice za praćenje prekrivaju nadzorne ploče i stabla objekata u alatu pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` i druge. `rolbypassrls` odražava stvarno svojstvo `BYPASSRLS` uloge, a za superkorisnike vraća `true`.
- Cjeloviti `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` i drugi.
- `pg_trigger` generira retke internih okidača na temelju vanjskih ključeva; `pg_policy`/`pg_policies` projiciraju naredbe pravila, način rada (slobodan ili ograničen) i popis uloga, pri čemu se `pg_policies.schemaname` razlaže na temelju sheme kojoj pripada tablica; `information_schema.triggers` i `information_schema.sequences` sintetiziraju se u stvarnom vremenu iz direktorija tablica i sekvenci.

## Pregledne tablice za naplatu

Od `pg_stat_org_usage` (9001) do `pg_billing_current` (9005) nalaze se samo za čitanje virtualni prikazi koji po organizaciji ne zauzimaju nikakav prostor.

`storage_byte_sec` koristi `u128` i odgođeno prebacivanje: neaktivne baze ne zapisuju prazne spremniške jedinice, a pri čitanju se trenutačna logička veličina množi s brojem proteklih sekundi. `pg_stat_org_usage` objedinjuje sve vidljive baze iste organizacije u jedan redak; `storage_gb_month` i `storage_gib_month` u `pg_billing_current` također se izračunavaju na temelju prebačenih bajt-sekundi.

## Sistemske funkcije

`SysFuncEval` evaluira `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, funkcije za provjeru dopuštenja i opise te druge funkcije. Deskriptori okidača, pravila i particija upituju se po OID-u putem opcionalnih metoda `MetaSource`, dok pretraga indeksa i ograničenja obuhvaća vidljivi opseg sesije (organizacijski administratori i superkorisnici klastera mogu pretraživati više baza); ako nešto nedostaje, vraća se pogreška da nije pronađeno. `pg_get_viewdef` prihvaća i OID prikaza; `pg_database_size` pretražuje trenutačnu vidljivu bazu i uključuje bajtove indeksa. Promjene koje izvršava `set_config` vidljive su u okviru iste sesije.
