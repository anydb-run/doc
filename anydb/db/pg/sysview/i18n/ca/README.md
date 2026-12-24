# anydb_sysview

Directori virtual del sistema de PostgreSQL 19: sintetitza en temps real `pg_catalog` i `information_schema`, sense escriure en disc, sense copiar i sense esperar la sincronització.

Resol el problema d'expansió de les taules del sistema en escenaris de múltiples organitzacions: un milió de taules no produeix un milió de files al catàleg físic, i els objectes que veu el client sempre són coherents amb el catàleg actual.

## Escaneig

`VirtualSysTableScan` emet files en flux per blocs. Durant l'enumeració, l'ús de memòria es manté constant; els predicats `oid = X`, `attrelid = X` o `(relnamespace, relname)` es resolen com una única cerca puntual a `SYS_META_OID`, sense recórrer tot l'espai de noms.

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

El `RoleScope` de `SessionAuth` determina el domini de visibilitat física: els rols a nivell de base de dades només llegeixen la base de dades actual, els administradors d'organització llegeixen tota l'organització i els superusuaris del clúster actuen a través d'organitzacions. El aïllament entre organitzacions no depèn d'una clàusula `WHERE` de SQL.

El diccionari estàtic es genera en temps de compilació: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, entre d'altres; les consultes no assignen memòria al monticle.

## Cobertura del directori

- El directori principal inclou l'evolució de columnes de PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (que reflecteix el commutador de seguretat de files de les taules), `pg_attribute.attgenerated`, així com `tableoid` i `xmin` implícits.
- Els OID de seqüències, restriccions, valors predeterminats, polítiques i desencadenants es generen a partir de la mateixa taula d'assignació a nivell de instantània, segons un ordre fix: llavor FNV-1a amb sondeig lineal, reservant primer els OID ja emmagatzemats, de manera que diversos objectes no comparteixin mai el mateix número.
- `pg_roles`, `pg_user`, `pg_authid` i `pg_db_role_setting` es sintetitzen a partir del catàleg de rols de l'organització: el límit de connexions, el període de validesa i els indicadors de permisos s'extreuen de les metadades del rol; els límits de temps d'espera de la base de dades i del rol es projecten respectivament com a files de configuració. Quan la font no proveeix metadades del rol, es recorre al rol de la pròpia sessió.
- `pg_database.datconnlimit` reflecteix el límit de connexions de la base de dades; `0` (heretat/il·limitat) es mapeja a `-1`.
- Les vistes de supervisió cobreixen el tauler i l'arbre d'objectes de pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, entre d'altres. `rolbypassrls` reflecteix l'atribut `BYPASSRLS` real del rol; en els superusuaris, torna `true`.
- Conjunt complet d'`information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, entre d'altres.
- `pg_trigger` genera files internes de desencadenants a partir de les claus forànies; `pg_policy`/`pg_policies` projecten els comandaments de política, el mode relaxat o restrictiu i la llista de rols; `pg_policies.schemaname` es resol a partir de l'esquema propietari de la taula; `information_schema.triggers` i `information_schema.sequences` es sintetitzen en temps real a partir dels directoris de taules i seqüències.

## Vistes de facturació

Des de `pg_stat_org_usage` (9001) fins a `pg_billing_current` (9005) són vistes virtuals de només lectura amb emmagatzematge zero per organització.

`storage_byte_sec` utilitza `u128` i un plaçament diferrit: les bases de dades inactives no escriuen contenidors buits, i en llegir es multiplica la mida lògica actual pels segons transcorreguts. `pg_stat_org_usage` agrupa totes les bases de dades visibles de la mateixa organització en una sola fila; els camps `storage_gb_month` i `storage_gib_month` de `pg_billing_current` també es calculen a partir dels segons-byte després del plaçament.

## Funcions del sistema

`SysFuncEval` avalua `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, funcions de permisos i de descripció, entre d'altres. Els descriptors de desencadenadors, regles i particions es consulten per OID mitjançant els mètodes opcionals de `MetaSource`; la cerca d'índexs i restriccions abasta l'àmbit visible de la sessió (els administradors d'organització i els superusuaris del clúster poden accedir a diverses bases de dades), i en absència se retorna un error d'element no trobat. `pg_get_viewdef` també accepta l'OID d'una vista; `pg_database_size` busca a la base de dades visible actual i inclou els bytes dels índexs. Les modificacions de `set_config` són visibles dins de la mateixa sessió.
