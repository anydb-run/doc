# anydb_base

Tipus fonamentals compartits entre totes les capes d'anydb: identificadors d'org i d'objecte, bits de privilegis, rangs de claus, marques de versió, numèrics de PostgreSQL, `Datum` de còpia zero, microlots columnars i errors unificats.

Només depèn de `anydb_int` i no realitza cap E/S. Les capes superiors l'utilitzen per descriure l'aïllament d'org, els límits de l'espai de claus, els tipus de xarxa i la semàntica de fallada.

`OwnedDatum`, `SqlDecimal` i els tipus de marca de temps s'utilitzen simultàniament pel motor SQL, la codificació de files de `core/tuple` i el recorregut de descodificació de `kv/tikv`. Per tant, les dependències de decimals i temps d'alta precisió es mantenen compartides a nivell de crate i no es divideixen en característiques per dialecte SQL.

## Ús

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // L'org 0 està reservat per al catàleg del sistema; els orgs empresarials han de ser diferents de zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Interval semibreu [prefix, strinc(prefix)); un prefix format íntegrament per 0FF s'estén fins al final de l'espai de claus.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Els numèrics de PostgreSQL admeten NaN i l'infinit positiu i negatiu.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Els microlots columnars emmagatzemen columnes d'amplada fixa i utilitzen un mapa de bits separat per registrar els valors nuls.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfície

### Identitat i privilegis

- `OrgId`: un identificador d'org de tipus `u64`; `SYS` és 0 i està reservat per al catàleg del sistema. `check_user` rebutja l'org del sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadors d'objectes del catàleg i del nom d'espai de quatre nivells (`ScopeId` proporciona l'aïllament inicial per a les plantilles compartides del Mode A; `ColId` també actua com a ID d'etiqueta Fory).
- `RoleScope`: l'abast administratiu d'un rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. És la definició única de tot el repositori; es proporcionen `to_u8` / `from_u8` per a la codificació i descodificació de metadades.
- `StorageEpoch`: la generació d'emmagatzematge. `advance` s'utilitza per a un escurçament O(1) i per aïllar tasques obsoletes.
- `PrivFlag`: bits de privilegi per a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`, amb suport per a operacions bit a bit i la combinació `ALL`.

### Capes d'emmagatzematge

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la ruta calenta predeterminada és `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: estratificació i política d'escriptura per a `Copy`; `HOT_ONLY` és el valor predeterminat sense cap sobrecàrrega; `is_hot_only` i `allows_write` són `const fn`; tant `Cold` com `ReadOnly` rebutgen les escriptures.

### Rangs de claus

- `KeyBound`: tres tipus de punts extrems — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval semiobert `[begin, end)`; ofereix `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: successor immediat d'un prefix; retorna `None` per a un prefix buit o un prefix format íntegrament per `0xFF`.

### Versió i espai de claus

- `Tso`: un Oracle de marcadors de temps monotònic de 64 bits assignat per TiKV PD (46 bits d'ordre superior de mil·lisegons físics + 18 bits d'ordre inferior de comptador lògic); ofereix `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida l'ID d'espai de claus del clúster de 24 bits per a l'API v2 de TiKV (límit superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` genera 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` proporciona el límit superior exclusiu i retorna `[b'y']` per a l'últim espai de claus, per tal de complir la regla de TiKV sobre un `end_key` no buit.
- `KeyPrefix`: prefix físic de clau en una pila inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofereix `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: àmbit d'aïllament arrel a nivell de clúster de TiKV, que conté `Default` (`"anydb"`), `Named` (construït mitjançant `named`; es valida que no sigui buit i que no contingui `'/'`) i `Id(KeyspaceId)`.

### Numèrics i tipus

- `PgNumeric`: decimals finits més `NaN`, `Infinity`, `-Infinity`; l'ordenació segueix PostgreSQL; admet l'analització, el formatatge i l'arrodoniment a mitja distància lluny de zero.
- `SqlType`: tipus integrats de PostgreSQL 19, tipus no signats i amplis estesos (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), a més de `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob` de MariaDB i Oracle; `oid` / `from_oid` són bidireccionals, i els tipus estesos també inclouen mapatges d'OID de matrius en sentit directe i invers.
- `OidMap`: OID natiu de PostgreSQL i rang d'extensions fix `EXT_BASE`.

### Model de dades

- `Datum<'a>`: pren en préstec text, cadenes de bytes i valors numèrics per a una desxifració sense còpia; també inclou `Date` (dies des de l'època Unix), `Time` / `TimeTz` (microsegons), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: posseeix text, cadenes de bytes i vectors, i es pot tornar a prendre en préstec com a `Datum`.
- `PgInterval`: Representació de tres components de l’`interval` de PostgreSQL en mesos, dies i microsegons, on els mesos i els dies són magnituds basades en el calendari i no pas durades fixes.
- `RowSlice<'a>`: Una fila que integra 16 valors dins d’una `SmallVec`.
- `BatchChunk`: Un búfer de columna d’amplada fixa, un mapa de bits de nuls i una `SelVec` per seleccionar les files actives; `SelVec` admet seleccionar-ho tot i emprar màscares de bits.

### Temps d’espera

- `TimeoutKind`: Cinc categories de temps d’espera: instrucció, transacció, inactivitat dins d’una transacció, espera de bloqueig i inactivitat de sessió. `sqlstate` i `message` es corresponen amb SQLSTATE i el text del missatge original de PostgreSQL 19; `is_fatal` distingeix entre `ERROR` i `FATAL`.
- `TimeoutCeiling`: Un límit màxim estricte aplicat a nivell d’organització, base de dades o rol. `strict_multi_org` proporciona el valor predeterminat per a l’aïllament multiorganització; `0` significa que no hi ha cap límit en aquest nivell. `validate_child` rebutja una configuració de nivell fill més permissiva que la del seu pare; `validate_explicit_set` rebutja tant els valors fora de rang com un `0` explícit quan el pare no és zero (cal utilitzar `RESET` per heretar-lo); `clamp_to` restringeix en temps d’execució les configuracions existents perquè no superin el límit del pare.
- `TimeoutCfg`: El valor de temps d’espera sol·licitat per la sessió; `0` significa que no s’ha sol·licitat i que no es pot eludir cap límit màxim no nul.
- `EffectiveTimeout`: `resolve` selecciona el valor no nul més petit entre els quatre nivells: sol·licitud de la sessió, organització, base de dades i rol; `lock_ttl_cap_ms` es determina exclusivament pels tres darrers nivells, sense cap límit global a nivell de procés.
- `resolve_conn_limit`: Selecciona el límit efectiu de connexions més petit entre els nivells d’organització, base de dades i rol; `0` o un valor negatiu significa que no hi ha cap límit o que s’hereta en aquest nivell. Si cap dels tres nivells estableix un límit, retorna `0`.
- `TimeoutBudget`: Tres conjunts de terminis `Instant` per a instruccions, transaccions i bloquejos, que exposeixen `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`. En cas d’empat, els temps d’espera dels bloquejos tenen prioritat; els de les transaccions es mostren primer perquè són `FATAL`.

### Errors i utilitats

- `Error`: Errors classificats. `sqlstate` es correspon amb SQLSTATE de PostgreSQL, `is_retryable` marca els conflictes reintentables i `to_pg_diag` els converteix en un diagnòstic per a la xarxa.
- `PgDiag`: Mapeja els camps `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de l’`ErrorResponse` de PostgreSQL v3; ofereix `with_detail`, `with_hint`, `with_position`, `with_object` i constructors per a casos d’error habituals.
- `pg_err`: 269 constants SQLSTATE i 3.603 plantilles de missatges d'error generades a partir de PostgreSQL 19 mitjançant `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` associa els missatges mitjançant fragments literals i retorna el SQLSTATE.
- `Result<T>`: Un àlies de resultat que sempre utilitza `Error`.
- `crc32`, `now_us`: Registra sumes de comprovació i un rellotge de granularitat grossa amb resolució en microsegons.
