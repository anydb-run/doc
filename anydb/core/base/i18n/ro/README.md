# anydb_base

Tipurile de bază comune tuturor straturilor anydb: identificatori de organizație și obiecte, biți de permisiuni, intervale de chei, marcaje temporale de versiune, tipuri numerice PostgreSQL, `Datum` fără copiere, micro-loturi pe coloane și erori unificate.

Acest modul depinde doar de `anydb_int` și nu implică nicio operațiune I/O. Modulele superioare îl folosesc pentru a descrie izolarea organizațională, limitele spațiului de chei, tipurile de transmisie în rețea și semantica de eșec.

`OwnedDatum`, `SqlDecimal` și tipurile de marcaj temporal sunt utilizate concurent de motorul SQL, codificarea de rânduri din `core/tuple` și calea de decodare din `kv/tikv`. Prin urmare, dependențele legate de zecimale de înaltă precizie și de timp rămân partajate la nivel de crate, fără a fi separate în funcționalități diferite pe dialecte SQL.

## Măsurarea consumului de CPU la cerere

`cpu::CpuMeter` citește ceasul CPU al firului de execuție la începutul și la sfârșitul rulării unei sarcini asincrone. Timpul petrecut în așteptare pentru rețea sau pentru blocări nu este contabilizat. Limita de timp CPU pentru o singură rulare a grupului implicit al serviciului găzduit este de 1 secundă.

`UsageSlice` este o înregistrare fixă de 128 de octeți predată de nucleul de lucru colectorului. `user_id` este identificatorul stabil al utilizatorului bazei de date la autentificare; zero indică lipsa unei atribuiri. `cpu_ns` păstrează nanosecundele CPU ale firului, care sunt apoi agregate pe utilizator și convertite. Rolurile autentificate și contoarele de diagnosticare în microsecunde nu sunt incluse în calcul.

## Exemplu de utilizare

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizația 0 este rezervată pentru directoarele de sistem; organizațiile de business trebuie să aibă o valoare nenulă.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Interval închis la stânga și deschis la dreapta [prefix, strinc(prefix)); un prefix format integral din 0xFF poate fi extins până la sfârșitul spațiului de chei.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tipurile numerice PostgreSQL suportă NaN, precum și infinit pozitiv și negativ.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-loturile pe coloane stochează coloane de lățime fixă și folosesc un bitmap separat pentru a înregistra valorile nule.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfață

### Identitate și permisiuni

- `OrgId`: identificator de organizație de tip `u64`; `SYS` corespunde valorii 0 și este rezervat pentru directoarele de sistem. `check_user` va respinge organizația de sistem.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：identificatori pentru spații de nume de patru niveluri și obiecte de catalog.
- `RoleScope`: domeniul de administrare al unui rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Această definiție este unică în întreaga bază de cod; oferă metodele `to_u8` / `from_u8` pentru codificarea și decodificarea metadatelor.
- `StorageEpoch`: generația de stocare. `advance` este folosit pentru a implementa trunchierea în O(1) și pentru a izola sarcinile expirate.
- `PrivFlag`: biți de permisiuni corespunzători `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` și `MAINTAIN`, care suportă operații pe biți și combinația `ALL`.

### Stratificarea stocării

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; calea activă folosește implicit `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: politica de stratificare și scriere pentru `Copy`; `HOT_ONLY` este valoarea implicită fără costuri suplimentare; `is_hot_only` și `allows_write` sunt `const fn`; atât `Cold`, cât și `ReadOnly` resping scrierile.

### Intervale de chei

- `KeyBound`: trei tipuri de capete — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval semideschis `[begin, end)`; oferă `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` și `fingerprint`.
- `strinc`: succesorul direct al unui prefix; pentru un prefix vid sau pentru un prefix format integral din `0xFF` returnează `None`.

### Versiune și spațiu de chei

- `Tso`: un generator de marcaje temporale monotone crescătoare de 64 de biți alocat de TiKV PD (46 de biți superiori pentru milisecunde fizice + 18 biți inferiori pentru contor logic); oferă `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID de 24 de biți pentru spațiul de chei al clusterului, validat pentru TiKV API v2 (limita superioară este `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnează 4 octeți `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returnează limita superioară exclusivă, iar pentru ultimul spațiu de chei returnează `[b'y']` pentru a respecta regula TiKV conform căreia `end_key` nu poate fi vid.
- `KeyPrefix`: prefix fizic de cheie stocat inline pe stivă (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); oferă `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` și `range`.
- `RootScope`: domeniu de izolare la nivel de cluster TiKV, care include `Default` (`"anydb"`), `Named` (construit prin `named`; se verifică să fie nenul și să nu conțină `'/'`) și `Id(KeyspaceId)`.

### Tipuri numerice și de date

- `PgNumeric`: numere zecimale finite, precum și `NaN`, `Infinity` și `-Infinity`; ordonarea respectă PostgreSQL; suportă parsarea, formatarea și rotunjirea semi-departată de zero.
- `SqlType`: tipuri încorporate PostgreSQL 19, tipuri nesignate și tipuri extinse largi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), precum și `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` din MariaDB și Oracle; `oid` / `from_oid` permit conversia bidirecțională, iar tipurile extinse includ și mapări OID pentru tablouri directe și inverse.
- `OidMap`: OID-uri native PostgreSQL și intervalul fix de extensie `EXT_BASE`.

### Model de date

- `Datum<'a>`: realizează decodare fără copiere prin împrumutarea de text, șiruri de biți și valori; include, de asemenea, `Date` (numărul de zile de la epoca Unix), `Time` / `TimeTz` (microsecunde), `Interval`, `Vector`, `Oid` și `Jsonb`.
- `OwnedDatum`: deține text, șiruri de biți și vectori; poate fi reîmprumutat ca `Datum`.
- Tipul `interval` din PostgreSQL, reprezentat prin trei componente — luni, zile și microsecunde — în care lunile și zilele sunt mărimi de timp bazate pe calendar, nu valori numerice cu durată fixă.
- Structură de rând care include direct, într-un `SmallVec`, 16 valori.
- Conține un buffer pentru coloane de lățime fixă, o bitmapă pentru valori nule și un `SelVec` pentru selecția rândurilor active; `SelVec` suportă selecția tuturor și măști de biți.

### Timeout

- Cinci categorii de timeout — instrucțiune, tranzacție, inactivitate în tranzacție, așteptare de blocare și inactivitate a sesiunii. `sqlstate` și `message` corespund SQLSTATE-ului și textului mesajului original din PostgreSQL 19; `is_fatal` distinge între `ERROR` și `FATAL`.
- Limită superioară obligatorie impusă la nivel de organizație, bază de date sau rol. `strict_multi_org` oferă o valoare implicită pentru izolarea multi-organizațională; `0` indică faptul că nivelul respectiv nu are nicio limită. `validate_child` respinge setările copilului mai permisive decât cele ale părintelui; `validate_explicit_set` respinge valorile din afara intervalului, precum și valoarea `0` setată explicit atunci când părintele are o valoare nenulă (pentru moștenire, utilizați `RESET`); `clamp_to` restrânge la rulare setările existente pentru a le conforma limitei superioare a părintelui.
- Valoarea de timeout solicitată de sesiune; `0` indică faptul că nu a fost solicitată nicio valoare și că nicio limită superioară nenulă nu poate fi ocolită.
- `resolve` alege cea mai mică valoare nenulă dintre cele patru niveluri — solicitarea sesiunii, organizația, baza de date și rolul; `lock_ttl_cap_ms` este determinat doar de ultimele trei niveluri și nu are o limită superioară globală la nivel de proces.
- `resolve_conn_limit`: alege cea mai mică limită superioară validă a numărului de conexiuni dintre nivelurile organizație, bază de date și rol; `0` sau o valoare negativă indică faptul că nivelul respectiv nu are nicio limită sau moștenește de la nivelul superior. Dacă niciunul dintre cele trei niveluri nu are o limită setată, se returnează `0`.
- Conține trei seturi de termene limită de tip `Instant` — pentru instrucțiuni, tranzacții și blocări — și oferă `effective_deadline`, `remaining_ms`, `remaining_dur` și `expired_kind`. În caz de suprapunere, timeout-ul blocării are prioritate; timeout-ul tranzacției se declanșează primul, deoarece nivelul său este `FATAL`.

### Erori și utilitare

- Eroare clasificată. `sqlstate` corespunde SQLSTATE-ului din PostgreSQL, `is_retryable` marchează conflictele care pot fi reîncercate, iar `to_pg_diag` le transformă în informații de diagnostic pentru transmisia prin rețea.
- Mapează câmpurile `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` din `ErrorResponse` v3 al PostgreSQL; oferă `with_detail`, `with_hint`, `with_position`, `with_object` și constructori pentru scenarii comune de eroare.
- `pg_err`: 269 de constante SQLSTATE și 3.603 șabloane de mesaje de eroare generate de `tool/pgErrSync.js` din PostgreSQL 19; `lookup_errmsg_sqlstate` potrivește mesaje prin fragmente literale și returnează SQLSTATE-ul corespunzător.
- `Result<T>`: un alias pentru rezultat care utilizează întotdeauna `Error`.
- `crc32`, `now_us`: înregistrează o sumă de verificare și un ceas de granularitate
