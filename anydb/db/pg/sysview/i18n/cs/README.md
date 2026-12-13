# anydb_sysview

Virtuální systémové adresáře PostgreSQL 19: v reálném čase syntetizují `pg_catalog` a `information_schema` – bez záznamu na disk, bez kopírování, bez čekání na synchronizaci.

Řeší problém nárůstu systémových tabulek v multi-tenant prostředí: milion tabulek nevytvoří milion řádků fyzického adresáře a objekty viditelné klientům vždy odpovídají aktuálnímu adresáři.

## Skenování

`VirtualSysTableScan` vydává řádky v podobě blokového proudu. Při enumeraci zůstává spotřeba paměti konstantní; predikáty `oid = X`, `attrelid = X` nebo `(relnamespace, relname)` se analyzují jako jeden bodový dotaz `SYS_META_OID` a nevyžadují procházení celého prostoru jmen.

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

`RoleScope` v `SessionAuth` určuje fyzicky viditelný rozsah: role na úrovni databáze mají pouze čtení aktuální databáze, správci pronájmu čtou celý pronájem, superuživatel clusteru se pohybuje napříč pronájmy. Izolace mezi pronájmy nezávisí na SQL klauzuli `WHERE`.

Statické slovníky se generují v době kompilace: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` a další – dotazy na ně nealokují paměť na haldě.

## Překryv adresářů

- Klíčové adresáře zahrnují vývoj sloupců v PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (odrážející přepínač zabezpečení řádků tabulky), `pg_attribute.attgenerated` a také implicitní `tableoid` a `xmin`.
- OID sekvencí, omezení, výchozích hodnot, zásad a spouštěčů generuje jedna tabulka přiřazování na úrovni snímku v pevném pořadí: seed FNV-1a s lineárním sondováním, nejprve se zachovávají již uložené OID a více objektům se nikdy nevygeneruje stejné číslo.
- `pg_roles`, `pg_user`, `pg_authid` a `pg_db_role_setting` se syntetizují z adresáře rolí pronájmu: limity připojení, doby platnosti a příznaky oprávnění se přebírají z metadat rolí; časové limity databáze a rolí se zvlášť promítají jako řádky nastavení. Pokud zdroj neposkytuje metadata rolí, použije se role samotné relace.
- `pg_database.datconnlimit` odráží limit připojení databáze; hodnota `0` (dědičná/žádný limit) se mapuje na `-1`.
- Monitorovací zobrazení pokrývají řídicí panel a strom objektů v pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` a další. `rolbypassrls` odráží skutečnou vlastnost `BYPASSRLS` role; u superuživatelů se vrací `true`.
- Úplná sada `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` a další.
- `pg_trigger` generuje interní řádky spouštěčů z cizích klíčů; `pg_policy`/`pg_policies` promítají příkazy zásad, režim shovívavosti nebo omezení a seznam rolí, přičemž `pg_policies.schemaname` se určuje ze schématu, jehož je tabulka součástí; `information_schema.triggers` a `information_schema.sequences` se syntetizují v reálném čase z adresářů tabulek a sekvencí.

## Zobrazení pro fakturaci

`pg_stat_tenant_usage` (9001) až `pg_billing_current` (9005) jsou pouze pro čtení virtuální zobrazení s nulovou spotřebou úložiště na každého pronájatele.

`storage_byte_sec` používá `u128` a odložený přenos: nečinné databáze nezapisují prázdné vaky, při čtení se aktuální logická velikost vynásobí počtem uplynulých sekund. `pg_stat_tenant_usage` agreguje všechny viditelné databáze stejného pronájmu do jednoho řádku; `storage_gb_month` a `storage_gib_month` v `pg_billing_current` se rovněž počítají na základě přenesených hodnot v byte-sekundách.

## Systémové funkce

`SysFuncEval` vyhodnocuje `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, funkce pro oprávnění a popisy a další. Deskriptory spouštěčů, pravidel a partií se dotazují podle OID prostřednictvím volitelných metod `MetaSource`; vyhledávání indexů a omezení zahrnuje viditelný rozsah relace (správci pronájmu a superuživatelé clusteru mohou procházet napříč databázemi), při chybě se vrátí chyba „nenalezeno". `pg_get_viewdef` přijímá také OID zobrazení; `pg_database_size` vyhledává v aktuálně viditelné databázi a započítává i bajty indexů. Změny provedené pomocí `set_config` jsou viditelné v rámci stejné relace.
