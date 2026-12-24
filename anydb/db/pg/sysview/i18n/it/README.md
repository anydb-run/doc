# anydb_sysview

Cataloghi di sistema virtuali di PostgreSQL 19: `pg_catalog` e `information_schema` vengono sintetizzati in tempo reale, senza scrittura su disco, duplicazione o attesa di sincronizzazione.

Risolva il problema della crescita delle tabelle di sistema negli scenari multi-organizzazione: un milione di tabelle non genera un milione di righe nel catalogo fisico e gli oggetti visibili al client sono sempre coerenti con il catalogo corrente.

## Scansione

`VirtualSysTableScan` restituisce le righe in streaming, blocco per blocco. Durante l'enumerazione la memoria occupata resta costante; i predicati `oid = X`, `attrelid = X` o `(relnamespace, relname)` vengono risolti in un'unica ricerca puntiforme su `SYS_META_OID`, senza scorrere l'intero namespace.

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

Il `RoleScope` di `SessionAuth` determina l'ambito di visibilità fisica: i ruoli a livello di database leggono solo il database corrente, gli amministratori di organizzazione leggono l'intera organizzazione e i superutenti di cluster operano tra organizzazioni. L'isolamento inter-organizzativo non dipende dalla clausola SQL `WHERE`.

I dizionari statici vengono generati in fase di compilazione: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` e altri; le query non allocano memoria heap.

## Copertura del catalogo

- Il catalogo principale include l'evoluzione delle colonne di PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (che riflette l'interruttore di sicurezza a livello di riga della tabella), `pg_attribute.attgenerated`, oltre agli impliciti `tableoid` e `xmin`.
- Gli OID di sequenze, vincoli, valori predefiniti, policy e trigger vengono generati dalla stessa tabella di allocazione a livello di snapshot, secondo un ordine fisso: seed FNV-1a con sondaggio lineare; si preservano prima gli OID già memorizzati, in modo che oggetti diversi non abbiano mai lo stesso OID.
- `pg_roles`, `pg_user`, `pg_authid` e `pg_db_role_setting` vengono sintetizzati dal catalogo dei ruoli organizzativi: il limite di connessioni, la durata di validità e i flag di autorizzazione sono estratti dai metadati del ruolo; i timeout massimi per database e ruolo vengono proiettati rispettivamente come righe di impostazione. Se la sorgente non fornisce i metadati del ruolo, si ricorre al ruolo della sessione stessa.
- `pg_database.datconnlimit` riflette il limite di connessioni del database; `0` (ereditato/illimitato) viene mappato a `-1`.
- Le viste di monitoraggio coprono la dashboard e l'albero degli oggetti di pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` e altre. `rolbypassrls` riflette il reale attributo `BYPASSRLS` del ruolo; per i superutenti il valore è true.
- Intera suite `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` e altre.
- `pg_trigger` genera righe di trigger interne a partire dalle chiavi esterne; `pg_policy`/`pg_policies` proietta il comando della policy, la modalità permissiva o restrittiva e l'elenco dei ruoli; `pg_policies.schemaname` viene risolto a partire dallo schema di appartenenza della tabella. `information_schema.triggers` e `information_schema.sequences` vengono sintetizzati in tempo reale dal catalogo delle tabelle e delle sequenze.

## Viste di fatturazione

Da `pg_stat_org_usage` (9001) a `pg_billing_current` (9005) sono viste virtuali di sola lettura, con zero spazio di archiviazione per organizzazione.

`storage_byte_sec` utilizza `u128` e un accumulo differito: i database inattivi non scrivono bucket vuoti; al momento della lettura si moltiplica la dimensione logica corrente per i secondi trascorsi. `pg_stat_org_usage` aggrega in una riga tutti i database visibili della stessa organizzazione; `storage_gb_month` e `storage_gib_month` di `pg_billing_current` sono anch'essi calcolati sulla base dei byte-secondi accumulati.

## Funzioni di sistema

`SysFuncEval` valuta `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, oltre a funzioni relative a permessi e descrizioni. I descrittori di trigger, regole e partizioni vengono interrogati tramite i metodi opzionali di `MetaSource` in base all'OID; la ricerca di indici e vincoli copre l'ambito di visibilità della sessione (amministratori di organizzazione e superutenti di cluster possono operare tra database) e, in caso di assenza, restituisce un errore di elemento non trovato. `pg_get_viewdef` accetta anche l'OID della vista; `pg_database_size` cerca nel database attualmente visibile e include i byte degli indici. Le modifiche apportate da `set_config` sono visibili all'interno della stessa sessione.
