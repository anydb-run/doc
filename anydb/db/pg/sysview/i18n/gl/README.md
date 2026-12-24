# anydb_sysview

O directorio virtual do sistema de PostgreSQL 19: sintetiza en tempo real `pg_catalog` e `information_schema`, sen escribir en disco, sen copiar, sen agardar a sincronización.

Resolve o problema da expansión das táboas do sistema en escenarios de múltiples organizacións: un millón de táboas non xera un millón de liñas no directorio físico, e os obxectos que ve o cliente coinciden sempre co directorio actual.

## Escaneo

`VirtualSysTableScan` emite as liñas en fluxo por bloques. Durante a enumeración, a memoria permanece constante; os predicados `oid = X`, `attrelid = X` ou `(relnamespace, relname)` resólvanse como unha única consulta puntual a `SYS_META_OID`, sen recorrer todo o espazo de nomes.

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

O `RoleScope` de `SessionAuth` determina o ámbito físico de visibilidade: os roles a nivel de base de datos son de só lectura na base de datos actual, os administradores de organización leen a organización completa e os superusuarios do clúster operan a través de varias organizacións. O illamento entre organizacións non depende dun `WHERE` en SQL.

Os dicionarios estáticos xéranse en tempo de compilación: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` e outros; as consultas non asignan memoria no montón.

## Cobertura do directorio

- O directorio principal inclúe a evolución das columnas de PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` —que reflicte o interruptor de seguridade a nivel de fila das táboas—, `pg_attribute.attgenerated`, así como `tableoid` e `xmin` implícitos.
- Os OID de secuencias, restricións, valores predeterminados, políticas e disparadores xéranse a partir da mesma táboa de asignación a nivel de instantánea nunha orde fixa: semente FNV-1a con sondaxe lineal; primeiro resérvanse os OID xa almacenados, de modo que varios obxectos nunca repiten número.
- `pg_roles`, `pg_user`, `pg_authid` e `pg_db_role_setting` síntese a partir do directorio de roles da organización: o límite de conexións, o período de validez e os indicadores de permisos extráense dos metadatos do rol; os límites de tempo de espera das bases de datos e dos roles proxéctanse por separado como liñas de configuración; se a fonte non proporciona metadatos do rol, recórrese ao rol da propia sesión.
- `pg_database.datconnlimit` reflicte o límite de conexións da base de datos; `0` (herdado/sen límite) mapea a `-1`.
- As vistas de monitorización cubren o panel de control e a árbore de obxectos de pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` e outras. `rolbypassrls` reflicte o atributo real `BYPASSRLS` do rol; nos superusuarios, devólvese verdadeiro.
- Conxunto completo de `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` e outros.
- `pg_trigger` xera liñas de disparadores internos a partir das claves alleas; `pg_policy`/`pg_policies` proxecta os comandos da política, o modo laxo ou restritivo e a lista de roles, e `pg_policies.schemaname` resólvese a partir do esquema ao que pertence a táboa; `information_schema.triggers` e `information_schema.sequences` sintetízanse en tempo real a partir dos directorios de táboas e secuencias.

## Vistas de facturación

`pg_stat_org_usage` (9001) ata `pg_billing_current` (9005) son vistas virtuais de só lectura con almacenamento cero por organización.

`storage_byte_sec` emprega `u128` e unha acumulación diferida: as bases de datos inactivas non escriben contedores baleiros e, ao ler, multiplícase o tamaño lóxico actual polos segundos transcorridos. `pg_stat_org_usage` agrega nunha soa liña todas as bases de datos visibles da mesma organización; `storage_gb_month` e `storage_gib_month` de `pg_billing_current` calcúlanse igualmente a partir dos bytes-segundo acumulados.

## Funcións do sistema

`SysFuncEval` evalúa `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, funcións de permisos e descrición, entre outras. Os descritores de disparadores, regras e particións consultanse por OID mediante os métodos opcionais de `MetaSource`; a busca de índices e restricións abrangue o ámbito visible da sesión (os administradores de organización e os superusuarios do clúster poden acceder a varias bases de datos) e, se non se atopan, devólvese un erro de non atopado. `pg_get_viewdef` tamén acepta a OID dunha vista; `pg_database_size` busca na base de datos actualmente visible e inclúe os bytes dos índices. As modificacións de `set_config` son visibles dentro da mesma sesión.
