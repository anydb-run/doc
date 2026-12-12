# anydb_base

Tipurile de bază comune tuturor straturilor anydb: identificatori de tenant și obiect, biți de permisiune, intervale de chei, marcaje de versiune, valori numerice PostgreSQL, `Datum` fără copiere, micro-loturi pe coloane și erori unificate.

Depinde doar de `anydb_int` și nu efectuează IO. Straturile superioare îl folosesc pentru a descrie izolarea tenantilor, limitele spațiului de chei, tipurile online și semantica de eșec.

`OwnedDatum`, `SqlDecimal` și tipurile de marcaj temporal sunt utilizate simultan de motorul SQL, codificarea de rânduri `core/tuple` și calea de decodare `kv/tikv`; prin urmare, zecimalele de înaltă precizie și dependențele temporale rămân partajate la nivel de crate, fără a separa funcționalitățile în funcție de dialectul SQL.

## Utilizare

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenantul cu ID 0 este rezervat pentru directorul de sistem; tenantii de business trebuie să aibă un ID nenul.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Interval semideschis [prefix, strinc(prefix)); prefixul format integral din 0xFF se extinde până la sfârșitul spațiului de chei.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tipul numeric PostgreSQL suportă NaN, plus infinit și minus infinit.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-loturile pe coloane stochează coloane cu lățime fixă și folosesc un bitmap separat pentru a înregistra valorile nule.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfețe

### Identificatori și permisiuni

- `TenantId`: identificator de tenant de tip `u64`; `SYS` are valoarea 0 și este rezervat pentru directorul de sistem; `check_user` refuză tenantii de sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificatori pentru spații de nume pe patru niveluri și obiecte de director (`ScopeId` este folosit pentru izolarea șablonului partajat în Mode A, iar `ColId` servește și ca Fory Tag ID).
- `RoleScope`: anvergură administrativă a rolului, cu valorile `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; definită unic în întregul depozit, `to_u8` / `from_u8` sunt folosite pentru codificarea și decodarea metadatelor.
- `StorageEpoch`: generație de stocare; `advance` este folosit pentru a trunca și izola sarcinile vechi în timp O(1).
- `PrivFlag`: biți de permisiune `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, care suportă operații pe biți și combinația `ALL`.

### Stratificarea stocării

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; calea de acces rapid folosește implicit `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: politica de stratificare și de scriere pentru `Copy`; `HOT_ONLY` este valoarea implicită fără costuri suplimentare, iar `is_hot_only` și `allows_write` sunt `const fn`; `Cold` sau `ReadOnly` refuză ambele scrierile.

### Intervale de chei

- `KeyBound`: trei tipuri de capete: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval semideschis `[begin, end)`, care oferă `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` și `fingerprint`.
- `strinc`: succesorul imediat al unui prefix; returnează `None` pentru prefixul vid sau pentru prefixul format integral din `0xFF`.

### Versiuni și spațiu de chei

- `Tso`: Timestamp Oracle monoton de 64 de biți alocat de TiKV PD (46 de biți superiori pentru milisecunde fizice + 18 biți inferiori pentru contor logic), care oferă `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validează ID-ul keyspace de 24 de biți al TiKV API v2 (limita superioară este `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnează 4 octeți `[b'x', b2, b1, b0]`; `api_v2_upper_bound` oferă limita superioară exclusivă, iar keyspace-ul final returnează `[b'y']` pentru a corespunde regulii TiKV privind `end_key` nenul.
- `KeyPrefix`: prefixul fizic al cheii stocat în stiva inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), care oferă `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` și `range`.
- `RootScope`: domeniu de izolare la nivel de cluster TiKV, care include `Default` (`"anydb"`), `Named` (construit cu `named` și verificat ca fiind nenul și fără `'/'`) și `Id(KeyspaceId)`.

### Valori numerice și tipuri

- `PgNumeric`: zecimale finite, plus `NaN`, `Infinity` și `-Infinity`; ordonarea respectă PostgreSQL; suportă parsarea, formatarea și rotunjirea semi-departată de zero.
- `SqlType`: tipuri integrate PostgreSQL 19, tipuri extinse nesignate și cu lățime mare (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), precum și `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` din MariaDB și Oracle; `oid` / `from_oid` asigură maparea bidirecțională, iar tipurile extinse oferă, de asemenea, maparea directă și inversă a OID-urilor de tablou.
- `OidMap`: OID-uri native PostgreSQL și intervalul fix de extensii `EXT_BASE`.

### Model de date

- `Datum<'a>`: împrumută text, șiruri de octeți și valori numerice pentru decodare fără copiere; include, de asemenea, `Date` (număr de zile de la epoca Unix), `Time` / `TimeTz` (microsecunde), `Interval`, `Vector`, `Oid` și `Jsonb`.
- `OwnedDatum`: deține text, șiruri de octeți și vectori, putând fi reîmprumutat ca `Datum`.
- `PgInterval`: reprezentare în trei părți a tipului `interval` din PostgreSQL: luni, zile și microsecunde; lunile și zilele sunt unități calendaristice, nu durate fixe.
- `RowSlice<'a>`: o linie care încorporează 16 valori în `SmallVec`.
- `BatchChunk`: buffer pentru coloane cu lățime fixă, bitmap pentru valori nule și `SelVec` pentru selectarea liniilor active; `SelVec` suportă selectarea tuturor și măști de biți.

### Depășire de timp

- `TimeoutKind`: cinci tipuri de depășire de timp: instrucțiuni, tranzacții, inactivitate în tranzacție, așteptare de blocări și inactivitate de sesiune; `sqlstate` și `message` corespund SQLSTATE-ului și textului original din PostgreSQL 19, iar `is_fatal` distinge între `ERROR` și `FATAL`.
- `TimeoutCeiling`: limită superioară strictă aplicată la oricare dintre nivelurile tenant, bază de date sau rol; `strict_multi_tenant` furnizează valoarea implicită pentru izolarea multi-tenant; `0` înseamnă că nivelul respectiv nu are limită. `validate_child` respinge configurațiile subordonate mai permissive decât nivelul părinte, `validate_explicit_set` respinge atât valorile care depășesc limita, cât și valoarea explicită `0` când nivelul părinte este nenul (se folosește `RESET` pentru moștenire), iar `clamp_to` restrânge la rulare configurația existentă conform nivelului părinte.
- `TimeoutCfg`: valorile de depășire de timp solicitate de sesiune; `0` înseamnă că nu s-a solicitat nicio limită și nu poate fi ocolită nicio limită superioară nenulă.
- `EffectiveTimeout`: `resolve` preia cea mai mică valoare nenulă dintre cele patru valori: solicitarea sesiunii, tenant, bază de date și rol; `lock_ttl_cap_ms` este determinat doar de ultimele trei niveluri, neexistând nicio limită globală la nivel de proces.
- `resolve_conn_limit`: preia cea mai mică limită efectivă de conexiuni dintre cele trei niveluri — tenant, bază de date și rol; `0` și valorile negative înseamnă că nivelul respectiv nu are limită sau moștenește valoarea; dacă niciunul dintre cele trei niveluri nu stabilește o limită, se returnează `0`.
- `TimeoutBudget`: trei grupe de termene limită `Instant` pentru instrucțiuni, tranzacții și blocări, oferind `effective_deadline`, `remaining_ms`, `remaining_dur` și `expired_kind`; în caz de egalitate, blocările au prioritate, iar depășirea de timp a tranzacției este raportată prioritar din cauza `FATAL`.

### Erori și instrumente

- `Error`: clasificare a erorilor; `sqlstate` mapează SQLSTATE-ul din PostgreSQL, `is_retryable` marchează conflictele care pot fi reîncercate, iar `to_pg_diag` le transformă în diagnostic on-line.
- `PgDiag`: mapează câmpurile `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` din `ErrorResponse` v3 al PostgreSQL, oferind `with_detail`, `with_hint`, `with_position`, `with_object` și constructori pentru erorile frecvente.
- `pg_err`: 269 de constante SQLSTATE și 3603 șabloane de mesaje de eroare generate de `tool/pgErrSync.js` din PostgreSQL 19; `lookup_errmsg_sqlstate` potrivește fragmentele literale din mesaje și returnează SQLSTATE-ul.
- `Result<T>`: alias pentru rezultate care utilizează întotdeauna `Error`.
- `crc32`, `now_us`: verificare a integrității și ceas de granularitate grosieră la nivel de microsecundă.
