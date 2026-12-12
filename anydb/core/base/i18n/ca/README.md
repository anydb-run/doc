# anydb_base

Tipus bàsics compartits per totes les capes d'anydb: identificadors de llogater i objectes, banderes de permisos, intervals de claus, marcadors de versió, valors numèrics de PostgreSQL, `Datum` de còpia zero, microllots columnars i errors unificats.

Només depèn de `anydb_int` i no realitza cap E/S. Les capes superiors l'utilitzen per descriure l'aïllament entre llogaters, els límits de l'espai de claus, els tipus en línia i la semàntica d'error.

`OwnedDatum`, `SqlDecimal` i els tipus de marcadors de temps són utilitzats simultàniament pel motor SQL, la codificació de files de `core/tuple` i la ruta de desxifratge de `kv/tikv`; per tant, els decimals d'alta precisió i les dependències temporals es comparteixen a nivell de crate, sense dividir les característiques segons el dialecte SQL.

## Ús

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // El llogater 0 està reservat per al directori del sistema; els llogaters de negoci han de ser diferents de zero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Interval semiobert [prefix, strinc(prefix)); el prefix format íntegrament per 0xFF s'estén fins al final de l'espai de claus.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // El tipus numeric de PostgreSQL admet NaN i els infinits positiu i negatiu.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Els microllots columnars emmagatzemen columnes de mida fixa i utilitzen un mapa de bits independent per registrar els valors buits.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfícies

### Identificadors i permisos

- `TenantId`: identificador de llogater de tipus `u64`; `SYS` és 0 i està reservat per al directori del sistema; `check_user` rebutja els llogaters del sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadors d'objectes de directori i de quatre nivells d'espai de noms (`ScopeId` s'utilitza per aïllar el prefix compartit de plantilles en Mode A, i `ColId` també actua com a ID de Fory Tag).
- `RoleScope`: abast administratiu del rol, amb `ClusterSuperuser`, `TenantAdmin` i `DatabaseScoped`; definició única a tot l'emmagatzematge; `to_u8` / `from_u8` serveixen per codificar i desxifrar metadades.
- `StorageEpoch`: generació d'emmagatzematge; `advance` s'utilitza per truncar i aïllar tasques antigues amb complexitat O(1).
- `PrivFlag`: banderes de permís `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`; admet operacions bit a bit i la combinació `ALL`.

### Jerarquia d'emmagatzematge

- `StorageTier`: `Hot`, `Hybrid` i `Cold`; la ruta càlida utilitza `Hot` per defecte.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` i `ReadOnly`.
- `TierPolicy`: jerarquia i política d'escriptura de `Copy`; `HOT_ONLY` és el valor per defecte sense sobrecàrrega, i `is_hot_only` i `allows_write` són `const fn`; tant `Cold` com `ReadOnly` rebutgen les escriptures.

### Intervals de claus

- `KeyBound`: tres tipus de punts finals: `Unbounded`, `Included` i `Excluded`.
- `KeyRange`: interval semiobert `[begin, end)` que ofereix `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: successor immediat d'un prefix; si el prefix és buit o està format íntegrament per `0xFF`, retorna `None`.

### Versió i espai de claus

- `Tso`: Oracle de marcadors de temps monotònics de 64 bits assignat pel PD de TiKV (46 bits superiors per als mil·lisegons físics + 18 bits inferiors per al comptador lògic); ofereix `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: identificador de keyspace de clúster de 24 bits per validar l'API v2 de TiKV (límit màxim `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` retorna 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` proporciona el límit superior exclusiu, i el keyspace final retorna `[b'y']` per coincidir amb la regla de TiKV que exigeix un `end_key` no buit.
- `KeyPrefix`: prefix de clau físic emmagatzemat en una pila integrada (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofereix `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: domini d'aïllament arrel a nivell de clúster de TiKV, que inclou `Default` (`"anydb"`), `Named` (construït amb `named` i validat perquè no sigui buit ni contingui `'/'`) i `Id(KeyspaceId)`.

### Valors numèrics i tipus

- `PgNumeric`: decimal finit amb `NaN`, `Infinity` i `-Infinity`; l'ordenació segueix PostgreSQL; admet anàlisi, formatatge i arrodoniment semiprop de zero.
- `SqlType`: tipus integrats de PostgreSQL 19, tipus sense signe i d'ampliació d'alta amplada (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), així com `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob` de MariaDB i Oracle; `oid` / `from_oid` permeten el mapeig bidireccional, i els tipus estesos també ofereixen mapejos directes i inversos per als OID d'arrays.
- `OidMap`: OID natius de PostgreSQL i interval fix d'extensions `EXT_BASE`.

### Model de dades

- `Datum<'a>`: empra referències a text, cadenes de bytes i valors numèrics per desxifrar sense còpies; també inclou `Date` (dies des de l'època Unix), `Time` / `TimeTz` (microsegons), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: posseeix text, cadenes de bytes i vectors, i els pot tornar a cedir com a `Datum`.
- `PgInterval`: representació en tres parts de l'`interval` de PostgreSQL, amb mesos, dies i microsegons; els mesos i els dies són magnituds calendàries, no durades fixes.
- `RowSlice<'a>`: fila que incorpora en línia 16 valors dins d'un `SmallVec`.
- `BatchChunk`: buffers de columnes d'amplada fixa, bitmap de valors nuls i selecció de files actives amb `SelVec`; `SelVec` admet selecció total i màscara de bits.

### Temps d'espera

- `TimeoutKind`: cinc tipus de temps d'espera: sentència, transacció, inactivitat dins d'una transacció, espera de bloqueig i inactivitat de sessió; `sqlstate` i `message` corresponen a l'SQLSTATE i al missatge original de PostgreSQL 19; `is_fatal` distingeix `ERROR` de `FATAL`.
- `TimeoutCeiling`: límit dur imposat per qualsevol dels nivells de llogater, base de dades o rol; `strict_multi_tenant` proporciona els valors predeterminats d'aïllament multillogater; `0` indica que no hi ha límit en aquest nivell. `validate_child` rebutja configuracions de fill més amples que el nivell pare, `validate_explicit_set` rebutja tant valors fora de límits com `0` explícit quan el nivell pare no és zero (utilitzar `RESET` per heretar), i `clamp_to` estreté la configuració existent en temps d'execució segons el nivell pare.
- `TimeoutCfg`: valor de temps d'espera sol·licitat per la sessió; `0` indica que no s'ha sol·licitat i no es pot eludir cap límit no nul.
- `EffectiveTimeout`: `resolve` pren el menor valor no nul entre la sol·licitud de sessió i els nivells de llogater, base de dades i rol; `lock_ttl_cap_ms` queda determinat només pels tres darrers nivells, no existeix cap límit global a nivell de procés.
- `resolve_conn_limit`: pren el menor límit efectiu de connexions entre els tres nivells de llogater, base de dades i rol; `0` i valors negatius indiquen que el nivell no té límit o que hereta, i es retorna `0` si cap dels tres nivells establí un límit.
- `TimeoutBudget`: tres grups de terminis `Instant` per a sentència, transacció i bloqueig; proporciona `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`; en cas d'empat, el bloqueig té prioritat i el temps d'espera de transacció es notifica primer degut a `FATAL`.

### Errors i eines

- `Error`: error categoritzat; `sqlstate` mapeja a l'SQLSTATE de PostgreSQL, `is_retryable` marca conflictes reintentables i `to_pg_diag` converteix a diagnòstics de cable.
- `PgDiag`: mapeja els camps `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` del `ErrorResponse` v3 de PostgreSQL; proporciona `with_detail`, `with_hint`, `with_position`, `with_object` i constructors d'errors d'alta freqüència.
- `pg_err`: 269 constants SQLSTATE i 3603 plantilles de missatges d'error generades per `tool/pgErrSync.js` a partir de PostgreSQL 19; `lookup_errmsg_sqlstate` coincideix el missatge per fragments literals i retorna l'SQLSTATE.
- `Result<T>`: àlies de resultat que utilitza sempre `Error`.
- `crc32`, `now_us`: suma de comprovació CRC32 i rellotge de grana gruixuda a nivell de microsegons.
