# anydb_autoid

Adaptivna dodelitev samodejno naraščajočih ID-jev in omejena pomnilniška okna v anydb.

Vsako zaporedje v pomnilniku ohrani območje že prevzetih ID-jev, običajne vstavitve pa ne dostopajo več do TiKV-ja; šele ko se okno izčrpa, se z eno pogojno posodobitvijo prevzame naslednje območje. Korak se začne pri 8; če se v eni minuti izčrpa, se podvoji, po preteku časa neaktivnosti pa se zmanjša glede na dejansko porabo – tako vstavitve v skupinah ohranijo malo število klicev RPC, vrzeli po ponovnem zagonu ali izgonu pa ostanejo zelo majhne.

Okna se shranjujejo v LRU s fiksno kapaciteto; posamezno jedro lahko hkrati hrani največ `65536` zaporedij, zato rast števila organizacij ne poveča porabe pomnilnika na kupu.

## Uporaba

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ob ponovnem poskusu zaradi spora se zadnji še neuporabljeni ID prevzame na mestu, brez vrzeli.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Vstavitve več vrstic naenkrat prevzamejo neprekinjeno območje.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` posreduje kličuči del; pri testiranju omogoča natančno določanje meje TTL-ja, v produkcijskem okolju pa se uporablja monotono milisekundno uro.

## Vmesniki

### Okna in koraki

- `AutoIdKey`: ustvari se s klicem `AutoIdKey::system(kind, org_id, db_id)` ali `AutoIdKey::column(org_id, db_id, table_id, col_id)`; pri zaporedju stolpca se 31-bitna številka tabele in 32-bitna številka stolpca kodirata v `seq_id`, najvišji bit pa označi sistemsko identifikacijsko polje. `from_raw(org_id, db_id, seq_id)` iz trojice, razčlenjene iz `SYS_AUTOID`, ponovno izgradi isti ključ.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` ustrezajo SQL-zaporedjem; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` ustrezajo globalnim identifikacijskim poljem klasterja.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ob hladnem zagonu je `step = 8`; če se okno znotraj TTL-ja izčrpa, je `step = (step * 2).min(max_step)`.
- Če TTL poteče, vendar okno še ni izčrpano, se preostali ID-ji zavrnejo: če niso bili uporabljeni ali so neaktivni več kot dva TTL-ja, se korak ponastavi na 8; če je bila porabljena več kot polovica, se prvotni korak ohrani, da se prepreči nihanje okoli praga; sicer se korak zmanjša za eno stopnjo z `used.next_power_of_two()`.
- Vsak prevzem se omeji z `type_max - current` in nikoli ne preseže zgornje meje tipa stolpca; ob dejanskem izčrpanju se vrne `AutoIdErr::Overflow`, SQLSTATE pa je `22003`.

### Omejeno predpomnjenje

- `BoundedAutoIdCache`: reže `hio_slab::Slab`, vstavljene dvostranske povezane sezname `u32` in indeks `ihash::HashMap`; zadetek, vstavljanje in izločitev imajo vse časovno zahtevnost O(1).
- Registracija `hio::try_register_reclaim` zmanjša zmogljivost na polovico ob pomnilniškem pritisku; `reclaim(target_cnt)` omogoča tudi ročno zmanjšanje.
- `sweep_expired(now_ms)` počisti neaktivna okna; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` se uporabljajo za razveljavitev pri ukazih DROP in oddaljenih DDL-ih, `clear()` pa počisti celotno predpomnilniško množico.
- Konkurentne dodelitve istega vročega ključa se z lokalnim `SingleFlight` združijo v en klic RPC proti shrambi, vsi čakajoči pa delijo novo okno.

### Skupine in življenjski cikel

- `alloc_batch(key, kind, count, now_ms)`: če predpomnilnik vsebuje dovolj preostanka, se območje neposredno razdeli; sicer se z enim prevzemom vzame `step.max(count.next_power_of_two()).max(count)`, kar zagotovi neprekinjeno in strogo naraščajoče območje; če preostanek tipa ni zadosten, se vrne `Overflow`, preostali ID-ji v predpomnilniku pa ostanejo na voljo za dodelitev posameznih vrstic.
- `try_rollback_last(key, allocated_id)`: povrne `next` natanko takrat, ko je ta ID še zadnja oddana vrednost v lokalnem oknu; služi za poskuse ponovne izvedbe `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: monotono pomakne vodilo shrambe navzgor in z vrnjenim vodilom sinhronizira lokalno okno; po eksplicitnem `INSERT`, `setval` ali `RESTART` ne pride do spopadov. Konec lokalnega okna se sinhronizirano dvigne do vodila, ko pa doseže zgornjo mejo tipa, se ne izvajajo več nepotrebni klici shrambi.

### Shramba

- Ključ je `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: pri `SYS_AUTOID` najprej bere in nato piše z istim `start_ts`; za manjkajočo vrstico uporabi `Assertion::NotExist`, za obstoječo pa `Assertion::Exist`; ob sporu poskuse ponovi z omejenim naključnim zamikom od 1 do 16 milisekund, največ 16-krat, ob izčrpanju pa vrne `40001`.
- `AutoIdStore::fetch_add_budget`: kličuči funkciji posreduje `TimeoutBudget` za branje, predhodno pisanje in potrditev ter pred vsakim poskusom preveri rok; ob prekoračitvi vrne `57014`.
- `MemAutoIdStore`: enonitna pomnilniška implementacija za testiranje in izvajanje na enem stroju; `pause_next_fetch()` je deterministična preskusna kljukica, ki jo ponuja izključno pomnilniška implementacija.
- `SysIdAllocator`: na podlagi istega predpomnilnika z adaptivnimi okni zagotavlja dodeljevanje za tabele, sheme, poglede, zaporedja, OID-je, številke vrstic, dokumente GIN, naloge GC in opravila DDL; vsi brezstanjski vozli delijo isto vodilno vrstico.
