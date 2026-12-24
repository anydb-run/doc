# anydb_sysview

PostgreSQL 19ರ ವರ್ಚುವಲ್ ಸಿಸ್ಟಮ್ ಡೈರೆಕ್ಟರಿ: `pg_catalog` ಮತ್ತು `information_schema` ಅನ್ನು ರಿಯಲ್-ಟೈಮ್‌ನಲ್ಲಿ ಸಂಯೋಜಿಸುತ್ತದೆ; ಡಿಸ್ಕ್‌ಗೆ ಬರೆಯುವುದಿಲ್ಲ, ನಕಲಿಸುವುದಿಲ್ಲ, ಸಮಕಾಲೀಕರಣಕ್ಕಾಗಿ ಕಾಯುವುದಿಲ್ಲ.

ಬಹು-ಸಂಸ್ಥೆ ಸಂದರ್ಭಗಳಲ್ಲಿ ಸಿಸ್ಟಮ್ ಟೇಬಲ್‌ಗಳು ಅತಿವೃದ್ಧಿಗೊಳ್ಳುವ ಸಮಸ್ಯೆಯನ್ನು ಇದು ಪರಿಹರಿಸುತ್ತದೆ: ಒಂದು ಲಕ್ಷ ಟೇಬಲ್‌ಗಳಿಂದ ಒಂದು ಲಕ್ಷ ಸಾಲುಗಳ ಭೌತಿಕ ಡೈರೆಕ್ಟರಿ ಉಂಟಾಗುವುದಿಲ್ಲ; ಕ್ಲೈಂಟ್‌ಗೆ ಕಾಣುವ ಆಬ್ಜೆಕ್ಟ್‌ಗಳು ಯಾವಾಗಲೂ ಪ್ರಸ್ತುತ ಡೈರೆಕ್ಟರಿಗೆ ಸರಿಹೊಂದುತ್ತವೆ.

## ಸ್ಕ್ಯಾನ್

`VirtualSysTableScan` ಸಾಲುಗಳನ್ನು ಬ್ಲಾಕ್‌ಗಳಲ್ಲಿ ಸ್ಟ್ರೀಮ್ ಮಾಡಿ ಉತ್ಸರ್ಜಿಸುತ್ತದೆ. ಎನ್ಯುಮರೇಟ್ ಮಾಡುವಾಗ ಮೆಮೊರಿ ಸ್ಥಿರವಾಗಿರುತ್ತದೆ; `oid = X`, `attrelid = X` ಅಥವಾ `(relnamespace, relname)` ಪ್ರೆಡಿಕೇಟ್‌ಗಳನ್ನು ಒಮ್ಮೆ `SYS_META_OID` ಪಾಯಿಂಟ್ ಚೆಕ್ ಆಗಿ ವಿಶ್ಲೇಷಿಸಲಾಗುತ್ತದೆ; ಇಡೀ ನೇಮ್‌ಸ್ಪೇಸ್ ಅನ್ನು ಸುತ್ತುವುದಿಲ್ಲ.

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

`SessionAuth` ನ `RoleScope` ಭೌತಿಕವಾಗಿ ಕಾಣಿಸುವ ವ್ಯಾಪ್ತಿಯನ್ನು ನಿರ್ಧರಿಸುತ್ತದೆ: ಡೇಟಾಬೇಸ್ ಮಟ್ಟದ ಪಾತ್ರಗಳು ಪ್ರಸ್ತುತ ಡೇಟಾಬೇಸ್‌ನ್ನು ಮಾತ್ರ ಓದುತ್ತವೆ, ಸಂಸ್ಥೆ ವ್ಯವಸ್ಥಾಪಕರು ಇಡೀ ಸಂಸ್ಥೆಯನ್ನು ಓದಬಹುದು, ಕ್ಲಸ್ಟರ್ ಸೂಪರ್‌ಯೂಸರ್‌ಗಳು ಸಂಸ್ಥೆಗಳ ನಡುವೆ ಕಾರ್ಯನಿರ್ವಹಿಸಬಹುದು. ಸಂಸ್ಥೆಗಳ ನಡುವಿನ ಪ್ರತ್ಯೇಕತೆ SQL `WHERE` ಅನ್ನು ಅವಲಂಬಿಸುವುದಿಲ್ಲ.

ಸ್ಥಿರ ಡಿಕ್ಷನರಿಗಳು ಕಂಪೈಲ್ ಸಮಯದಲ್ಲಿ ರಚಿಸಲ್ಪಡುತ್ತವೆ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ಮುಂತಾದವು; ಕ್ವೆರಿಗಳು ಹೀಪ್ ಮೆಮೊರಿಯನ್ನು ಮೀಸಲಿಡುವುದಿಲ್ಲ.

## ಡೈರೆಕ್ಟರಿ ಆವರಣ

- ಮುಖ್ಯ ಡೈರೆಕ್ಟರಿಗಳು PG 17/18/19ರ ಕಾಲಮ್ ವಿಕಾಸವನ್ನು ಒಳಗೊಂಡಿವೆ: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ಟೇಬಲ್‌ನ ಸಾಲು-ಸುರಕ್ಷತಾ ಸ್ವಿಚ್ ಅನ್ನು ಪ್ರತಿಬಿಂಬಿಸುತ್ತದೆ), `pg_attribute.attgenerated`, ಹಾಗೆಯೇ ಅಂತರ್ಗತ `tableoid` ಮತ್ತು `xmin`.
- ಸೀಕ್ವೆನ್ಸ್‌ಗಳು, ನಿರ್ಬಂಧಗಳು, ಡೀಫಾಲ್ಟ್‌ಗಳು, ಪಾಲಿಸಿಗಳು ಮತ್ತು ಟ್ರಿಗರ್‌ಗಳ OIDಗಳನ್ನು ಒಂದೇ ಸ್ನ್ಯಾಪ್‌ಶಾಟ್-ಮಟ್ಟದ ವಿತರಣಾ ಟೇಬಲ್‌ನಿಂದ ನಿಗದಿತ ಕ್ರಮದಲ್ಲಿ ರಚಿಸಲಾಗುತ್ತದೆ: FNV-1a ಸೀಡ್ ಜೊತೆಗೆ ಲೀನಿಯರ್ ಪ್ರೋಬಿಂಗ್ ಬಳಸಿ, ಮೊದಲು ಈಗಾಗಲೇ ಸಂಗ್ರಹಿಸಲಾದ OIDಗಳನ್ನು ಸಂರಕ್ಷಿಸಲಾಗುತ್ತದೆ; ಹೀಗಾಗಿ ಹಲವು ಆಬ್ಜೆಕ್ಟ್‌ಗಳ OIDಗಳು ಎಂದಿಗೂ ಪುನರಾವರ್ತನೆಯಾಗುವುದಿಲ್ಲ.
- `pg_roles`, `pg_user`, `pg_authid` ಮತ್ತು `pg_db_role_setting` ಅನ್ನು ಸಂಸ್ಥೆ ಪಾತ್ರ ಡೈರೆಕ್ಟರಿಯಿಂದ ಸಂಯೋಜಿಸಲಾಗುತ್ತದೆ: ಸಂಪರ್ಕ ಮಿತಿ, ಮಾನ್ಯತೆ ಅವಧಿ ಮತ್ತು ಅನುಮತಿ ಫ್ಲಾಗ್‌ಗಳನ್ನು ಪಾತ್ರ ಮೆಟಾಡೇಟಾದಿಂದ ಪಡೆಯಲಾಗುತ್ತದೆ; ಡೇಟಾಬೇಸ್ ಮತ್ತು ಪಾತ್ರಗಳ ಟೈಮ್‌ಔಟ್ ಮಿತಿಗಳನ್ನು ಅನುಕ್ರಮವಾಗಿ ಸೆಟ್ಟಿಂಗ್ ಸಾಲುಗಳಾಗಿ ಪ್ರಕ್ಷೇಪಿಸಲಾಗುತ್ತದೆ; ಮೂಲವು ಪಾತ್ರ ಮೆಟಾಡೇಟಾವನ್ನು ಒದಗಿಸದಿದ್ದರೆ, ಸೆಷನ್‌ನ ಸ್ವಂತ ಪಾತ್ರಕ್ಕೆ ಮರುಹೋಗಲಾಗುತ್ತದೆ.
- `pg_database.datconnlimit` ಡೇಟಾಬೇಸ್‌ನ ಸಂಪರ್ಕದ ಮಿತಿಯನ್ನು ಪ್ರತಿಬಿಂಬಿಸುತ್ತದೆ; `0` (ವಂಶಪಾರಂಪರ್ಯ/ಮಿತಿಯಿಲ್ಲ) ಅನ್ನು `-1`ಕ್ಕೆ ಮ್ಯಾಪ್ ಮಾಡಲಾಗುತ್ತದೆ.
- ಮಾನಿಟರಿಂಗ್ ವ್ಯೂಗಳು pgAdmin 4 ಡ್ಯಾಶ್‌ಬೋರ್ಡ್ ಮತ್ತು ಆಬ್ಜೆಕ್ಟ್ ಟ್ರೀಗಳನ್ನು ಆವರಿಸುತ್ತವೆ: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ಮುಂತಾದವು. `rolbypassrls` ರೋಲ್‌ನ ವಾಸ್ತವ `BYPASSRLS` ಗುಣಲಕ್ಷಣವನ್ನು ಪ್ರತಿಬಿಂಬಿಸುತ್ತದೆ; ಸೂಪರ್‌ಯೂಸರ್‌ಗಳು ಅದನ್ನು ಸಚ್ಚವಾಗಿ ಹಿಂದಿರುಗಿಸುತ್ತವೆ.
- ಸಂಪೂರ್ಣ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ಮುಂತಾದವು.
- `pg_trigger` ಫಾರೆನ್ ಕೀಗಳಿಂದ ಆಂತರಿಕ ಟ್ರಿಗರ್ ಸಾಲುಗಳನ್ನು ರಚಿಸುತ್ತದೆ; `pg_policy`/`pg_policies` ಪಾಲಿಸಿ ಕಮಾಂಡ್‌ಗಳು, ಲೂಸ್ ಅಥವಾ ಸೀಮಿತ ಮೋಡ್‌ಗಳು ಮತ್ತು ರೋಲ್ ಪಟ್ಟಿಗಳನ್ನು ಪ್ರಕ್ಷೇಪಿಸುತ್ತವೆ; `pg_policies.schemaname` ಟೇಬಲ್ ಸೇರಿರುವ ಸ್ಕೀಮಾದಿಂದ ವಿಶ್ಲೇಷಿಸಲ್ಪಡುತ್ತದೆ; `information_schema.triggers` ಮತ್ತು `information_schema.sequences` ಟೇಬಲ್ ಹಾಗೂ ಸೀಕ್ವೆನ್ಸ್ ಡೈರೆಕ್ಟರಿಗಳಿಂದ ರಿಯಲ್-ಟೈಮ್‌ನಲ್ಲಿ ಸಂಯೋಜಿಸಲ್ಪಡುತ್ತವೆ.

## ಬಿಲ್ಲಿಂಗ್ ವ್ಯೂಗಳು

`pg_stat_org_usage`（9001）ದಿಂದ `pg_billing_current`（9005）ವರೆಗಿನವು ಓದುವಿಕೆಗೆ-ಮಾತ್ರ ವರ್ಚುವಲ್ ವ್ಯೂಗಳಾಗಿದ್ದು, ಪ್ರತಿ ಸಂಸ್ಥೆಗೆ ಶೂನ್ಯ ಸಂಗ್ರಹಣೆ.

`storage_byte_sec` `u128` ಮತ್ತು ವಿಳಂಬಿತ ವರ್ಗಾವಣೆಯನ್ನು ಬಳಸುತ್ತದೆ: ನಿಷ್ಕ್ರಿಯ ಡೇಟಾಬೇಸ್‌ಗಳು ಖಾಲಿ ಬಕೆಟ್‌ಗಳನ್ನು ಬರೆಯುವುದಿಲ್ಲ; ಓದುವಾಗ ಪ್ರಸ್ತುತ ತಾರ್ಕಿಕ ಗಾತ್ರವನ್ನು ಕಳೆದುಹೋದ ಸೆಕೆಂಡ್‌ಗಳ ಸಂಖ್ಯೆಯಿಂದ ಗುಣಿಸಲಾಗುತ್ತದೆ. `pg_stat_org_usage` ಒಂದೇ ಸಂಸ್ಥೆಯಲ್ಲಿನ ಎಲ್ಲಾ ಕಾಣಿಸುವ ಡೇಟಾಬೇಸ್‌ಗಳನ್ನು ಒಂದೇ ಸಾಲಿನಲ್ಲಿ ಸಂಯೋಜಿಸುತ್ತದೆ; `pg_billing_current` ನ `storage_gb_month` ಮತ್ತು `storage_gib_month` ಕೂಡ ವ

## ಸಿಸ್ಟಮ್ ಫಂಕ್ಷನ್‌ಗಳು

`SysFuncEval` ಎಂಬುದು `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` ಹಾಗೂ ಅನುಮತಿ ಮತ್ತು ವಿವರಣಾ ಫಂಕ್ಷನ್‌ಗಳನ್ನು ಮೌಲ್ಯಮಾಪನ ಮಾಡುತ್ತದೆ. ಟ್ರಿಗರ್‌ಗಳು, ನಿಯಮಗಳು ಮತ್ತು ವಿಭಾಗದ ವಿವರಕಗಳನ್ನು `MetaSource` ಯ ಐಚ್ಛಿಕ ವಿಧಾನಗಳ ಮೂಲಕ OID ಆಧಾರದ ಮೇಲೆ ಪ್ರಶ್ನಿಸಲಾಗುತ್ತದೆ; ಸೂಚ್ಯಂಕ ಮತ್ತು ನಿರ್ಬಂಧ ಹುಡುಕಾಟವು ಸೆಷನ್‌ನ ದೃಶ್ಯವ್ಯಾಪ್ತಿಯನ್ನು ಆವರಿಸುತ್ತದೆ (ಸಂಸ್ಥೆ ನಿರ್ವಾಹಕರು ಮತ್ತು ಕ್ಲಸ್ಟರ್ ಸೂಪರ್‌ಯೂಸರ್‌ಗಳು ಕ್ರಾಸ್-ಡೇಟಾಬೇಸ್ ಹುಡುಕಾಟಕ್ಕೆ ಸಮರ್ಥರು); ಅಧಿಕೃತವಾಗಿ ಕಾಣಿಸದಿದ್ದಾಗ "ಕಂಡುಬಂದಿಲ್ಲ" ದೋಷವನ್ನು ಸಲ್ಲಿಸುತ್ತದೆ. `pg_get_viewdef` ವ್ಯೂ OID ಅನ್ನು ಸಹ ಸ್ವೀಕರಿಸುತ್ತದೆ; `pg_database_size` ಸದ್ಯದ ದೃಶ್ಯ ಡೇಟಾಬೇಸ್‌ನಲ್ಲಿ ಹುಡುಕುತ್ತದೆ ಮತ್ತು ಸೂಚ್ಯಂಕ ಬೈಟ್‌ಗಳನ್ನೂ ಲೆಕ್ಕಕ್ಕೆ ಸೇರಿಸುತ್ತದೆ. `set_config` ಮೂಲಕ ಮಾಡಿದ ಬದಲಾವಣೆಗಳು ಅದೇ ಸೆಷನ್‌ನಲ್ಲಿ ದೃಶ್ಯವಾಗಿರುತ್ತವೆ.
