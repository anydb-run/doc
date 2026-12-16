# anydb_base

Основни типови који се деле у свим слојевима anydb-а: идентификатори организација и објеката, битови привилегија, распони кључева, временске ознаке верзија, PostgreSQL нумерички типови, `Datum` без копирања, колонарни микробачкови и унификоване грешке.

Зависи само од `anydb_int` и не врши никакав улаз/излаз. Горњи слојеви га користе за описивање изолације организација, граница простора кључева, типова на жици и семантике неуспеха.

`OwnedDatum`, `SqlDecimal` и типови временских ознака истовремено се користе у SQL енџину, кодирању редова у `core/tuple` и путањи декодирања `kv/tikv`. Стога зависности за децимале високе прецизности и време остају заједничке на нивоу crate-а и не раздвајају се у функције по SQL дијалектима.

## Употреба

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Организација 0 је резервисана за системски каталог; пословне организације морају бити различите од нуле.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Полуотворени интервал [prefix, strinc(prefix)); префикс састављен искључиво од 0xFF протеже се до краја простора кључева.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL нумерички типови подржавају NaN и позитивну/негативну бесконачност.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Колонарни микробачкови чувају колоне фиксне ширине и користе засебан битмап за евидентирање null вредности.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Интерфејс

### Идентитет и привилегије

- `OrgId`: идентификатор организације типа `u64`; `SYS` је 0 и резервисан је за системски каталог. `check_user` одбацује системску организацију.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: идентификатори објеката из простора имена и каталога на четири нивоа (`ScopeId` обезбеђује водећу изолацију за заједничке шаблоне у режиму A; `ColId` такође служи као Fory Tag ID).
- `RoleScope`: административни домет улоге — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. То је једина дефиниција у целом репозиторијуму; `to_u8` / `from_u8` обезбеђују кодирање и декодирање метатапа.
- `StorageEpoch`: генерација складишта. `advance` се користи за O(1) скраћивање и за изолацију застарелих задатака.
- `PrivFlag`: битови привилегија за `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` и `MAINTAIN`, уз подршку за битовске операције и комбинацију `ALL`.

### Слагање складишних слојева

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; topla putanja podrazumevano iznosi `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: slojevanje i politika pisanja za `Copy`; `HOT_ONLY` je podrazumevana vrednost bez opterećenja; `is_hot_only` i `allows_write` su `const fn`; `Cold` i `ReadOnly` oba odbijaju pisanje.

### Opsezi ključeva

- `KeyBound`: tri vrste krajnjih tačaka — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: poluotvoren interval `[begin, end)`; pruža `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: neposredni sledbenik prefiksa; vraća `None` za prazan prefiks ili prefiks sastavljen isključivo od `0xFF`.

### Verzija i prostor ključeva

- `Tso`: 64-bitni monotoni Oracle vremenskih oznaka koji dodeljuje TiKV PD (46 visokorednih bitova fizičke milisekunde + 18 niskorednih bitova logičkog brojača); pruža `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validira 24-bitni ID prostora ključeva klastera za TiKV API v2 (gornja granica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` ispisuje 4 bajta `[b'x', b2, b1, b0]`; `api_v2_upper_bound` daje isključivu gornju granicu, vraćajući `[b'y']` za poslednji prostor ključeva radi usklađenosti sa TiKV-ovim pravilom o nepraznom `end_key`.
- `KeyPrefix`: prefiks fizičkog ključa u inline steku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pruža `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: koreniti izolacioni opseg na nivou TiKV klastera, koji obuhvata `Default` (`"anydb"`), `Named` (konstruisan putem `named`; validira se da nije prazan i da ne sadrži `'/'`) i `Id(KeyspaceId)`.

### Numerika i tipi

- `PgNumeric`: konačni decimalni brojevi, kao i `NaN`, `Infinity`, `-Infinity`; uređenje prati PostgreSQL; podržava parsiranje, formatiranje i zaokruživanje po pravilu „napolje od nule".
- `SqlType`: ugrađeni tipovi PostgreSQL 19, neoznačeni i prošireni tipovi šireg opsega (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kao i MariaDB-ovi i Oracle-ovi `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` omogućavaju obostrano preslikavanje, a prošireni tipovi takođe nose unapred i unazad preslikavanja array-OID-ova.
- `OidMap`: izvorni PostgreSQL OID i fiksni raspon ekstenzija `EXT_BASE`.

### Model podataka

- `Datum<'a>`: pozajmljuje tekst, nizove bajtova i numeričke vrednosti radi dekodiranja bez kopiranja; takođe obuhvata `Date` (dani od Unix epohe), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: poseduje tekst, nizove bajtova i vektore, a može se ponovo pozajmiti kao `Datum`.
- `PgInterval`: Тросоставни приказ PostgreSQL `interval` типа у месецима, данима и микросекундама, при чему су месеци и дани календарске величине, а не фиксна трајања.
- `RowSlice<'a>`: Ред који уграђује 16 вредности у `SmallVec`.
- `BatchChunk`: Бафер колоне фиксне ширине, битмап нултих вредности и `SelVec` за избор активних редова; `SelVec` подржава избор свих редова и маск-битове.

### Време чекања

- `TimeoutKind`: Пет категорија времена чекања — изјава, трансакција, неактивност у оквиру трансакције, чекање на закључавање и неактивност сесије. `sqlstate` и `message` одговарају SQLSTATE-у и изворном тексту поруке у PostgreSQL 19; `is_fatal` разликује `ERROR` од `FATAL`.
- `TimeoutCeiling`: Строга горња граница постављена на нивоу организације, базе података или улоге. `strict_multi_org` зада подразумевану вредност за изолацију више организација; `0` значи да на том нивоу нема ограничења. `validate_child` одбацује подешавање на нивоу детета које је мање строго од матичног нивоа; `validate_explicit_set` одбацује и вредности ван домета и експлицитно `0` када матични ниво има вредност различиту од нуле (уместо тога користити `RESET` за наслеђивање); `clamp_to` током рада појачава постојећа подешавања тако да одговарају горњој граници матичног нивоа.
- `TimeoutCfg`: Вредност времена чекања коју је затражила сесија; `0` значи да захтев није постављен и да не може заобићи ниједну непусту горњу границу.
- `EffectiveTimeout`: `resolve` бира најмању непусту вредност међу четири нивоа: захтев сесије, организација, база података и улога; `lock_ttl_cap_ms` одређују искључиво последња три нивоа, без глобалне горње границе на нивоу процеса.
- `resolve_conn_limit`: Бира најмању ефективну горњу границу за број веза међу нивоима организације, базе података и улоге; `0` или негативна вредност значи да на том нивоу нема ограничења или да се оно наслеђује. Ако ниједан од три нивоа не зада границу, враћа се `0`.
- `TimeoutBudget`: Три скупа временских ознака `Instant` за истека рока за изјаве, трансакције и закључавања, који излажу `effective_deadline`, `remaining_ms`, `remaining_dur` и `expired_kind`. У случају изједначености, време чекања на закључавање има предност; времена чекања трансакција пријављују се прва јер су `FATAL`.

### Грешке и помоћне функције

- `Error`: Грешке категоризоване по врсти. `sqlstate` одговара PostgreSQL SQLSTATE-у, `is_retryable` означава сукобе које је могуће поново покушати, а `to_pg_diag` претвара грешку у дијагностички запис за пренос преко мреже.
- `PgDiag`: Пресликава поља `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` из PostgreSQL v3 `ErrorResponse`; пружа `with_detail`, `with_hint`, `with_position`, `with_object` и конструкторе за уобичајене случајеве грешака.
- `pg_err`: 269 SQLSTATE константи и 3,603 шаблона порука о грешкама генерисаних из PostgreSQL 19 помоћу `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` поклапа поруке по буквалним фрагментима и враћа SQLSTATE.
- `Result<T>`: Алијас резултата који увек користи `Error`.
- `crc32`, `now_us`: Записују контролне збире и сат грубе резолуције од микросекунди.
