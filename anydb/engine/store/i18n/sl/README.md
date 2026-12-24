# anydb_store

Shranjevanje vrstic in usmerjanje transakcij v anydb.

Podatki o vrsticah so kodirani po formatu TiKV Row Format v2 in vključujejo preverjanje CRC32; v `values` je v2 payload brez oznak (celoštevila v najmanjši širini v little-endian, plavajoča števila v 8-bajtnem primerljivem kodiranju, besedilo in vektorji kot izvirni bajti), usklajeno s TiKV funkcijo `write_v2_as_datum`; bajti za preverjanje pa se izračunajo po specifikaciji `encode_for_checksum` za `i64_le`, `u64_le` in `u32_le(len) || raw`. Preverjanje se ponovno izračuna neposredno na izvirnem payloadu; projekcija delov stolpcev ne dekodira in ne kopira stolpcev, ki niso zahtevani. Ob branju se projekcija izvede glede na masko stolpcev, manjkajoči stolpci pa samodejno dobijo vrednost `ColumnMeta::default_val`, zato `ADD COLUMN DEFAULT <konstanta>` ne zahteva prepisovanja obstoječih vrstic.

V načinu A imajo vsi ključi za branje in zapis skupnih tabel dodano značko `_scope_id`, območje pregleda pa je omejeno na `[0x04 || scope, 0x04 || (scope + 1))`, zato med organizacijami ne pride do medsebojnega branja.

Transakcijska plast enotno podpira tri načine – pesimistični, optimistični in cevovodni: za zaklepanje posameznega ključa se uporabi `WakeUpModeForceLock`, za množično zaklepanje več ključev pa `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` se preslikata v skupno zaklepanje TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` pa v ekskluzivno zaklepanje, pri čemer oba podpirata `NOWAIT` in `SKIP LOCKED`.

`READ COMMITTED` privzeto omogoča `RcCheckTs`: ob konfliktih se v okviru `TimeoutBudget` izvede omejeno ponavljanje; pri strančnem pregledu se ob osvežitvi časovnega žiga celoten pregled ponovno začne, da ista poizvedba med različnimi stranmi ne vidi različnih posnetkov.

`SAVEPOINT` v lokalni nadgradni plasti glede na globino shrani zapise, `NOTIFY` in jakost zaklepanja vsakega ključa; ob vračanju podtransakcije se sprostiti le vrstične ključavnice, dodane v tej plasti. Če ta plast zunanjo skupno ključavnico nadgradi v ekskluzivno, se ob vračanju ta spet zniža na skupno, zunanja ključavnica pa ostane nespremenjena. Ključavnice, ki jih je treba sprostiti, se odstranjujejo z množico hashe, zato je strošek vračanja sorazmeren s številom ključavnic v tej plasti.

`SERIALIZABLE` prek `Mutation::Lock` pri točnem branju ključa in preverjanja vrstice z različico `SYS_SSI_EPOCH` na ravni tabele ob potrditvi zavrne konkurenčno pisno izkrivljanje ter vrne `40001`. Zaklepanje zbirk branja in vnaprejšnji zapis vrstice z epochom oba vsebujeta `DoConstraintCheck`, da TiKV 9 ne preskoči preverjanja konfliktov različic. Ob neposrednem klicu `SqlTxn::scan*` se epoch registrira glede na predpono območja: ker so glavni ključi brez predznaka ali z javnim ročajem po bajtih nerazločljivi od obsegov načina A, se hkrati registrirata epoch brez obsega in kandidatski epoch, da pregled načina B ne preskoči fantomskih zapisov na ravni tabele. Epoch za isto tabelo ali obseg se prebere le enkrat.

## Uporaba

Naslednji primer omogoči značilnost `mock` in neposredno poganja simulirani klaster v procesu:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Zapisi ostanejo v lokalni nadgradni plasti, v TiKV pa se vnesejo šele ob potrditvi.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Vmesniki

### Shranjevanje vrstic

- `TableStore::new`: poveže opis tabele s stolpci glavne ključavnice ter preveri fizično številko tabele in obseg načina A.
- `TableStore::row_key`, `row_range`: ključi in območja vrstic z obsegom.
- `TableStore::get`, `batch_get`, `scan`: branje glede na masko stolpcev, manjkajoči stolpci pa se dopolnijo s privzetimi vrednostmi iz kataloga; `batch_get` najprej preveri transakcijsko nadgradno plast, preostale ključe pa združi v eno množično branje posnetka, ki ga uporabljata `BatchPointGet` in `IndexLookUp` pri vračanju v tabelo.
- `TableStore::scan_index`: pregled sekundarnega indeksa; v načinu `SERIALIZABLE` se hkrati registrira različica predikata na ravni tabele. Območje ključev konvertira končne točki `Included` / `Excluded` v polodprti meji pregleda.
- `TableStore::put_row`, `insert`, `update`, `delete`: zapisi in vzdrževanje sekundarnih indeksov; `put_row` indeksov ne vzdržuje; če `tier_policy` zavrže zapis, vrne `Error::ReadOnlyTier` (`25006`). `insert` glavnemu ključu vrstice in edinstvenemu indeksnemu ključu, ki ni degradiran v `NULL`, doda `Assertion::NotExist`, podvojeno vstavljanje pa zavrne vnaprejšnji zapis. Brisanje in posodabljanje ponovno uporabita dolžino že prebranih izvirnih vrstic; brisanje dekodira le ključ in stolpce, potrebne za predikat; brisanje prek kritja indeksov uporabi za gradnjo ključa samo `IndexSpec::key_of`, zato stolpci `INCLUDE` niso vključeni v projekcijo brisanja.
- `TableStore::prepare_backfill`: za gradnjo indeksov na spletu ustvari ponovno uporabne specifikacije indeksov, ki jih DDL pri zaporednem polnjenju ponovno uporabi za vsako vrstico.
- `encode_row`, `decode_row`: kodiranje in dekodiranje v formatu Row v2; payload je brez oznak, `decode_row` pa po specifikaciji TiKV ponovno izračuna CRC32 na izvirnem payloadu.

### Transakcije

- `SqlTxn::begin_mock`, `begin_tikv`: ustvarita transakcijo; `SqlTxnCfg` določa raven izolacije, način sočasnosti, `txn_source` in časovni proračun. `begin_mock` se prevede le, če je omogočena značilnost `mock`; v produkcijski različici simulirani klaster v procesu privzeto ni vključen.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: točno branje najprej preveri nadgradno plast, nato pa prebere TiKV posnetek; `batch_get` v množično branje posnetka pošlje samo ključe, ki niso najdeni v nadgradni plasti; pregled po straneh združuje lokalne zapise, pri čemer lokalna brisanja ne zmanjšajo števila rezultatov pod `limit`; obmožni pregled po cevnem izpustu vrne napako o nepodpornosti.
- `SqlTxn::lock_key_li`, `get_for_update`: zaklepanje glede na `LockStrength` in `LockWait`; `NoWait` vrne `55P03`, `SkipLocked` pa preskoči konfliktne ključe.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: zapisi podtransakcij in predpomnjenje obvestil; osnovna globina ne beleži dnevnika razveljavitev nadgradnih plasti, `RELEASE` in `ROLLBACK TO` pa podtransakcijske dnevnike neposredno odstranita in vključita v starševsko plast, ne da bi za vsak ključ izvedli kloniranje.
- `SqlTxn::flush_chunk`: Cevovodno izpraznjenje je omogočeno le, če ni pesimiznih zaklepov in ni varstnih točk; po izpraznjenju se zavrne `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Pred potrditvijo se izvede SSI preverjanje, povrnitev pa takoj sprosti vse zaklepe. Pravi TiKV z točkovnim naborom branj `RcCheckTs` pri `start_ts` enkratno zazna sočasne potrditve in ne zahteva več dodatnih PD časovnih žigov; emulacija poiska lokalno tabelo različic.
- `SqlTxn::attach_schema_validator`: Poveže dokaz lokalnega najma vozlišča; ko je najem veljaven in različica ujema, potrditev preskoči branje kataloga, potekel najem ali neugadevanje različice pa povrne v avtoritativno preverjanje ograj kataloga.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Po globini varstnih točk beleži `UsageDelta` (bajti vrstic, bajti kazalcev, zapisane vrstice); `RELEASE` združi, `ROLLBACK TO` zavrže, združeno pa le v `TxnOutcome.usage` ob `COMMIT`.

### Stanje in napake

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; po napaki je dovoljena le povrnitev, koda napake `25P02`.
- `Error::sqlstate`: `40001` napaka zapisi, `55P03` zaklep ni na voljo, `57014` časovno potekanje izraza, `25P04` časovno potekanje transakcije, `25P03` čakanje v transakciji, `25006` kršitev le-za-branje, `0A000` ni podprto; ovite napake kataloga in kazalcev ohranijo lastni SQLSTATE in so skladne s `to_pg_diag().sqlstate`.
