# anydb_store

Řádkové úložiště a transakční směrování v anydb.

Řádková data se kódují formátem TiKV Row Format v2 s kontrolou CRC32; v `values` je bezpopiskové v2 náklad (celá čísla v minimální šířce little-endian, plovoucí čárky v 8bitovém srovnatelném kódování, text i vektory jako syrové bajty), v souladu s TiKV `write_v2_as_datum`; kontrolní bajty se počítají dle specifikace `i64_le`, `u64_le`, `u32_le(len) || raw` v `encode_for_checksum`. Kontrola se přepočítává přímo na syrovém řezu nákladu; částečná projekce sloupců nerozkóduje ani nekopíruje nepožadované sloupce. Při čtení se projekce provádí podle masky sloupců, chybějící sloupce automaticky berou `ColumnMeta::default_val`, a proto `ADD COLUMN DEFAULT <konstanta>` nevyžaduje přepisování stávajících řádků.

V sdílených tabulkách Mode A nese každý klíč pro čtení i zápis příponu `_scope_id`; rozmezí skenování je omezeno na `[0x04 || scope, 0x04 || (scope + 1))`, takže mezi organizacemi nedojde ke křížovému čtení.

Transakční vrstva jednotně řídí tři režimy: pesimistický, optimistický a potokový. Jednotklíčové bodové uzamčení používá `WakeUpModeForceLock`, hromadné uzamčení více klíčů používá `WakeUpModeNormal`. `FOR SHARE` / `FOR KEY SHARE` se mapují na sdílený zámek TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` na exkluzivní zámek; oba podporují `NOWAIT` i `SKIP LOCKED`.

`READ COMMITTED` má ve výchozím stavu zapnuté `RcCheckTs`: konflikty se v rámci `TimeoutBudget` opakovou s omezeným počtem pokusů; stránkované skenování při obnovení časového značka znovu zahajuje celé skenování, čímž se předejde tomu, aby stejný dotaz na různých stránkách viděl odlišné snímky.

`SAVEPOINT` v lokální vrstvě podle hloubky ukládá zápisy, `NOTIFY` a sílu zámku každého klíče; zpětný návrat podtransakce uvolňuje pouze řádkové zámkové newly přidané v této vrstvě. Když tato vrstva ztratí sdílený zámek z vnější vrstvy na exkluzivní, zpětný návrat ho vrátí zpět na sdílený zámek; vnější zámek zůstává nedotčen. Zámky k uvolnění se odstraňují duplikáty pomocí množinové množiny (hash set), náklady zpětného návratu jsou úměrné počtu zámků v této vrstvě.

`SERIALIZABLE` prověřuje pomocí `Mutation::Lock` na klíčích bodového čtení a ověřovacím řádkem verze `SYS_SSI_EPOCH` na úrovni tabulky; při commitu zamítne konkurentní psací šikmu a vrátí `40001`. Zámky čtené množiny i předzapis epochového řádku nesou `DoConstraintCheck`, čímž se zabrání tomu, aby TiKV 9 přeskočil kontrolu verzního konfliktu. Při přímém volání `SqlTxn::scan*` se epocha registruje podle předpony rozmezí: bezznaménkové primární klíče nebo sdílené rukojeti primárního klíče a rozsahy Mode A jsou na bajtové úrovni nerozeznatelné, proto se zároveň registrují dvě epochy – bez rozsahu i kandidátská – aby se předešlo vynechání tabulkového fantómu při skenování Mode B. Epocha téže tabulky či rozsahu se přečte pouze jednou.

## Použití

Následující příklady aktivují funkci `mock` a přímo řídí intra-procesní simulační klastr:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Zápisy zůstávají v lokální vrstvě; do TiKV vstupují až při commitu.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Rozhraní

### Řádkové úložiště

- `TableStore::new`: naváže popis tabulky a sloupce primárního klíče, ověří fyzické číslo tabulky a rozsah Mode A.
- `TableStore::row_key`, `row_range`: řádkový klíč a rozmezí s rozsahem.
- `TableStore::get`, `batch_get`, `scan`: čtení podle masky sloupců, chybějící sloupce se doplní výchozími hodnotami z katalogu; `batch_get` nejprve vyhledá v transakční vrstvě, zbývající klíče se sloučí do jedné hromadné čtení snímku, určené pro `BatchPointGet` a zpětný přehled tabulky v `IndexLookUp`.
- `TableStore::scan_index`: skenování sekundárního indexu; v režimu `SERIALIZABLE` se zároveň registruje verze tabulkového predikátu. Koncové body rozmezí klíčů `Included` / `Excluded` se přebíjejí na půlootevřené hranice skenování.
- `TableStore::put_row`, `insert`, `update`, `delete`: zápis a údržba sekundárního indexu; `put_row` index neudržuje; při odmítnutí zápisu `tier_policy` se vrací `Error::ReadOnlyTier` (`25006`). `insert` k hlavnímu řádkovému klíči i k nedegradovaným klíčům unikátního indexu s `NULL` připojuje `Assertion::NotExist`; duplicitní vložení zamítá predikát. Odstranění a aktualizace opakují již načtenou syrovou délku řádku; odstranění dekóduje pouze klíč a sloupce nutné pro predikát; odstranění v pokryvovém indexu klíč tvoří pouze pomocí `IndexSpec::key_of`, takže sloupce `INCLUDE` nemusí vstoupit do projekce odstranění.
- `TableStore::prepare_backfill`: pro online vytváření indexu generuje opakovatelnou indexovou specifikaci, kterou DDL backfill využívá pořídkově.
- `encode_row`, `decode_row`: kódování a dekódování Row v2; náklad je bez popisků, `decode_row` dle specifikace TiKV přepočítá CRC32 na syrovém nákladu.

### Transakce

- `SqlTxn::begin_mock`, `begin_tikv`: vytvoření transakce, `SqlTxnCfg` určuje úroveň izolace, režim konkurence, `txn_source` a rozpočet časového limitu. `begin_mock` se kompiluje pouze při aktivaci funkce `mock`; produkční sestavení výchoze neobsahuje intra-procesní simulační klastr.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: bodové čtení nejprve vyhledá v lokální vrstvě, pak čte snímek TiKV; `batch_get` pouze klíče, které v lokální vrstvě nenašly, zařadí do jedné hromadné čtení snímku; skenování po stránkách čte a slučuje lokální zápisy, lokální odstranění nenechá výsledek menší než `limit`; rozsahové skenování po pipeline odlesknutí vrací nenoženo.
- `SqlTxn::lock_key_li`, `get_for_update`: uzamčení podle `LockStrength` a `LockWait`; `NoWait` vrací `55P03`, `SkipLocked` přeskočí konfliktní klíče.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: zápis a buffer notifikací podtransakce; základní hloubka neeviduje protokol zrušení vrstev nadstavby; `RELEASE` a `ROLLBACK TO` přímo přejdou z podtransakčního deníku do rodičovské vrstvy, bez klonování pro každý klíč.
- `SqlTxn::flush_chunk`: pipeline flush je povolen pouze za předpokladu, že nejsou pesimistické zámky ani savepointy; po flushu je `ROLLBACK TO SAVEPOINT` zamítnuto.
- `SqlTxn::commit`, `rollback`: před commit se provede SSI validace, rollback okamžitě uvolní všechny zámky. Skutečný TiKV používá množinu bodového čtení `RcCheckTs` na `start_ts` k jednorázovému odhalení konkurentních commitů, bez dalšího požadavku na časové razítko PD; simulátor dotazuje místní tabulku verzí.
- `SqlTxn::attach_schema_validator`: připojí důkaz místního nájmu uzel; je-li nájem platný a verze shodná, commit přeskoczy čtení katalogu, v případě expirace nebo neshody verze se přepne na autoritativní katalogový bariérový check.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: podle hloubky savepointu zapisuje `UsageDelta` (bajty řádků, bajty indexů, počet zapsaných řádků); `RELEASE` slučuje, `ROLLBACK TO` zahazuje, skládá se pouze do `TxnOutcome.usage` u `COMMIT`.

### Stav a chyby

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; po selhání je povolen pouze rollback, chybový kód `25P02`.
- `Error::sqlstate`: `40001` selhání serializace, `55P03` zámek nedostupný, `57014` časový limit příkazu, `25P04` časový limit transakce, `25P03` časový limit nečinnosti v transakci, `25006` vrstva pouze pro čtení, `0A000` nepodporováno; obalené chyby katalogu a indexů používají svůj vlastní SQLSTATE a shodují se s `to_pg_diag().sqlstate`.
