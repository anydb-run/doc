# anydb_catalog

Catalog nelimitat de `u64` pentru anydb, aranjare fizică pe o singură cale `phys_table_id` și inactivare la nivel de milisecundă.

Spațiul de nume pe patru niveluri `OrgId -> DatabaseId -> SchemaId -> TableId` nu are limită; metadatele sunt stocate în tabelele de sistem rezervate cu `phys_table_id` de la `1..=1023`, interogarea punctuală a unui obiect se face la cerere, iar memoria rezidentă depinde doar de numărul de tabele fierbinți.


## Utilizare

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Identificatorii globali sunt alocați în mod unificat de `anydb_autoid::SysIdAllocator`, iar stratul de catalog nu mai deține un alocator local.

## Interfețe

### Spații de nume și tabele de sistem

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organizează rândurile pentru interogări punctuale în funcție de `(org, database, schema, table)`.
- `SYS_META_OID`: căutare inversă `(org, database, oid) -> obj_key`; intervalul `1..=16383` este rezervat în mod fix pentru obiectele de ghidare încorporate, iar obiectele utilizatorilor încep de la `16384`.
- Intervalul de metadate CDC este `[SYS_META_DB, 64)`, incluzând baze de date, scheme, obiecte, căutare inversă OID, tabele de roluri și tabele de sistem ale organizației; `meta_stream_range` folosește un prefix de tabel de nouă octeți ca delimitator, acoperind simultan spațiul de rânduri `_r` și spațiul de indici `_i`.
- Tabelele de coordonare se află în `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` cu frecvență ridicată. Niciunul dintre acestea nu intră în fluxul de metadate CDC.
- Zona de sistem non-CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` acoperă întregul interval, iar codificarea/decodificarea cheilor se termină cu `org_id_be || db_id_be || ... || node_id`, permițând actualizări fără blocare pe noduri.
- `SYS_AUTOID`: nivelul fereștrii de autoincrementare, cheia fiind `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` specifică intervalul exact pentru curățarea pe organizații.
- `SYS_GC_LEASE`: concesiunea fiecărui coordonator GC de Keyspace. Deținătorul este un identificator unic de proces de 128 de biți, iar termenul de expirare se preia din milisecundele fizice ale TSO-ului PD; `Catalog::acquire_gc_lease` folosește același `start_ts` pentru a finaliza citirea, determinarea expirării și scrierea CAS; în absența unui rând se trece prin `Assertion::NotExist`.
- `SYS_NODE_LEASE`: bătăile inimii nodului, înregistrând numărul nodului, deținătorul concesiunii, versiunea de schemă aplicată și cel mai vechi `start_ts` al tranzacțiilor active.

Toate tabelele de sistem respectă `b't' || encode_i64(id) || b"_r"` și pot folosi direct tranzacțiile TiKV, Row v2 și CDC. Stratul de catalog și stratul de autoincrementare partajează același nucleu de commit: într-o singură zonă și atâta timp cât numărul de chei nu depășește limita, se încearcă un commit într-o singură fază; dacă se întâlnește `already_committed_ts`, operația reușește direct; când faza întâi este încă în așteptare, se verifică starea cheii primare printr-o interogare de tip read-only; după intrarea în faza a doua, nu se mai trimit operații de rollback pentru cheile secundare.

### Aranjare fizică pe o singură cale `phys_table_id`

- Tabelele fizice, schemele, vederile, secvențele, OID-urile, numerele de rând, numerele de documente GIN, numerele de sarcini GC și numerele de joburi DDL sunt alocate în mod unificat de fereastra monotonă fără stare a `anydb_autoid`, iar toate nodurile de calcul partajează același rând de nivel.

### Cache și invalidare

- `BoundedLru`: combină sloturile `hio_slab::Slab` cu o listă înlănțuită dublu-intruzivă; găsirea, inserarea și eliminarea au complexitate O(1); tabelul de sloturi și indexul se extind la cerere, iar la recuperarea spațiului liber, containerul este redus și eliberat.
- `CatalogCache` stochează `Rc<TableMeta>` și extensiile dialectului, cu zero copiere la găsirea în cache; `get_cached` returnează direct intrarea partajată.
- `CatalogInvalidation`: un mesaj `Copy` format doar din cinci `u64`, care poate fi difuzat între nuclee prin mesh-ul `hio`; `table_id == 0` înseamnă golirea întregului cache, în timp ce alte valori elimină doar tabelul vizat. `apply_invalidation` împrumută doar `&self`.
- `MetaStream::invalidation`: proiectează evenimentele CDC din intervalul de metadate de nouă octeți în mesaje de invalidare; cheile care nu sunt metadate sunt omise fără alocare.

### Model de metadate

- `ColumnMeta`: `col_id >= 1`, `default_val` permite completarea coloanelor fără suprascriere în Row v2, iar `attgenerated` distinge între coloane obișnuite, generate stocat și generate virtual.
- `ConstraintMeta`: suportă constrângeri `NOT NULL` de primă clasă în PostgreSQL 17+ (`contype = 'n'`), precum și `conenforced` și `conperiod`.
- `IndexMeta`: păstrează octeții expresiei de indexare, `nulls_not_distinct`, coloanele `INCLUDE` și starea online.
- `OrgMeta`: `timeout_ceiling` reprezintă limita superioară la nivel de organizație, `max_conn` restricționează numărul de conexiuni ale organizației (`0` = nelimitat), iar `require_tls` impune TLS pe organizație.
- `DatabaseMeta`: pe lângă numele bazei de date, proprietarul și informațiile de sortare, se adaugă `timeout_ceiling` și `max_conn`; la scriere, valorile nu pot fi mai laxe decât cele ale organizației părinte.
- `RoleMeta`: stocare pe cheia `(org_id, role_id)`, index de nume pe `(org_id, name)`; include `scope`, `allowed_db_id`, fanioane de autentificare și de creare bază / creare rol / audit / replicare, `conn_limit`, `rolvaliduntil`, subverificatori SCRAM și `timeout_ceiling`. Organizații diferite pot avea fiecare roluri cu același nume, cum ar fi `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: la scriere se verifică ca nivelul fiu să nu fie mai lax decât organizația; depășirea limitei întoarce SQLSTATE `42501`, iar un rol cu același nume în aceeași organizație întoarce `42710`; crearea și redenumirea folosesc aserțiuni de inexistență pentru a garanta unicitatea indexului de nume, iar ștergerea și redenumirea mențin indexul de nume sincron.
- `TableMeta.tier_policy`: stratificare cald/rece și politică de scriere, valoarea implicită fiind `HOT_ONLY`.
- `DatabaseMeta`: se completează cu `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Codificarea are un singur format compact normalizat: câmpuri de nucleu fixe urmate de o coadă TLV opțională de dialect. Coloanele de tip matrice păstrează simultan atât reprezentarea specifică `*Array`, cât și `AnyArray + elem_type`, iar `elem_type` este inversabil fără pierderi.
- Toate operațiunile de scriere compuse finalizează citirea, validarea și pre-scrierea în același `start_ts`; `register_table` înregistrează înainte de scriere nivelul de invalidare observat, iar după commit completează cache-ul în funcție de prospețime.
