# anydb_index

anydb antriniai indeksai, klasterizuotos reikšmės, vektoriniai indeksai ir tiesioginis papildymas.

Rakto ir reikšmės kodavimas griežtai atitinka TiKV 9 `IndexScanExecutor`: unikalus klasterizuotas indeksas įrašomas į `IndexValueForClusteredIndexVersion1`, o paprastame indekse rankena prijungiama prie rakto galo; PostgreSQL `NULLS DISTINCT` ir `NULLS NOT DISTINCT` turi aiškiai apibrėžtą semantiką. Daliniai ir išraiškų indeksai prieš įrašant įvertinami lokaliai, o `INCLUDE` apimami stulpeliai saugomi kaip lokali reikšmė, kurią iškoduoja `KvScan`, o nenukeliama į TiKV.

Vektorinis indeksas teikia KV kaimynystės lentelę ir `VectorFloat32` dvejetainį išdėstymą, skirsto pagal Mode A `[0x04, scope]` ir palaiko L2, kosinusinį bei skaliarinio sandaugos paiešką. Tiesioginiam indekso kūrimui naudojama `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` būsenų mašina; optimizatoriui matoma tik `Public` būsena.

## Naudojimas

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

  // Iškoduojami rakto stulpeliai, `INCLUDE` stulpeliai ir rankena, nereikia grįžti į lentelę.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Sąsajos

### Raktas ir reikšmė

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` užima fiksuotus aštuonis baitus; `Common` (apimantis visas Mode A lenteles) naudoja versijuotą antraštę `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: pagal `UNIQUE NULLS [NOT] DISTINCT` nusprendžia, ar prijungti rankeną ir reikšmės žymą; `IndexSpec::key_of` koduoja tik raktą, jį pakartotinai naudojant trinties ir indekso perdengimo operacijoms.
- Pirmą kartą naudojant `IndexSpec` iš anksto įsimenamas bendras rakto priešdėlis, todėl tolesnių įrašų ir dekodavimo metu išdėstymas nebevaldomas pakartotinai.
- `IndexSpec::decode`: atkuria rakto stulpelius, `INCLUDE` stulpelius ir rankeną.
- `supports_tikv_index_pushdown`: esant `INCLUDE` stulpeliams, grąžina `false`.

### Daliniai indeksai ir išraiškų indeksai

- `ExprPlan`: iš kataloge esančių baitų kompiliuojamas naudojant `compile_expr` ir pakartotinai naudoja `anydb_expr` plokščią IR vertinimą.
- `Maintainer::on_update`: kai predikatas kinta tarp `false/NULL <-> true`, pridedami arba pašalinami tik atitinkami įrašai.

### Vektoriniai indeksai

- `KvHnsw`: kaimynystės eilučių, vektorinių eilučių, kapo žymių eilučių ir sujungimui laukiančių eilučių rakto intervalai; Mode A apimtis juos natūraliai izoliuoja.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: įrašymas, sujungimas, kapo žymos ir paieška; paieška retame grafe papildoma riboto kaimynystės regionu, todėl nenusileidžia iki visiško vektorinių duomenų nuskaitymo.
- `KvHnswIndex::with_logical_prefix`: pakeičia SQL fizinės lentelės priešdėlę kviečiančiosios šalies logine priešdėliu, kad Valkey Search ir kiti nesesiniai varikliai galėtų bendrai naudoti tą pačią implementaciją atskiruose organizavimo ir išteklių atkūrimo domenuose.
- `KvHnswIndex::with_hnsw_params`: nurodo `M` ir `EF_CONSTRUCTION`, naudojamus pirmojo įrašymo konfigūracijos eilutei.
- `UpperLayerCache`: kaimynystės eilučių tik skaitymo talpykla, pagrįsta `BoundedLru`; pataikius į talpyklą kapo žymių eilučių papildomai neskaitoma, o sujungimas invaliduoja tik perrašytus rakto elementus.

### Tiesioginis papildymas

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: pagal būseną nusprendžia, ar prižiūrėti įrašymus ir trintį.
- `write_reorg_batch`: vienoje TiKV transakcijoje įrašo ribotą skaičių istorinių įrašų; jei pirmojo etapo įteisinimas grąžina `one_pc_commit_ts`, procesas baigiamas iškart, papildomo `Commit` nesiunčiant. Dviejų etapų įteisinimui pasirenkama didesnė reikšmė tarp `min_commit_ts` ir `tso`; jei įteisinimas nepavyksta, užraktai stengiamasi atšaukti. `NULLS DISTINCT` pažeminti įrašai nebesuteikia `Assertion::NotExist`, todėl pakartotinis papildymas klaidingai nenustato unikalumo konflikto.
