# anydb_autoid

anydb-i adaptiivne automaatne ID-de jaotamine ja piiratud mäluakened.

Iga jada hoiab mällu juba saadud ID-de vahemiku, mistõttu tavalised sisestused ei pea enam TiKV-iga suhtlema; järgmise vahemiku saamiseks tehakse üks tingimuslik uuendus alles siis, kui aken on täis saanud. Samm algab väärtusest 8; kui aken saab ühe minuti jooksul täis, kahekordistatakse samm. Pärast aktiivsusetaoleku ajapiiri lühendatakse sammu vastavalt tegelikule kasutusele. Nii säilitavad partii sisestused väikese RPC-de arvu ning taaskäivituse või väljaviimise järel tekkinud tühikud jäävad väga väikesteks.

Akendid salvestatakse fikseeritud mahutavusega LRU-struktuuri, kus ühel tuumal võib korraga olla kuni `65536` jada, mistõttu üürnikkude arvu kasv ei suurenda heap-mälu.

## Kasutamine

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Konflikti korral proovitakse tarbimata viimast ID-d uuesti ja see taaskasutatakse kohapeal, jätmata tühikut.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Mitmeridaiste INSERT-ide puhul võetakse korraga terve järjestikune vahemik.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` edastab kutsuja; testimisel võimaldab see TTL-i piire täpselt kontrollida, tootmiskeskkonnas kasutatakse aga monotoonset millisekundikella.

## Liidesed

### Aknad ja sammud

- `AutoIdKey`: luuakse funktsioonidega `AutoIdKey::system(kind, tenant_id, db_id)` või `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`. Veeru jada kodeerib 31-bitise tabeli numbri ja 32-bitise veeru numbri `seq_id`-sse, süsteemiidentifikaatori välja tähistab kõige tähtsam bit. `from_raw(tenant_id, db_id, seq_id)` taastab `SYS_AUTOID`-st eraldatud kolmikust sama võtme.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` vastavad SQL-i jadadele; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` vastavad klasteri üleüldistele identifikaatoritele.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Esimesel käivitamisel on `step = 8`; kui aken saab TTL-i piires täis, arvutatakse `step = (step * 2).min(max_step)`.
- Kui TTL aegub, kuid aken pole veel täis, visatakse ülejäänud ID-d ära. Tarbimata või aktiivsuseta üle kahe TTL-i kestuse olnud ID-de puhul lähtestatakse samm väärtusele 8; kui üle poole ID-dest on juba tarbitud, säilitatakse algne samm, et vältida lävendiväärtuse ümber kõikumist; vastasel juhul vähendatakse sammu ühe võimsusastmega vastavalt `used.next_power_of_two()`-le.
- Iga saamise korral piiratakse väärtus valemiga `type_max - current`, nii et see ei ületa kunagi veeru tüübi ülempiiri. Kui ID-d tõepoolest otsa saavad, tagastatakse `AutoIdErr::Overflow` ja SQLSTATE on `22003`.

### Piiratud vahemälu

- `BoundedAutoIdCache`: kasutab `hio_slab::Slab`-i pesasid, sisseehitatud `u32`-de kahepoolset sidusat nimekirja ning `ihash::HashMap`-i indeksit; tabamine, lisamine ja kõrvaldamine toimuvad kõik ajaga O(1).
- Registreeritakse `hio::try_register_reclaim`, mis mälurõhu korral vähendab mahutavust poole võrra; `reclaim(target_cnt)` võimaldab mahutavust aktiivselt vähendada.
- `sweep_expired(now_ms)` puhastab aktiivsuseta aknad; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` kasutatakse DROP-ide ja kaugsete DDL-operatsioonide põhjustatud kehtetuseks; `clear()` tühjendab kogu vahemälu.
- Sama populaarse võtme paralleelsed jaotused ühendatakse kohaliku `SingleFlight`-i abil üheks salvestus-RPC-ks ning ootajad jagavad uut akent.

### Partiid ja elutsükkel

- `alloc_batch(key, kind, count, now_ms)`: kui vahemälus on piisavalt ID-sid, jaotatakse need otse; vastasel juhul võetakse korraga `step.max(count.next_power_of_two()).max(count)` ID-sid, tagades järjestikuse ja rangelt kasvava vahemiku. Kui tüübi jääk on ebapiisav, tagastatakse `Overflow` ning vahemälus säilitatakse ülejäänud ID-d üheridaisteks jaotusteks.
- `try_rollback_last(key, allocated_id)` tagandab `next`-i ainult siis, kui see ID on endiselt kohaliku akna viimane üle antud väärtus; seda kasutatakse `ON CONFLICT`-i taaskatsetel.
- `rebase(key, kind, min_next_val, now_ms)` tõstab järjepidevalt salvestuse veetaset ja sünkroniseerib kohaliku akna tagastatud veetasemega; pärast selgesõnalist `INSERT`, `setval` või `RESTART` konflikte ei teki. Kohaliku akna lõpp tõstetakse sünkroonselt veetasemele ning ülempiiri saavutamise järel ei esitata enam mõttetuid salvestuspäringuid.

### Salvestus

- Võti on `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore` loeb ja kirjutab `SYS_AUTOID`-le sama `start_ts`-iga: puuduva rea puhul kasutatakse `Assertion::NotExist`, olemasoleva rea puhul `Assertion::Exist`. Konflikti järel proovitakse 1–16 millisekundise piiratud juhusliku viivitusega uuesti, kuni 16 korra jooksul; võimaluste otsasaamisel tagastatakse `40001`.
- `AutoIdStore::fetch_add_budget` edastab kutsuja SQL-lause `TimeoutBudget` lugemisele, eelkirjutamisele ja kinnitamisele. Enne iga katsevoorukorda kontrollitakse tähtaega ning ületamise korral tagastatakse `57014`.
- `MemAutoIdStore` on ühejooneline mälurakendus, mis on mõeldud testimiseks ja ühesõlmelisteks käivitusteks; `pause_next_fetch()` on üksnes mälurakendusele omane deterministlik testimishook.
- `SysIdAllocator` pakub sama adaptiivse akna vahemälu põhjal tabelite, skeemide, vaadete, jadade, OID-de, ridaarvude, GIN-dokumentide, GC-ülesannete ja DDL-tööde jaotamist; kõik olekuta sõlmed jagavad ühist veetaserida.
