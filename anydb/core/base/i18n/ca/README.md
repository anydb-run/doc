# anydb_base

Tipus bàsics compartits per totes els nivells d'anydb: identificadors d'organització i d'objectes, banderes de permisos, rangs de claus, marques de temps de versió, tipus numèrics de PostgreSQL, `Datum` de còpia zero, microllots columnars i errors unificats.

Aquest mòdul només depèn de `anydb_int` i no realitza cap operació d'E/S. Els mòduls superiors l'utilitzen per descriure l'aïllament organitzatiu, els límits de l'espai de claus, els tipus de transmissió de xarxa i la semàntica d'error.

`OwnedDatum`, `SqlDecimal` i els tipus de marca de temps són utilitzats simultàniament pel motor SQL, la codificació de files de `core/tuple` i les rutes de descodificació de `kv/tikv`. Per tant, les dependències relacionades amb decimals d'alta precisió i el temps es mantenen compartides a nivell de crate, sense dividir-se en diferents funcionalitats segons el dialecte SQL.

## Mesurament de CPU per sol·licitud

`cpu::CpuMeter` llegeix el rellotge CPU del fil quan una tasca asíncrona comença i acaba d'executar-se. El temps en espera suspesa per xarxa o bloquejos no es factura. El límit de temps de CPU per execució del grup predeterminat del servei gestionat és d'1 segon.

`UsageSlice` és un registre fix de 128 bytes que el nucli de treball entrega al recopilador. `user_id` és el número estable de l'usuari de base de dades durant l'autenticació; zero indica que no està assignat. `cpu_ns` reserva els nanosegons de CPU del fil i es calcula després d'agrupar-los per usuari. El rol d'inici de sessió i els recomptadors de diagnòstic expressats en microsegons no participen en la facturació.

## Exemple d'ús

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // L'organització 0 està reservada per al catàleg del sistema; les organitzacions de negoci han de ser diferents de zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Interval tancat per l'esquerra i obert per la dreta: [prefix, strinc(prefix)); el prefix format íntegrament per 0xFF es pot estendre fins al final de l'espai de claus.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Els tipus numèrics de PostgreSQL admeten NaN i els infinits positiu i negatiu.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Els microllots columnars emmagatzemen columnes de amplada fixa i utilitzen mapes de bits independents per registrar els valors buits.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfície

### Identitat i permisos

- `OrgId`: identificador d'organització de tipus `u64`; `SYS` correspon a 0 i està reservat per al catàleg del sistema. `check_user` rebutja les organitzacions del sistema.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：identificadors d’objectes de quatre nivells d’espai de noms i de catàleg.
- `RoleScope`: àmbit de gestió d'un rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Aquesta definició és única en tota la base de codi; proporciona els mètodes `to_u8` / `from_u8` per codificar i descodificar metadades.
- `StorageEpoch`: generació d'emmagatzematge. `advance` permet realitzar retalls en O(1) i aïllar les tasques caducades.
- `PrivFlag`: banderes de permisos corresponents a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`; admet operacions bit a bit i la combinació `ALL`.

### Capes d'emmagatzematge

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la ruta càlida predeterminada és `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: política de jerarquització i escriptura de `Copy`; `HOT_ONLY` és el valor predeterminat sense sobrecàrrega; `is_hot_only` i `allows_write` són `const fn`; tant `Cold` com `ReadOnly` rebutgen les escriptures.

### Rangs de claus

- `KeyBound`: tres tipus de punts finals — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval semiobert `[begin, end)`; proporciona `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: successor immediat d'un prefix; si el prefix és buit o està format íntegrament per `0xFF`, retorna `None`.

### Versió i espai de claus

- `Tso`: oràcul de marques de temps monotòniques creixents de 64 bits assignat per TiKV PD (46 bits superiors de mil·lisegons físics + 18 bits inferiors de comptador lògic); proporciona `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID de 24 bits de l'espai de claus del clúster per validar l'API v2 de TiKV (llindar superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` retorna 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` retorna el límit superior exclusiu, i l'últim espai de claus retorna `[b'y']` per complir la regla de TiKV que exigeix que `end_key` no sigui buit.
- `KeyPrefix`: prefix de clau físic emmagatzemat directament a la pila (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); proporciona `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: àmbit d'aïllament arrel a nivell de clúster de TiKV, que inclou `Default` (`"anydb"`), `Named` (construït mitjançant `named`; valida que no sigui buit i que no contingui `'/'`) i `Id(KeyspaceId)`.

### Numèrics i tipus

- `PgNumeric`: decimals finits i `NaN`, `Infinity` i `-Infinity`; l'ordenació segueix PostgreSQL; admet l'anàlisi, el formatatge i l'arrodoniment semiprop de zero.
- `SqlType`: tipus integrats de PostgreSQL 19, tipus sense signe i tipus d'extensió àmplia (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), així com `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob` de MariaDB i Oracle; `oid` / `from_oid` permeten la conversió bidireccional, i els tipus d'extensió també inclouen mapaments d'OID d'array en sentit directe i invers.
- `OidMap`: OID natius de PostgreSQL i rang d'extensió fix `EXT_BASE`.

### Model de dades

- `Datum<'a>`: permet el descodatge sense còpia mitjançant el prèstat de text, cadenes d'octets i valors numèrics; també inclou `Date` (dies des de l'època Unix), `Time` / `TimeTz` (microsegons), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: possueix text, cadenes d'octets i vectores, i es pot tornar a prestar com a `Datum`.
- Tipus `interval` de PostgreSQL expressat per tres components — mesos, dies i microsegons — on els mesos i els dies són quantitats temporals calendàriques, no valors numèrics de durada fixa.
- Estructura de fila que emmagatzema 16 valors directament en línia dins d'un `SmallVec`.
- Conté un bufer de columnes d'amplada fixa, un mapa de bits de valors nuls i un `SelVec` per a la selecció de files actives; `SelVec` admet la selecció total i màscares de bits.

### Temps d’espera

- Cinc categories de temps d'espera — sentència, transacció, inactivitat dins d'una transacció, espera de perruixos i inactivitat de sessió. `sqlstate` i `message` corresponen respectivament al SQLSTATE i al text del missatge original de PostgreSQL 19; `is_fatal` serveix per distingir `ERROR` de `FATAL`.
- Límit màxim rígid aplicat a nivell d'organització, base de dades o rol. `strict_multi_org` proporciona el valor per defecte per a l'aïllament multiorganització; `0` indica que no hi ha cap límit a aquest nivell. `validate_child` rebutja les configuracions fill més permeses que la configuració pare; `validate_explicit_set` rebutja els valors fora de rang així com els `0` establerts explícitament quan el valor pare no és zero (utilitzeu `RESET` si voleu heretar); `clamp_to` ajusta les configuracions existents en temps d'execució perquè es conformin al límit del pare.
- Valor de temps d'espera sol·licitat per la sessió; `0` indica que no s'ha sol·licitat i que no es pot eludir cap límit no nul.
- `resolve` tria el valor no nul més petit entre els quatre nivells — sol·licitud de sessió, organització, base de dades i rol; `lock_ttl_cap_ms` només el determinen els tres últims nivells, sense cap límit global a nivell de procés.
- `resolve_conn_limit`: tria el límit efectiu més petit de connexions entre els nivells d'organització, base de dades i rol; `0` o un valor negatiu indiquen que no hi ha cap límit a aquest nivell o que s'hereta del nivell superior. Si cap dels tres nivells estableix un límit, es retorna `0`.
- Conté tres conjunts de terminis `Instant` — per a sentències, transaccions i perruixos — i ofereix `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`. En cas d'empat, el temps d'espera dels perruixos té prioritat; el de les transaccions es desencadena primer, perquè el seu nivell és `FATAL`.

### Errors i utilitats

- Error classificat. `sqlstate` correspon al SQLSTATE de PostgreSQL, `is_retryable` marca els conflictes que es poden tornar a intentar, i `to_pg_diag` el converteix en informació de diagn
- Mapeja els camps `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de `ErrorResponse` de PostgreSQL v3; proporciona constructors de `with_detail`, `with_hint`, `with_position`, `with_object` i per a escenaris d'error habituals.
- `pg_err`: 269 constants SQLSTATE i 3.603 plantilles de missatges d'error generades per `tool/pgErrSync.js` a partir de PostgreSQL 19; `lookup_errmsg_sqlstate` fa coincidir fragments literals del missatge i retorna el SQLSTATE.
- `Result<T>`: Un alias de resultat que sempre utilitza `Error`.
- `crc32`, `now_us`: Enregistren la suma de comprovació i un rellotge de granularitat gruixuda amb precisió de microsegons.
