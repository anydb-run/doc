# anydb_sysview

Directorio virtual del sistema de PostgreSQL 19: sintetiza en tiempo real `pg_catalog` e `information_schema`, sin escribir en disco, sin copiar y sin esperar a la sincronización.

Resuelve el problema de la expansión de las tablas del sistema en escenarios multiorganización: un millón de tablas no generan un millón de filas en el directorio físico, y los objetos que ve el cliente siempre coinciden con el directorio actual.

## Escaneo

`VirtualSysTableScan` emite las filas en flujo por bloques. Durante la enumeración, el uso de memoria es constante; los predicados `oid = X`, `attrelid = X` o `(relnamespace, relname)` se resuelven como una única consulta puntual a `SYS_META_OID`, sin recorrer todo el espacio de nombres.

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

El `RoleScope` de `SessionAuth` determina el ámbito de visibilidad físico: los roles a nivel de base de datos solo pueden leer su propia base de datos, los administradores de organización leen toda la organización y los superusuarios del clúster acceden a varias organizaciones. El aislamiento entre organizaciones no depende de cláusulas `WHERE` en SQL.

El diccionario estático se genera en tiempo de compilación: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, etc.; las consultas no asignan memoria en el montón.

## Cobertura del directorio

- El directorio principal incluye la evolución de columnas de PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` —que refleja el conmutador de seguridad a nivel de fila de la tabla—, `pg_attribute.attgenerated`, así como `tableoid` e `xmin` implícitos.
- Los OID de secuencias, restricciones, valores predeterminados, políticas y disparadores se generan a partir de la misma tabla de asignación a nivel de instantánea en un orden fijo: semilla FNV-1a con sondeo lineal; primero se reservan los OID ya almacenados, de modo que varios objetos nunca comparten el mismo número.
- `pg_roles`, `pg_user`, `pg_authid` y `pg_db_role_setting` se sintetizan a partir del directorio de roles de la organización: el límite de conexiones, el período de validez y los indicadores de permisos se extraen de los metadatos del rol; los límites de tiempo de espera de la base de datos y del rol se proyectan respectivamente como filas de configuración. Si la fuente no proporciona metadatos del rol, se recurre al propio rol de la sesión.
- `pg_database.datconnlimit` refleja el límite de conexiones de la base de datos; `0` (heredado/sin límite) se mapea a `-1`.
- Las vistas de supervisión cubren el panel de control y el árbol de objetos de pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, etc. `rolbypassrls` refleja el atributo real `BYPASSRLS` del rol; en los superusuarios el valor se restablece a verdadero.
- Conjunto completo de `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, etc.
- `pg_trigger` genera filas de disparadores internos a partir de las claves foráneas; `pg_policy`/`pg_policies` proyecta los comandos de política, el modo laxo o restrictivo y la lista de roles; `pg_policies.schemaname` se resuelve a partir del esquema propietario de la tabla; `information_schema.triggers` e `information_schema.sequences` se sintetizan en tiempo real a partir de los directorios de tablas y secuencias.

## Vistas de facturación

`pg_stat_org_usage`（9001）hasta `pg_billing_current`（9005）son vistas virtuales de solo lectura que no consumen almacenamiento por organización.

`storage_byte_sec` utiliza `u128` y una acumulación diferida: las bases de datos inactivas no escriben en contenedores vacíos y, al leer, se multiplica el tamaño lógico actual por los segundos transcurridos. `pg_stat_org_usage` agrega en una sola fila todas las bases de datos visibles de una misma organización; `storage_gb_month` y `storage_gib_month` de `pg_billing_current` también se calculan a partir de los byte-segundos acumulados.

## Funciones del sistema

`SysFuncEval` evalúa `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` y funciones de permisos y descripciones, entre otras. Los descriptores de disparadores, reglas y particiones se consultan por OID mediante los métodos opcionales de `MetaSource`; la búsqueda de índices y restricciones abarca el ámbito visible de la sesión (los administradores de organización y los superusuarios del clúster pueden acceder a varias bases de datos). Si no se encuentran, se devuelve un error de no encontrado. `pg_get_viewdef` también acepta el OID de una vista; `pg_database_size` busca en la base de datos actualmente visible e incluye los bytes de los índices. Los cambios realizados con `set_config` son visibles dentro de la misma sesión.
