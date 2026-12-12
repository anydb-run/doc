# anydb_base

anydb катламнары арасында уртак нигез типлары: тенант һәм объект идентификаторлары, хак битләре, ачкыч аралыклары, версия тамгалары, PostgreSQL саннары, нуль-копия `Datum`, колонкалы микропакетлар һәм бердөрес хаталар.

Ул бары тик `anydb_int`-ка гына тәкъәлләнгән, IO эшләми. Югары катламнар аша тенант аерылуын, ачкыч киңлеге чикләрен, эшләүче типларны һәм китеп калу мәгънәләрен тасвирлыйлар.

`OwnedDatum`, `SqlDecimal` һәм тугъан-вакыт типлары бер үк вакытта SQL движогы, `core/tuple` юл кодлавы һәм `kv/tikv` декодлау юллары тарафыннан кулланыла, шуңа югары тугрылыклы унарлы һәм вакыт бәйлелекләре crate дәрәҗәсендә уртак итеп тотыла, SQL диалектлары буенча аерылмый.

## Куллану

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0-нче тенант систем каталогына сакланган, эшчән тенантлар нульдән аерылырга тиеш.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Ярым ачык аралык [prefix, strinc(prefix)); тулы 0xFF алды ачкыч киңлегенең ахырына сузыла.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric NaN һәм уңай/тискәре чиксезлеккәләрне хуплый.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Колонкалы микропакет билгеле киңлектәге колонкаларны саклый һәм аерым битмапа аша буш кыйммәтләрне теркәли.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Интерфейс

### Билгеләр һәм хаклар

- `TenantId`: `u64` тенант идентификаторы, `SYS` 0 булып систем каталогына сакланган; `check_user` систем тенантын кире төшәрә.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: дүрт урынлы атлау киңлеге һәм каталог объект идентификаторлары (`ScopeId` Mode A уртак шаблон алды аерылуы өчен кулланыла, `ColId` шул ук вакытта Fory Tag ID булып тора).
- `RoleScope`: роль администрация киңлеге, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, бөтен репозиторийдә бердәнбер билгеләмә, `to_u8` / `from_u8` метамәгълүмат кодлау/декодлау өчен.
- `StorageEpoch`: саклау буыны, `advance` O(1) кисү һәм иске эшләүчеләрне аеру өчен.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` хак битләре, бит операцияләрен һәм `ALL` берләшмәсен хуплый.

### Саклау катламнары

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, ылыгу юлы башта `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` катлам һәм язды кагыйдәсе, `HOT_ONLY` нуль чыгым булган баштагы кыйммәт, `is_hot_only` һәм `allows_write` `const fn` булып тора; `Cold` яки `ReadOnly` яздыны кире төшәрә.

### Ачкыч аралыклары

- `KeyBound`: `Unbounded`, `Included`, `Excluded` өч оч.
- `KeyRange`: ярым ачык аралык `[begin, end)`, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` һәм `fingerprint` тәкъдим итә.
- `strinc`: алдының якын иячесе; буш алды яки тулы `0xFF` алды `None` кайтарачак.

### Версия һәм ачкыч киңлеге

- `Tso`: TiKV PD бүленгән 64 битле monotonic Timestamp Oracle (югары 46 бит физик миллисекунд + асты 18 бит логик санлагыч), `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` тәкъдим итә.
- `KeyspaceId`: TiKV API v2 24-битле кластер keyspace ID (чик `MAX_KEYSPACE_ID = 0x00FF_FFFF`) тикшерү, `api_v2_prefix` 4 байт `[b'x', b2, b1, b0]` чыгара; `api_v2_upper_bound` мөстәкыйль югары чик бирә, соңгы keyspace TiKV буш булмаган `end_key` кагыйдәсенә туры китерү өчен `[b'y']` кайтарачак.
- `KeyPrefix`: эчке калку саклау физик ачкыч алдысы (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` һәм `range` тәкъдим итә.
- `RootScope`: TiKV кластер дәрәҗәсендәге тамыр аерылу өлкәсе, `Default` (`"anydb"`), `Named` (`named` төзү һәм буш булмавын һәм `'/'` юклыгын тикшерү) һәм `Id(KeyspaceId)` кочерә.

### Саннар һәм типлар

- `PgNumeric`: чикле унарлы саннарга `NaN`, `Infinity`, `-Infinity` өстәлгән, тәртипләү PostgreSQL-га буйсына; парсинг, форматлау һәм нульдән ярты алыс якынлаштыруны хуплый.
- `SqlType`: PostgreSQL 19 төп типлары, тамгасыз һәм югары киңлекле киңәйтелгән типлар (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), шулай ук MariaDB һәм Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` ике яклы бәйләнеш, киңәйтелгән типлар массив OID-ның уңай һәм кире бәйләнешен дә тәкъдим итә.
- `OidMap`: PostgreSQL төп OID һәм даими киңәйтү аралыгы `EXT_BASE`.

### Мәгълүмат моделе

- `Datum<'a>`: алынган текст, байт цепочкасы һәм саннар, нуль-копия декодлау; шулай ук `Date` (Unix эра көннәре), `Time` / `TimeTz` (микросекунд), `Interval`, `Vector`, `Oid` һәм `Jsonb`.
- `OwnedDatum`: текст, байт цепочкасы һәм векторны үзенеке итеп тоту, `Datum` итеп яңадан бирелә ала.
- `PgInterval`: PostgreSQL `interval` ае, көн һәм микросекунд өч бүлекле аңлатмасы, ай һәм көн календарь зурлыклары, даими вакыт түгел.
- `RowSlice<'a>`: `SmallVec` эчендә 16 кыйммәтне эчтә керткән юл.
- `BatchChunk`: билгеле киңлекле баганалар буферы, буш кыйммәтләр битмагы һәм `SelVec` актив юллар сайлавы; `SelVec` тулы сайлау һәм бит-масканы яхшылау.

### Чик вакыт

- `TimeoutKind`: сыя, транзакция, транзакция эчендә көтү, килештерү көтүе һәм сессия көтүе — биш төрле чик вакыт; `sqlstate` һәм `message` PostgreSQL 19 SQLSTATE һәм бәйге мәтәннәренә туры килә, `is_fatal` `ERROR` белән `FATAL` аермасын күрсәтә.
- `TimeoutCeiling`: тенант, маглюмат базасы яки роль дәрәҗәсеннән теләсә кайсы катламда куелган каты чик; `strict_multi_tenant` күп-тенант аеруы өчен юллык кыйммәт бирә; `0` димәк бу катламда чик юк. `validate_child` ата катламнан киңрәк булган бала катлам конфигурацияләрен кире кага, `validate_explicit_set` ата катлам нульдән аерма булганда чиктан тышка чыккан кыйммәтләрне һәм ачык `0`ны кире кага (`RESET` аша мирас алуны куллануга күчерелә), `clamp_to` эшләү вакытында ата катлам буенча булган конфигурацияләрне кысып җыя.
- `TimeoutCfg`: сессия таләп иткән чик вакыт кыйммәте; `0` димәк таләп ителмәгән, теләсә кайсы нульдән аерма чик артып китә алмый.
- `EffectiveTimeout`: `resolve` сессия таләбе белән тенант, маглюмат базасы, роль дүрт катламнан иң кечкенә нульдән аерма кыйммәтне ала; `lock_ttl_cap_ms` соңгы өч катлам белән генә билгеләнә, процесс дәрәҗәсендә глобаль чик юк.
- `resolve_conn_limit`: тенант, маглюмат базасы, роль өч катламыннан иң кечкенә эффектив тоташу чиге алына; `0` һәм тискәре саннар димәк, бу катламда чик юк яки мирас, өч катлам да чик кушканда `0` кайтарыла.
- `TimeoutBudget`: сыя, транзакция һәм килештерү өч төркеме `Instant` чик вакытлары; `effective_deadline`, `remaining_ms`, `remaining_dur` һәм `expired_kind` бирелә; тиңлек булганда килештерү өстенлек ала, транзакция чик вакыты `FATAL` өстенлеге белән хәбәр ителә.

### Хаталар һәм кораллар

- `Error`: төрләнгән хата; `sqlstate` PostgreSQL SQLSTATE-га туры китерелә, `is_retryable` кабатланырга мөмкин булган конфликтны билгели, `to_pg_diag` сызыктагы диагностикага әйләндерә.
- `PgDiag`: PostgreSQL v3 `ErrorResponse` кырларын туры китерә — `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; `with_detail`, `with_hint`, `with_position`, `with_object` һәм еш саналган хата конструкторлары бирелә.
- `pg_err`: `tool/pgErrSync.js` аша PostgreSQL 19 дан 269 SQLSTATE константасы һәм 3603 хата шаблоны җыелган; `lookup_errmsg_sqlstate` литерал өлеше буенча хата хәбәрен табып SQLSTATE кайтара.
- `Result<T>`: `Error` белән ныклык нәтиҗә алиасы.
- `crc32`, `now_us`: журнал тикшерү һәм микросекунд дәрәҗәсендәге түбән төгәллекле сәгать.
