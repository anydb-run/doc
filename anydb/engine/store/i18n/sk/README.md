# anydb_store

Úložisko riadkov a transakčné smerovanie anydb.

Riadkové údaje sú kódované formátom TiKV Row Format v2 s priloženou overovacou sumou CRC32; `values` obsahuje bezštítkovú v2 záťaž (celé čísla v minimálnej šírke little-endian, kľúčové čísla s 8-bytovým porovnatelným kódovaním, text a vektory ako hrubé bajty), v súlade s TiKV `write_v2_as_datum`; overovacie bajty sa vypočítajú podľa špecifikácie `encode_for_checksum` s `i64_le`, `u64_le`, `u32_le(len) || raw`. Overovanie sa priamo prepočíta na hrubej záťažovej úseku, čiastočná projekcia stĺpcov nedešifruje ani nekopíruje nerozdelené stĺpce. Pri čítaní sa projekcia vykonáva podľa masky stĺpcov, chýbajúce stĺpce automaticky prijímajú hodnotu `ColumnMeta::default_val`, preto `ADD COLUMN DEFAULT <konštanta>` nevyžaduje prepísanie existujúcich riadkov.

Každý kľúč na čítanie a zápis v zdieľaných tabuľkách režimu A nesie `_scope_id`; skenovacie intervaly sú obmedzené na `[0x04 || scope, 0x04 || (scope + 1))`, takže medzi organizáciami nedochádza ku krížovému čítaniu.

Transakčná vrstva jednotne riadi tri formy – pesimistickú, optimistickú a pipeline: jednokľúčový bodový zámock používa `WakeUpModeForceLock`, viacokľúčový dávkový zámock používa `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` sa mapujú na zdieľaný zámock TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` sa mapujú na exkluzívny zámock, obe podporujú `NOWAIT` a `SKIP LOCKED`.

`READ COMMITTED` predvolene aktivuje `RcCheckTs`: konflikt sa rieši ohraničeným opakováním v rámci `TimeoutBudget`; stránkované skenovanie pri obnovení časovej známky opätovne otvorí celé skenovanie, čím sa zabráni tomu, aby sa v rámci jednej príkazu na rôznych stránkach zobrazovali rôzne snímky.

`SAVEPOINT` ukladá v lokálnej prekrývacej vrstve podľa hĺbky zápisy, `NOTIFY` a silu zámku pre každý kľúč; rollback podtransakcie uvoľní iba nové riadkové zámocky pridané na tejto vrstve; keď táto vrstva zvýši vonkajší zdieľaný zámock na exkluzívny, rollback zníži naspäť na zdieľaný zámock, vonkajší zámock zostáva nedotknutý. Zámocky na uvoľnenie sa deduplikujú hasíkovým súborom, náklady rollbacku sú úmerné počtu zámockov na tejto vrstve.

`SERIALIZABLE` cez `Mutation::Lock` bodových čítacích kľúčov a overovanie riadku verzie `SYS_SSI_EPOCH` na úrovni tabuľky odmieta konkurentné písacie skreslenie pri komite a vráti `40001`. Zámocky čitateľskej množiny i predzapis riadku éry nesú `DoConstraintCheck`, čím sa zabráni preskočeniu kontroly konfliktov verzií v TiKV 9. Pri priamom volaní `SqlTxn::scan*` sa éra registruje podľa prefixu intervalu: podpísané alebo zdieľané handles primárnych kľúčov a rozsahy režimu A sa na úrovni bajtov nedajú rozlíšiť, preto sa súčasne registrujú éry bez rozsahu aj s kandidátovým rozsahom, aby sa zabránilo prehliadnutiu fantómového čítania na úrovni tabuľky pri skenovaní režimu B. Éra pre tú istú tabuľku alebo rozsah sa číta iba raz.

## Použitie

Nasledujúce príklady používajú vlastnosť `mock` a priamo ovládajú simulačný klastre v procese:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Zápisy zostávajú v lokálnej prekrývacej vrstve, do TiKV sa dostanú až pri komite.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Rozhranie

### Úložisko riadkov

- `TableStore::new`: viaže popis tabuľky a stĺpce primárneho kľúča, overí fyzické číslo tabuľky a rozsah režimu A.
- `TableStore::row_key`, `row_range`: riadkový kľúč a interval s rozsahom.
- `TableStore::get`, `batch_get`, `scan`: čítanie podľa masky stĺpcov, chýbajúce stĺpce sa dopĺňajú predvolenými hodnotami zo zoznamu; `batch_get` najprv skontroluje transakčnú prekrývacia vrstvu, zvyšné kľúče sa slúčia do jedného dávkového čítania snímky, pre použitie v `BatchPointGet` a spätnom vyhľadávaní tabuľky `IndexLookUp`.
- `TableStore::scan_index`: skenovanie sekundárnych indexov; pri `SERIALIZABLE` sa súčasne registruje verzia predikátu na úrovni tabuľky. Kľúčový interval konvertuje koncové body `Included` / `Excluded` na polootvorené hraničné body skenovania.
- `TableStore::put_row`, `insert`, `update`, `delete`: zápisy a údržba sekundárnych indexov; `put_row` neudržiava indexy; keď `tier_policy` odmieta zápis, vráti sa `Error::ReadOnlyTier` (`25006`). `insert` pripája `Assertion::NotExist` k primárnemu riadkovému kľúču aj k nezníženým jedinečným kľúčom indexu `NULL`, duplicitné vloženie sa odmieta predzázpisom. Odstránenie a aktualizácia znovu využívajú dĺžku hrubého riadka, ktorý bol už prečítaný; odstránenie dekóduje iba kľúč a stĺpce potrebné pre predikát; odstránenie pokrývajúceho indexu na konštrukciu kľúča používa iba `IndexSpec::key_of`, preto stĺpce `INCLUDE` nie sú potrebné v odstráňovacej projekcii.
- `TableStore::prepare_backfill`: generuje opätovne použiteľné špecifikácie indexu pre online vytváranie indexu, určené na riadok-po-riadku backfill DDL.
- `encode_row`, `decode_row`: kódovanie a dekódovanie Row v2; záťaž je bez štítka, `decode_row` prepočíta CRC32 hrubej záťaže podľa špecifikácie TiKV.

### Transakcie

- `SqlTxn::begin_mock`, `begin_tikv`: vytvorenie transakcie, `SqlTxnCfg` určuje úroveň izolácie, režim konkurencie, `txn_source` a rozpočet časia vypršania. `begin_mock` sa kompiluje iba pri aktivovanej vlastnosti `mock`; produkčné zostavy predvolene neobsahujú simulačný klastre v procese.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: bodové čítanie najprv skontroluje prekrývacia vrstva, potom prečíta snímku TiKV; `batch_get` do jedného dávkového čítania snímky posiela iba kľúče, ktoré nenašli v prekrývacej vrstve; skenovanie číta stránkovo a spája lokálne zápisy, lokálne odstránenia nespôbia, že výsledok bude menej ako `limit`; intervalové skenovanie po pipeline flush vráti nepodporovanie.
- `SqlTxn::lock_key_li`, `get_for_update`: uzamknutie podľa `LockStrength` a `LockWait`; `NoWait` vráti `55P03`, `SkipLocked` preskočí konfliktové kľúče.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: zápisy a bufferovanie notifikácií podtransakcie; základná hĺbka neeviduje zrušovacie záznamy prekrývacej vyššej vrstvy, `RELEASE` a `ROLLBACK TO` priamo presunú log podtransakcie a zlúčia ho do rodičovej vrstvy, bez klonovania pre každý kľúč.
- `SqlTxn::flush_chunk`: pipelineové zapisovanie sa aktivuje iba pri absencii pesimistických zámkov a záložných bodov; po zapisovaní sa príkaz `ROLLBACK TO SAVEPOINT` odmieta.
- `SqlTxn::commit`, `rollback`: pred potvrdením sa vykoná kontrola SSI; pri vrátení sa všetky zámky okamžite uvoľnia. Skutočný TiKV pomocou sady bodových čítaní `RcCheckTs` na hodnote `start_ts` jednorazovo odhalí súbbežné potvrdenia a už nevyžaduje ďalší časový údaj od PD; emulátor preveruje lokálnu tabuľku verzií.
- `SqlTxn::attach_schema_validator`: pripojí dôkaz o lokálnom prenájme uzla; ak je prenájom platný a verzia sa zhoduje, pri potvrdení sa preskočí čítanie adresára; po uplynutí platnosti alebo pri nezhode verzie sa prejde na overenie autoritatívneho adresárového ohraničenia.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: podľa hĺbky záložného bodu zaznamenávajú `UsageDelta` (počet bajtov riadkov, počet bajtov indexov a počet zapísaných riadkov); pri `RELEASE` sa hodnoty zlúčia, pri `ROLLBACK TO` sa zahodia a zhrnú sa iba v poli `TxnOutcome.usage` príkazu `COMMIT`.

### Stav a chyby

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; po zlyhaní je povolené iba vrátenie transakcie, chybový kód `25P02`.
- `Error::sqlstate`: `40001` – zlyhanie serializácie, `55P03` – zámok nie je k dispozícii, `57014` – prekročenie časového limitu príkazu, `25P04` – prekročenie časového limitu transakcie, `25P03` – prekročenie časového limitu nečinnosti v transakcii, `25006` – read-only vrstva, `0A000` – nie je podporované; zabalené chyby adresára a indexov si zachovávajú vlastné hodnoty SQLSTATE, ktoré sa zhodujú s `to_pg_diag().sqlstate`.
