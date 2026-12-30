# anydb_index

anydb-i teisese indeksid, klasterväärtused, vektorindeksid ja reaalajas tagasitäitmine.

Võtme-väärtuse kodeerimine on rangelt kooskõlas TiKV 9 `IndexScanExecutor`-i-ga: unikaalse klastriindeksi korral kirjutatakse väärtus `IndexValueForClusteredIndexVersion1`-i, tavalise indeksi korral lisatakse käsitleja võtme lõppu ning PostgreSQL-i `NULLS DISTINCT` ja `NULLS NOT DISTINCT` omavad mõlemad kindlat semantikat. Osalised indeksid ja väljendipõhised indeksid hindatakse kirjutamise eel kohapeal; `INCLUDE`-iga kaetud veerud salvestatakse kohalike väärtustena ning neid dekodeerib `KvScan`, ilma et need allapoole TiKV-le edastataks.

Vektorindeks pakub KV-naabrusloendit ja

## Kasutamine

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

  // Dekodeeri tagasi võtmesamad, INCLUDE samad ja käsitle, tagasilükkumist tabelisse ei ole vaja.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Liides

### Võtmed ja väärtused

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fikseid kaheksat baati; `Common` (kõiki Mode A tabeleid sisaldades) kasutab versioonitud pead `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` alusel otsustatakse, kas lisada käsitle ja väärtuse märk; `IndexSpec::key_of` kodeerib ainult võtme, et seda saaks kasutada kustutamisel ja kattedeksi taaskasutamisel.
- `IndexSpec` esimese kasutamise korral salvestab jagatud võtmeprefiksi mälu, edasised kirjed ja dekodeerimine ei korrata asendi kontrollimist.
- `IndexSpec::decode`: taastab võtmesamad, `INCLUDE` samad ja käsitle.
- `supports_tikv_index_pushdown`: kui `INCLUDE` samas on olemas, tagastab `false`.

### Osaindekised ja avaldisteindeksid

- `ExprPlan`: `compile_expr` kompiloorib kataloogis olevad baasid, taaskasutades `anydb_expr` tasase IR hindamise.
- `Maintainer::on_update`: kui predikaat muudab väärtust vahemikus `false/NULL <-> true`, lisatakse või eemaldatakse ainult vastavad kirjed.

### Vektorigindeksid

- `KvHnsw`: naabrite, vektorite, kübrite ja ootel ühendamiskujude võtmepiirkonnad; Mode A vahemik on loomult isoleeritud.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: kirjutamine, ühendamine, kübrite märgistamine ja otsing; otsing täidab hõredal graafil piiratud naabruses, ei taandu täielikuks vektori skannimiseks.
- `KvHnswIndex::with_logical_prefix`: asendab SQL füüsilise tabeli prefiksi kutsuja loogilise prefiksiga, et Valkey Search ja teised mittesQL-i mootorid saaksid iseseisvates organiseerimis- ja taastluspiirkondades sama teostust jagada.
- `KvHnswIndex::with_hnsw_params`: määrab esimesel seadistusrida kirjutamisel kasutatavad `M` ja `EF_CONSTRUCTION`.
- `UpperLayerCache`: `BoundedLru` põhine naabrite ridade ainult lugemise mälu; kassusel ei loeta kübrite rida lisakorda, ühendamine kehtitab ainult muudatud võtmed.

### Veebis täitmine

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: oleku põhjal otsustatakse, kas säilitada kirjutamist ja kustutamist.
- `write_reorg_batch`: kirjutab ühes TiKV tehingus piiratud hulga ajaloolisi kirjeid; kui ühefaasiline commit tagastab `one_pc_commit_ts`, lõpetatakse kohe ilma `Commit`i saatmata. Kaksfaasilisel commutil võetakse `min_commit_ts` ja `tso` suurem väärtus, ebaõnnestumisel püütakse lukke tagasi tõmmata. `NULLS DISTINCT` alandatud kirjete juures ei lisata enam `Assertion::NotExist`, korduv täitmine ei teki valesti ainukesisalduse konflikti.
