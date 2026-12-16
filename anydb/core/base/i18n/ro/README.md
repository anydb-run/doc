# anydb_base

Tipuri fundamentale partajate între toate straturile anydb: identificatori de org și de obiecte, biți de privilegii, intervale de chei, marcaje de versiune, tipuri numerice PostgreSQL, `Datum` fără copiere, micro-loturi coloanare și erori unificate.

Depinde doar de `anydb_int` și nu efectuează nicio operațiune de intrare/ieșire. Straturile superioare îl folosesc pentru a descrie izolarea org, limitele spațiului de chei, tipurile de rețea și semantica erorilor.

`OwnedDatum`, `SqlDecimal` și tipurile de marcaj temporal sunt utilizate simultan de motorul SQL, codificarea rândurilor din `core/tuple` și calea de decodare `kv/tikv`. Prin urmare, dependențele pentru zecimale de înaltă precizie și tipuri de timp rămân partajate la nivel de crate și nu sunt separate pe trăsături pentru fiecare dialect SQL.

## Utilizare

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 este rezervat pentru catalogul de sistem; org-urile de business trebuie să fie nenule.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Interval semi-deschis [prefix, strinc(prefix)); un prefix format integral din 0xFF se extinde până la sfârșitul spațiului de chei.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tipul numeric PostgreSQL suportă NaN și infinit pozitiv/negativ.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-loturile coloanare stochează coloane de lățime fixă și folosesc o hartă de biți separată pentru a înregistra valorile nule.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfață

### Identitate și privilegii

- `OrgId`: un identificator de org de tip `u64`; `SYS` este 0 și rezervat pentru catalogul de sistem. `check_user` respinge org-ul de sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificatori de obiecte din catalog și spații de nume pe patru niveluri (`ScopeId` asigură izolarea inițială pentru șabloanele partajate din Modul A; `ColId` servește și ca ID de etichetă Fory).
- `RoleScope`: amploarea administrativă a unui rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Este definită o singură dată în întregul depozit; `to_u8` / `from_u8` sunt furnizate pentru codificarea și decodarea metadatelor.
- `StorageEpoch`: generația de stocare. `advance` este folosit pentru trunchiere în timp O(1) și pentru a izola sarcinile învechite.
- `PrivFlag`: biți de privilegii pentru `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` și `MAINTAIN`, cu suport pentru operații pe biți și combinația `ALL`.

### Stratificarea stocării

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; calea „hot” folosește implicit `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: stratificare și politică de scriere pentru `Copy`; `HOT_ONLY` este valoarea implicită fără suprasarcină; `is_hot_only` și `allows_write` sunt `const fn`; atât `Cold`, cât și `ReadOnly` resping scrierile.

### Intervale de chei

- `KeyBound`: trei tipuri de capete — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval semi-deschis `[begin, end)`; oferă `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` și `fingerprint`.
- `strinc`: succesorul imediat al unui prefix; returnează `None` pentru un prefix gol sau un prefix format integral din `0xFF`.

### Versiune și spațiu de chei

- `Tso`: un Timestamp Oracle monoton de 64 de biți, alocat de TiKV PD (46 de biți superiori pentru milisecunde fizice + 18 biți inferiori pentru contor logic); oferă `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validează ID-ul de 24 de biți al spațiului de chei al clusterului pentru TiKV API v2 (limita superioară este `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnează 4 octeți `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returnează limita superioară exclusivă, returnând `[b'y']` pentru ultimul spațiu de chei care respectă regula TiKV privind `end_key` nenul.
- `KeyPrefix`: prefix de cheie fizică stocat într-o stivă inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); oferă `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` și `range`.
- `RootScope`: domeniu de izolare la nivel de cluster TiKV, care include `Default` (`"anydb"`), `Named` (creat prin `named`; validat ca fiind nenul și fără `'/'`) și `Id(KeyspaceId)`.

### Tipuri numerice și de date

- `PgNumeric`: zecimale finite, plus `NaN`, `Infinity`, `-Infinity`; ordonarea urmează PostgreSQL; suportă parsarea, formatarea și rotunjirea la jumătate, departe de zero.
- `SqlType`: tipuri încorporate PostgreSQL 19, tipuri extinse nesignate și late (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` din MariaDB și Oracle; `oid` / `from_oid` sunt bidirecționale, iar tipurile extinse includ și mapări înainte/înapoi ale OID-urilor de tablou.
- `OidMap`: OID-uri native PostgreSQL și intervalul fix de extensii `EXT_BASE`.

### Model de date

- `Datum<'a>`: împrumută text, șiruri de octeți și valori numerice pentru decodare fără copiere; include, de asemenea, `Date` (zile de la epoca Unix), `Time` / `TimeTz` (microsecunde), `Interval`, `Vector`, `Oid` și `Jsonb`.
- `OwnedDatum`: deține text, șiruri de octeți și vectori și poate fi reîmprumutat ca `Datum`.
- Reprezentare în trei componente a tipului `interval` din PostgreSQL, exprimată în luni, zile și microsecunde, unde lunile și zilele sunt cantități bazate pe calendar, nu durate fixe.
- Un rând care încorporează 16 valori într-un `SmallVec`.
- Un buffer de coloană cu lățime fixă, o bitmapă pentru valori nule și un `SelVec` pentru selectarea rândurilor active; `SelVec` permite selectarea tuturor elementelor și operarea cu măști de biți.

### Timeout

- Cinci categorii de timeout-uri: instrucțiune, tranzacție, inactivitate în tranzacție, așteptare blocare și inactivitate sesiune. `sqlstate` și `message` corespund SQLSTATE-ului și textului mesajului original din PostgreSQL 19; `is_fatal` distinge între `ERROR` și `FATAL`.
- O limită maximă impusă la nivel de organizație, bază de date sau rol. `strict_multi_org` stabilește valoarea implicită pentru izolarea multi-organizațională; `0` înseamnă nicio limită la acel nivel. `validate_child` respinge o setare la nivel de sub-organizație care este mai relaxată decât cea a părintelui; `validate_explicit_set` respinge atât valorile în afara intervalului, cât și valoarea explicită `0` atunci când părintele are o valoare nenulă (folosiți `RESET` pentru a moșteni în schimb); `clamp_to` restrânge setările existente în timpul rulării la limita maximă a părintelui.
- Valoarea de timeout solicitată de sesiune; `0` înseamnă că nu a fost solicitată și nu poate depăși nicio limită maximă nenulă.
- `resolve` alege cea mai mică valoare nenulă dintre cele patru niveluri: solicitarea sesiunii, organizația, baza de date și rolul; `lock_ttl_cap_ms` este determinat exclusiv de ultimele trei niveluri, fără nicio limită globală la nivel de proces.
- `resolve_conn_limit`: Selectează cea mai mică limită efectivă de conexiuni dintre nivelurile de organizație, bază de date și rol; `0` sau o valoare negativă înseamnă fără limită sau moștenire la acel nivel. Dacă niciunul dintre cele trei niveluri nu stabilește o limită, se returnează `0`.
- Trei seturi de termene limită de tip `Instant` pentru instrucțiuni, tranzacții și blocări, expunând `effective_deadline`, `remaining_ms`, `remaining_dur` și `expired_kind`. În caz de egalitate, timeout-urile pentru blocări au prioritate; timeout-urile pentru tranzacții sunt raportate primele, deoarece sunt de tip `FATAL`.

### Erori și utilitare

- Erori categorisite. `sqlstate` corespunde SQLSTATE-ului din PostgreSQL, `is_retryable` marchează conflictele care pot fi reîncercate, iar `to_pg_diag` le convertește într-un diagnostic transmis prin rețea.
- Mapare a câmpurilor `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` din `ErrorResponse`-ul PostgreSQL v3; oferă metodele `with_detail`, `with_hint`, `with_position`, `with_object` și constructori pentru cazuri comune de eroare.
- `pg_err`: 269 de constante SQLSTATE și 3.603 de șabloane de mesaje de eroare generate din PostgreSQL 19 de către `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` potrivește mesajele pe baza fragmentelor literale și returnează SQLSTATE-ul.
- `Result<T>`: Un alias pentru tipul de rezultat care utilizează întotdeauna `Error`.
- `crc32`, `now_us`: Sumă de control a înregistrărilor și un ceas cu granularitate grosieră, cu rezoluție la microsecundă.
