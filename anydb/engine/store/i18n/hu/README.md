# anydb_store

A(z) anydb sor-tárolása és tranzakció-útválasztása.

A soradatok TiKV Row Format v2 szerint kódolt, CRC32 ellenőrzőszámmal; a `values`-ben címkézetlen v2 teheranyag található (egészek minimális szélességben little-endian formában, lebegőpontosok 8 bájtossal összevethető kódolással, szövegek és vektorok nyers bájtokként), a TiKV `write_v2_as_datum`-tal egyeztetve; az ellenőrző bájtokat az `encode_for_checksum` `i64_le`, `u64_le`, `u32_le(len) || raw` specifikációja szerint számítjuk. Az ellenőrzőszámot közvetlenül a nyers teheranyag-szeleten számítjuk újra; a részleges oszlopvét nem dekódolja és nem másolja a nem kért oszlopokat. Olvasáskor oszlommaszk szerint vetít, a hiányzó oszlopok automatikusan a `ColumnMeta::default_val` értéket kapják, ezért az `ADD COLUMN DEFAULT <állandó>` nem íratja újra a meglévő sorokat.

A Mode A megosztott tábláknak minden olvasási-írásbeli kulcsa `_scope_id`-t tartalmaz; a keresési intervallum `[0x04 || scope, 0x04 || (scope + 1))`-re van szorítva, így szervek között nem történhet keresési átfedés.

A tranzakciós réteg egységesen vezérli a peszimista, optimista és pipeline formákat: egykulcsos pont-zároláshoz `WakeUpModeForceLock`-ot, többkulcsos kötegelt zároláshoz `WakeUpModeNormal`-t használ; a `FOR SHARE` / `FOR KEY SHARE` a TiKV 9 megosztott zárolására, a `FOR UPDATE` / `FOR NO KEY UPDATE` kizáró zárolásra leképeződik, mindkettő támogatja a `NOWAIT`-et és a `SKIP LOCKED`-et.

A `READ COMMITTED` alapértelmezés szerint engedélyezi az `RcCheckTs`-t: az ütközéseket a `TimeoutBudget` keretén belül korlátos újrapróbálással kezeli; a lapozott keresés az időbélyeg-friissítéskor az egész keresést újranyitja, hogy ugyanaz az utasítás ne lásson különböző pillanatképeket lapzok között.

A `SAVEPOINT` a helyi lefedőrétegben mélység szerint tárolja az írásokat, a `NOTIFY`-t és minden kulcs zárolási erősségét; a résztranzakció visszaállítása csak a jelen réteg újonnan hozzáadott sorszámait engedi el. Ha a jelen réteg a külső megosztott zárolást kizáró zárolásra lépteti fel, a visszaállításkor visszatér megosztott zárolásra, a külső zárolás pedig érintetlen marad. Az elengedendő zárolásokat hash-készlettel duplikáljuk ki, a visszaállítás költsége a jelen réteg zárolásainak számával arányos.

A `SERIALIZABLE` a pontos olvasási kulcsok `Mutation::Lock`-jával és a táblaszinten tartott `SYS_SSI_EPOCH` verziósor-ellenőrzéssel a benyújtáskor elutasítja a párhuzamos íráseltolódást, és `40001`-t ad vissza. A olvasási halmaz zárolásai és a korszaksor előzetes írásai mind `DoConstraintCheck`-et tartalmaznak, hogy a TiKV 9 ne hagyja ki a verzióütközés-ellenőrzést. A `SqlTxn::scan*` közvetlen hívásakor intervallum-prefixz szerint regisztráljuk a korszakot: az előjeles vagy közös kezelőkulcsok és a Mode A tartományok bájt-szinten megkülönböztethetetlenek, ezért egyszerre regisztráljuk a tartomány nélküli és a jelölt tartomány korszakait is, hogy elkerüljük a Mode B keresések táblaszinti fantomolvasásait. Ugyanazon tábla vagy tartomány korszakát csak egyszer olvassuk.

## Használat

Az alábbi példák a `mock` feature-t használják, közvetlenül vezérlik a folyamaton belüli szimulált klasztert:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Az írások a helyi lefedőrétegben maradnak, csak benyújtáskor kerülnek a TiKV-be.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfész

### Sor-tárolás

- `TableStore::new`: táblaleíró és elsődleges kulcsoszlopok megkötése, fizikai táblaszám és Mode A tartomány ellenőrzése.
- `TableStore::row_key`, `row_range`: tartománnyal rendelkező sorkulcs és intervallum.
- `TableStore::get`, `batch_get`, `scan`: oszlommaszk szerinti olvasás, hiányzó oszlopok katalógus-alapértelmezett értékkel pótlása; a `batch_get` először a tranzakciós lefedőréteget keresi, a többi kulcsot egyetlen pillanatkép-kötegos olvasásba ötvözi, a `BatchPointGet` és `IndexLookUp` táblasra-kereséséhez.
- `TableStore::scan_index`: másodlagos indexek keresése; `SERIALIZABLE` esetén a táblaszinti predikátumverziót is regisztrálja. A kulcsváltozó intervallum az `Included` / `Excluded` végpontokat félnyílt keresési határra konvertálja.
- `TableStore::put_row`, `insert`, `update`, `delete`: írások és másodlagos index karbantartása; a `put_row` nem karbantartja az indexeket; ha a `tier_policy` elutasít írást, `Error::ReadOnlyTier`-t (`25006`) ad vissza. Az `insert` a fő sorkulcsokra és a nem degradált `NULL` egyedi indexkulcsokra `Assertion::NotExist`-t ad hozzá, a duplázódó beszúrásokat az előzetes írás utasítja el. A törlés és a frissítés az előlesen beolvasott nyers sorhosszt használja; a törlés csak a kulcsokat és a predikátumhoz szükséges oszlopokat dekódolja. A takarékos index törlése kizárólag az `IndexSpec::key_of`-t használja kulcs-összeállításhoz, ezért az `INCLUDE`-oszlopoknak nem kell belépniük a törlési vetítésbe.
- `TableStore::prepare_backfill`: online indexépítéshez újrahasznosítható indexspecifikációt generál, amelyet a DDL backfill soronként ismételten tud használni.
- `encode_row`, `decode_row`: Row v2 kódolása/dekódolása; a teheranyag címkézetlen, a `decode_row` a TiKV szabvány szerint a nyers teheranyagra számítja újra a CRC32-t.

### Tranzakció

- `SqlTxn::begin_mock`, `begin_tikv`: tranzakció létrehozása; a `SqlTxnCfg` adja meg az izolációs szintet, a konkurens módot, a `txn_source`-t és az időtúllépési keretet. A `begin_mock` csak akkor fordítható, ha a `mock` feature engedélyezve van; a gyártási build alapértelmezés szerint nem von be folyamaton belüli szimulált klasztert.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: a pontos olvasás először a lefedőréteget keresi, majd a TiKV pillanatképét olvassa; a `batch_get` csak azokat a kulcsokat küldi egyetlen köteges pillanatkép-olvasásba, amelyek nem találkoztak a lefedőrétegben; a keresés lapozva olvas és integrálja a helyi írások, a helyi törlés nem csökkenti az eredményt a `limit` alá; a pipeline-frissítés utáni intervallum-keresés nem támogatott.
- `SqlTxn::lock_key_li`, `get_for_update`: `LockStrength` és `LockWait` szerinti zárolás; a `NoWait` `55P03`-t ad vissza, a `SkipLocked` átlépi az ütköző kulcsokat.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: résztranzakciós írások és értesítési puffer; az alapmélység nem rögzíti a lefedőrétegi visszavonási naplót, a `RELEASE` és a `ROLLBACK TO` közvetlenül kiválasztja a résztranzakciós naplót és beolvassa a szülő rétegbe, kulcsonkénti klónozás nélkül.
- `SqlTxn::flush_chunk`: Csak akkor engedélyezi a folyamatos kiírást, ha nincs peszimista zárolás és nincs mentési pont; a kiírás után a `ROLLBACK TO SAVEPOINT` utasítás visszautasításra kerül.
- `SqlTxn::commit`, `rollback`: Előadás előtt SSI-ellenőrzést hajt végre, a visszaállítás pedig azonnal felszabadítja az összes zárat. A valódi TiKV a `start_ts`-hez tartozó `RcCheckTs` pontolvasási halmazával egyszerre észleli az egyidejű előadásokat, így többé nem igényel külön PD-időbélyeget; az emulátor a helyi verziótáblát kérdezi le.
- `SqlTxn::attach_schema_validator`: Helyileg csatolja a csomópont bérleti igazolását; ha a bérlet érvényes és a verzió megegyezik, az előadás során kihagyja a könyvtár-olvasást, ha pedig lejárt vagy a verzió nem egyezik meg, visszalép a hiteles könyvtár-kerítés-ellenőrzésre.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: A mentési pont mélysége alapján rögzíti az `UsageDelta` értékeket (sorok bájtszáma, indexek bájtszáma, írt sorok száma); a `RELEASE` egyesíti, a `ROLLBACK TO` eldobja őket, és csak a `COMMIT` `TxnOutcome.usage` mezőjében kerülnek összesítésre.

### Állapotok és hibák

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; hiba után csak a visszaállítás engedélyezett, a hibaüzenet kódja: `25P02`.
- `Error::sqlstate`: `40001` – sorozatosítási hiba, `55P03` – a zár nem érhető el, `57014` – az utasítás időtúllépése, `25P04` – a tranzakció időtúllépése, `25P03` – a tranzakción belüli inaktivitási időtúllépés, `25006` – csak olvasási réteg, `0A000` – nem támogatott; a becsomagolt könyvtár- és indexhibák a saját SQLSTATE-kódjukat használják, és összhangban állnak a `to_pg_diag().sqlstate` értékével.
