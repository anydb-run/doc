# anydb_store

Redovno skladištenje i usmjeravanje transakcija u anydb-u.

Podaci redova kodiraju se u TiKV Row Format v2 uz CRC32 kontrolu; `values` sadrži opterećenje v2 bez oznaka (cijeli brojevi u minimalnoj širini little-endian, plutajući brojevi u 8-bajtnom kodiranju za usporedbu, tekst i vektori kao sirovi bajtovski), usklađeno s TiKV `write_v2_as_datum`, a kontrolni bajtovi izračunavaju se prema specifikaciji `encode_for_checksum`: `i64_le`, `u64_le`, `u32_le(len) || raw`. Kontrola se izravno ponovno izračunava na sirovom isječku opterećenja, djelomična projekcija stupaca ne dekodira niti kopira nezahtijevane stupce. Pri čitanju projekcija se vrši po maski stupaca, nedostajući stupci automatski preuzimaju `ColumnMeta::default_val`, stoga `ADD COLUMN DEFAULT <konstanta>` ne zahtijeva prepisivanje postojećih redova.

Svaki čitalo-pisani ključ u zajedničkim tablicama Mode A nosi `_scope_id`, a raspon skeniranja ograničen je na `[0x04 || scope, 0x04 || (scope + 1))`, među organizacijama nema ukrštenog čitanja.

Sloj transakcija ujedno pokreće pesimistički, optimistički i pipeline oblik: za točkasti zaključak koristi se `WakeUpModeForceLock`, za višeključni grupni zaključak `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` preslikava se na zajednički zaključak TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` na isključivi zaključak, oba podržavaju `NOWAIT` i `SKIP LOCKED`.

`READ COMMITTED` po zadani aktivira `RcCheckTs`: sukobi se ograničeno ponavljaju unutar `TimeoutBudget`; stranicirano skeniranje pri osvježavanju vremenske oznake ponovno otvara cijelo skeniranje, izbjegavajući da isti upit kroz stranice vidi različite snapshote.

`SAVEPOINT` u lokalnom overlay sloju po dubini bilježi pisanja, `NOTIFY` i snagu zaključka za svaki ključ, povlačenje podtransakcije oslobađa samo redovne zaključke novododane na ovoj razini; kad ova razina nadogradi vanjski zajednički zaključak u isključivi, povlačenje ga vraća na zajednički, a vanjski zaključak ostaje nepromijenjen. Zaključci namijenjeni oslobađanju dedupliciraju se hash skupom, trošak povlačenja proporcionalan je broju zaključaka na ovoj razini.

`SERIALIZABLE` kroz `Mutation::Lock` na točkastim čitanim ključevima i provjeru tabličnog `SYS_SSI_EPOCH` verzionog retka odbija paralelni write skew prilikom commita i vraća `40001`. Zaključci skupa čitanja i predpisanje epohinog retka nose `DoConstraintCheck` da TiKV 9 ne bi preskočio provjeru konflika verzija. Direktan poziv `SqlTxn::scan*` registrira epohu po prefiksu raspona: primarni ključ bez oznake ili s zajedničkom ručkom i Mode A opseg nisu bajtovski razlikovni, stoga se istovremeno registriraju epoha bez opsega i epoha kandidata, izbjegavajući da Mode B skeniranje propusti tablični fantom čitanje. Epoha iste tablice ili opsega čita se jednom.

## Upotreba

Sljedeći primjeri aktiviraju funkciju `mock` i direktno pokreću unuprocessni simulirani klaster:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Pisanje ostaje u lokalnom overlay sloju, u TiKV ulazi tek pri commitu.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Sučelje

### Redovno skladištenje

- `TableStore::new`: vezuje tablični opis i primarne stupce, provjerava fizički tablični broj i Mode A opseg.
- `TableStore::row_key`, `row_range`: ključ redova i raspon s opsegom.
- `TableStore::get`, `batch_get`, `scan`: čitanje po maski stupaca, nedostajući stupci dopunjuju se zadanim vrijednostima iz kataloga; `batch_get` prvo provjerava transakcijski overlay, ostale ključeve spaja u jednu snapshot batch čitanje za `BatchPointGet` i `IndexLookUp` povratak na tablicu.
- `TableStore::scan_index`: skeniranje sekundarnih indeksa; pod `SERIALIZABLE` istovremeno registrira tabličnu predikatnu verziju. Raspon ključeva preslikava `Included` / `Excluded` krajnje točke u poluočene granice skeniranja.
- `TableStore::put_row`, `insert`, `update`, `delete`: pisanje i održavanje sekundarnih indeksa; `put_row` ne održava indekse; kad `tier_policy` odbije pisanje vraća `Error::ReadOnlyTier` (`25006`). `insert` za primarni ključ retka i nedegradirane `NULL` jedinstvene indekse dodaje `Assertion::NotExist`, ponovni insert odbija predpisivanjem. Brisanje i ažuriranje ponovno koriste već izčitanu dužinu sirovog retka, brisanje dekodira samo ključ i stupce potrebne za predikat; brisanje pokrivenog indeksa ključ gradi samo `IndexSpec::key_of`, stoga `INCLUDE` stupci ne moraju ulaziti u projekciju brisanja.
- `TableStore::prepare_backfill`: generira ponovljivu specifikaciju indeksa za online izgradnju, za DDL backfill po redu.
- `encode_row`, `decode_row`: kodiranje/dekodiranje Row v2; opterećenje bez oznaka, `decode_row` po TiKV specifikaciji ponovno izračunava CRC32 na sirovom opterećenju.

### Transakcije

- `SqlTxn::begin_mock`, `begin_tikv`: stvaranje transakcije, `SqlTxnCfg` određuje razinu izolacije, način paralelnosti, `txn_source` i vremenski proračun. `begin_mock` kompajlira se samo pri aktivnoj funkciji `mock`; produkcijske izgradnje po zadani ne uključuju procesni simulirani klaster.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: točkasto čitanje prvo provjerava overlay, zatim TiKV snapshot; `batch_get` slabi samo ključeve bez overlay pogođenja u jednu batch snapshot čitanje; skeniranje stranicirano čita i spaja lokalna pisanja, lokalno brisanje ne smanjuje rezultat ispod `limita`; rasponsko skeniranje nakon pipeline flusha vraća nepromišljeno.
- `SqlTxn::lock_key_li`, `get_for_update`: zaključavanje po `LockStrength` i `LockWait`; `NoWait` vraća `55P03`, `SkipLocked` preskače konfliktni ključ.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: pisanja i obavijesti podtransakcije; osnovna dubina ne bilježi undo log overlaya, `RELEASE` i `ROLLBACK TO` direktno izvlače podtransakcijski log i spajaju ga s roditeljskom razinom, bez kloniranja po ključu.
- `SqlTxn::flush_chunk`: Pipelinsko ispisivanje uključuje se samo kada nema pesimističnih zaključavanja ni točaka spremanja; nakon ispisa odbija se `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Prije potvrde izvršava se SSI provjera, a pri povlačenju sva zaključavanja odmah se oslobađaju. Stvarni TiKV pomoću skupa točkovnih čitanja `RcCheckTs` na `start_ts` u jednom prolazu otkriva istodobne potvrde i više ne zatražuje dodatne PD vremenske oznake; emulator upituje lokalnu tablicu verzija.
- `SqlTxn::attach_schema_validator`: Povezuje dokaz o lokalnom najmu čvora; ako je najam valjan i verzija se podudara, pri potvrdi preskače se čitanje direktorija, a ako je istekao ili se verzija ne podudara, vraća se na ovlaštenu provjeru direktorijske ograde.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Prema dubini točke spremanja bilježi `UsageDelta` (bajtovi redaka, bajtovi indeksa, broj upisanih redaka); `RELEASE` spaja, `ROLLBACK TO` odbacuje, a sažima se samo u `TxnOutcome.usage` naredbe `COMMIT`.

### Stanja i pogreške

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; nakon neuspjeha dopušteno je samo povlačenje, kod pogreške `25P02`.
- `Error::sqlstate`: `40001` neuspjeh serializacije, `55P03` zaključavanje nije dostupno, `57014` istek vremena naredbe, `25P04` istek vremena transakcije, `25P03` istek vremena neaktivnosti unutar transakcije, `25006` sloj samo za čitanje, `0A000` nije podržano; umotane pogreške direktorija i indeksa zadržavaju vlastite SQLSTATE vrijednosti, koje su usklađene s `to_pg_diag().sqlstate`.
