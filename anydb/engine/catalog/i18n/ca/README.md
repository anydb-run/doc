# anydb_catalog

Directori `u64` il·limitat, disposició física de via única `phys_table_id` i invalidació a nivell de mil·lisegon d'anydb.

El namespace de quatre nivells `OrgId -> DatabaseId -> SchemaId -> TableId` no té límit superior. Les metadades s'emmagatzemen en taules de sistema reservades amb `phys_table_id` comprès entre `1..=1023`. Es poden consultar individualment objectes sota demanda, i la memòria resident depèn únicament del nombre de taules calentes.


## Ús

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Tots els identificadors globals són assignats uniformement per `anydb_autoid::SysIdAllocator`; el nivell del directori ja no manté cap asignador local.

## Interfície

### Namespace i taules de sistema

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organitzen les files de cerca puntual segons `(org, database, schema, table)`.
- `SYS_META_OID`: cerca inversa `(org, database, oid) -> obj_key`; `1..=16383` es reserva fixament per als objectes integrats d'arrencada, i els objectes d'usuari comencen a `16384`.
- L'interval de metadades CDC és `[SYS_META_DB, 64)`, que inclou bases de dades, esquemes, objectes, OID inversos, taules de rols i taules del sistema d'organització; `meta_stream_range` utilitza el prefix de nou bytes de la taula com a límit i cobreix simultàniament l'espai de files `_r` i l'espai d'índexs `_i`.
- Les taules de coordinació es troben a `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72`, d'alta freq
- Zona del sistema no CDC `[128, 1024)`: `SYS_STATS=132`、`SYS_AUTOID=133`、`SYS_GC_TASK=134`、`SYS_HNSW_INTENT=135`、`SYS_USAGE_RAW_HOURLY=198`、`SYS_USAGE_DB_SUMMARY=201`、`SYS_USAGE_META_LEDGER=202`、`SYS_USAGE_USER_SUMMARY=203`、`SYS_USAGE_ORG_SUMMARY=204`、`SYS_USAGE_TABLE_END=205`; `is_system_key` cobreix tot el segment, i la codificació/descodificació de claus acaba amb `org_id_be || db_id_be || ... || node_id`, que permet actualitzacions sense bloqueig per node.
- `SYS_AUTOID`: nivell d'aigua de la finestra d'increment automàtic, la clau és `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` indiquen l'interval exacte per a la neteja per organització.
- `SYS_GC_LEASE`: lloguer del coordinador de GC de cada Keyspace. El titular és un identificador únic de procés de 128 bits, i el temps d'expiració agafa els mil·lisegons físics del TSO de PD; `Catalog::acquire_gc_lease` utilitza el mateix `start_ts` per completar la lectura, la determinació d'expiració i l'escriptura CAS, i en cas d'absència segueix `Assertion::NotExist`.
- `SYS_NODE_LEASE`: bategada del node, que registra el número de node, el titular del lloguer, la versió de schema aplicada i el `start_ts` de la transacció activa més antiga.

Totes les taules del sistema segueixen `b't' || encode_i64(id) || b"_r"` i es poden utilitzar directament transaccions de TiKV, Row v2 i CDC. El directori i la capa d'increment automàtic comparteixen el mateix nucli de confirmació: quan hi ha una sola regió i el nombre de claus no supera el límit, s'intenta una confirmació d'una fase; si es troba `already_committed_ts`, es considera directament correcte; quan la primera fase és pendent, es comprova només l'estat de la clau primària en mode de lectura; un cop es passa a la segona fase, ja no s'envia cap rebrot per a les claus secundàries.

### Disposició física de via única `phys_table_id`

- Les taules físiques, els esquemes, les vistes, les seqüències, els OID, els números de fila, els números de document GIN, els números de tasca GC i els números de feina DDL es distribueixen de manera unificada mitjançant la finestra monòtona sense estat de `anydb_autoid`, i tots els nodes de càlcul comparteixen la mateixa fila de nivell d'aigua.

### Emmagatzematge en memòria cau i invalidació

- `BoundedLru`: ranures de `hio_slab::Slab` més una llista enllaçada doble intrusiva; les coincidències, les insercions i les eliminacions tenen complexitat O(1); la taula de ranures i els índexs creixen segons calgui, i en alliberar l'espai lliure se retallen i es lliberen els contenidors.
- `CatalogCache` emmagatzema `Rc<TableMeta>` i les extensions dialectals; les coincidències no impliquen cap còpia; `get_cached` retorna directament l'entrada compartida.
- `CatalogInvalidation`: missatge `Copy` que només conté cinc `u64`, emetible entre nuclis mitjançant la xarxa mesh de `hio`; `table_id == 0` indica que s'ha de buidar tota la memòria cau, i en els altres casos només s'elimina la taula objectiu. `apply_invalidation` només pren emprestat `&self`.
- `MetaStream::invalidation`: projecta els esdeveniments CDC dins l'interval de metadades de nou bytes en missatges d'invalidació; les claus que no siguin de metadades s'ometen sense assignació de memòria.

### Model de metadades

- `ColumnMeta`: `col_id >= 1`; `default_val` admet l'afegida de columnes amb reescriptura zero en Row v2; `attgenerated` distingeix entre columnes normals, generades emmagatzemades i generades virtualment.
- `ConstraintMeta`: admet les restriccions `NOT NULL` de primer nivell (`contype = 'n'`) de PostgreSQL 17+, així com `conenforced` i `conperiod`.
- `IndexMeta`: emmagatzema els bytes de l'expressió de l'ordinal, `nulls_not_distinct`, les columnes `INCLUDE` i l'estat en línia.
- `OrgMeta`: `timeout_ceiling` és l'autoritat màxima de l'organització, `max_conn` limita el nombre de connexions de l'organització (`0` significa sense límit) i `require_tls` imposa TLS per organització.
- `DatabaseMeta`: a més del nom de la base de dades, el propietari i la informació de col·lació, s'hi afegeixen `timeout_ceiling` i `max_conn`; en escriure, no poden ser menys restrictius que els de l'organització a què pertany.
- `RoleMeta`: s'emmagatzema per `(org_id, role_id)` i crea un índex de noms sobre `(org_id, name)`; inclou `scope`, `allowed_db_id`, indicadors d'inici de sessió i de creació de bases de dades, rols, auditoria i replicació, `conn_limit`, `rolvaliduntil`, el verificador SCRAM i `timeout_ceiling`. Organitzacions diferents poden tenir cadascuna rols amb el mateix nom, com ara `app` o `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: en escriure, es comprova que el nivell de subcap no sigui menys restrictiu que el de l'organització; si se'n surt, es retorna SQLSTATE `42501`, i si dins la mateixa organització ja existeix un rol amb el mateix nom, es retorna `42710`; la creació i el canvi de nom garanteixen la unicitat de l'índex de noms mitjançant una asseveració d'inexistència, i l'esborrament i el canvi de nom mantenen sincronitzat l'índex de noms.
- `TableMeta.tier_policy`: jerarquia de dades calentes i fredes i política d'escriptura; per defecte, `HOT_ONLY`.
- `DatabaseMeta`: s'hi afegeixen `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` i `ctype`.
- La codificació només té un format compacte normalitzat: després dels camps essencials fixos hi ha opcionalment sufixos TLV del dialecte. Les columnes d'array conserven alhora les dues representacions: la concreta `*Array` i `AnyArray + elem_type`; `elem_type` fa el viatge d'anada i tornada sense pèrdues.
- Totes les operacions compostes d'escriptura completen la lectura, la validació i l'escriptura prèvia dins del mateix `start_ts`; `register_table` registra abans d'escriure el nivell d'invalidació observat i, després del commit, reomple la memòria cau segons la frescor.
