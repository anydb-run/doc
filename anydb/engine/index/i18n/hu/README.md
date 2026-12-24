# anydb_index

Az anydb másodlagos indexei, klaszterezési értékei, vektorindexei és online utólagos feltöltése.

A kulcs-érték kódolás szigorúan illeszkedik a TiKV 9 `IndexScanExecutor`-éhez: az egyedi klaszterezett indexeket az `IndexValueForClusteredIndexVersion1` írja, a hagyományos indexek a kezelőt a kulcs végéhez fűzik; a PostgreSQL `NULLS DISTINCT` és `NULLS NOT DISTINCT` opciói egyaránt meghatározott szemantikával rendelkeznek. A részleges és kifejezésalapú indexeket helyben kiértékelik az írás előtt; az `INCLUDE` által lefedett oszlopok helyi értékként kerülnek tárolásra, a `KvScan` dekódolja őket, ahelyett, hogy továbbítaná őket a TiKV-nak.

A vektorindexek KV-szomszédsági listát és `VectorFloat32` bináris elrendezést biztosítanak, Mode A szerinti `[0x04, scope]` partícionálással; támogatják az L2-, koszinusz- és belső szorzat-alapú keresést. Az online indexlétrehozás az `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` állapotgépet követi, amelyből csak a `Public` állapot látható az optimalizáló számára.

## Használat

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Dekódolja vissza a kulcsoszlopokat, az `INCLUDE` oszlopokat és a kezelőt, táblavisszakeresés nélkül.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfészek

### Kulcsok és értékek

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: rögzített, nyolc bájtos `Int`; a `Common` (a Mode A összes tábláját tartalmazó) változat a `tail_len | 125 | 1 | 127 | u16_be(len)` verziózott fejlécet használja.
- `IndexSpec::entry`: az `UNIQUE NULLS [NOT] DISTINCT` alapján dönti el, hogy hozzá kell-e fűzni a kezelőt és az értékcímkét; az `IndexSpec::key_of` kizárólag a kulcsot kódolja, így törléshez és felülíró indexekhez újra felhasználható.
- Az `IndexSpec` első használatkor gyorsítótárba menti a közös kulcs-előtagot, így a további bejegyzések és a dekódolás során nem kell újra ellenőrizni az elrendezést.
- `IndexSpec::decode`: visszaállítja a kulcsoszlopokat, az `INCLUDE` oszlopokat és a kezelőt.
- `supports_tikv_index_pushdown`: `false` értéket ad vissza, ha vannak `INCLUDE` oszlopok.

### Részleges és kifejezésalapú indexek

- `ExprPlan`: a `compile_expr` kompilálja a könyvtárban tárolt bájtokból, és újrahasználja az `anydb_expr` lapos IR-je kiértékelését.
- `Maintainer::on_update`: ha a predikátum értéke `false/NULL <-> true` között vált, kizárólag a megfelelő bejegyzéseket adja hozzá vagy távolítja el.

### Vektorindexek

- `KvHnsw`: a szomszédsági sorok, vektorsorok, sírkő-sorok és egyesítendő sorok kulcsintervallumai; a Mode A hatóköréből adódóan ezek természetesen elkülönülnek egymástól.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: írás, egyesítés, síremlék és keresés; a keresés ritka gráfon határolt szomszédsággal egészül ki, nem degradál teljes vektorszkenelésbe.
- `KvHnswIndex::with_logical_prefix`: a hívó logikai előtagját használja a SQL fizikai tábla-előtag helyett, így a Valkey Search és más nem SQL motorok önálló szervezési és újrahasznosítási tartományban megoszthatják ugyanazt az implementációt.
- `KvHnswIndex::with_hnsw_params`: az első konfigurációs sor írásánál használt `M` és `EF_CONSTRUCTION` paraméterek megadása.
- `UpperLayerCache`: `BoundedLru`-alapú szomszédsági sorok olvasható pufija; találat esetén nem olvas további síremléksort, az egyesítés csak az átalakított kulcsokat érvényteleníti.

### Online visszatöltés

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: állapot alapján dönt el, hogy karossza-e az írásokat és törléseket.
- `write_reorg_batch`: korlátozott számú historikus bejegyzés írása egy TiKV tranzakcióban; ha az egyfázisú kötés `one_pc_commit_ts`-t ad vissza, közvetlenül befejeződik, nem küld pótlólagos `Commit`-et. A kétfázisú kötés a `min_commit_ts` és a `tso` nagyobbikát veszi, kötés-hibakor a zárok legjobb tudás szerint visszavonhatók. A `NULLS DISTINCT` leértékelt bejegyzésekhez nem kapcsolódik többé `Assertion::NotExist`, a duplikált visszatöltés nem tévesen jelzi egységségi ütközést.
