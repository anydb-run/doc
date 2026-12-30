# anydb_index

anydb:n toissijaiset indeksit, klusteroidut arvot, vektorindeksit ja online-täydennys.

Avain-arvo-koodaus on täysin yhteensovitettu TiKV 9:n `IndexScanExecutor`-toteutuksen kanssa: ainutlaatuisissa klusteroiduissa indekseissä kirjoitetaan muotoon `IndexValueForClusteredIndexVersion1`, tavallisissa indekseissä handle liitetään avaimen loppuun, ja PostgreSQL:ssä sekä `NULLS DISTINCT`n että `NULLS NOT DISTINCT`n merkitys on määritelty. Osittaiset indeksit ja lausekeindeksit lasketaan paikallisesti ennen kirjoitusta; `INCLUDE`-kent

Vektorindeksi tarjoaa KV-naapurustotaulun ja `VectorFloat32`-binäärivirityksen, jaoteltuna Mode A:n `[0x04, scope]`-vyöhykkeiden mukaan, ja tukee L2-, kosini- ja sisätulohakua. Online-indeksoinnissa käytetään tilakoneita `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, ja vain `Public` on optimoijalle näkyvä.

## Käyttö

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

  // Dekodoi avainvälit, INCLUDE-välit ja käsitteet takaisin, ei tarvitse hakea taulusta.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Rajapinta

### Avaimet ja arvot

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` kiinteästi kahdeksaa tavua; `Common` (mukaan lukien kaikki Mode A -taulut) käyttää versionoitua otsikkoa `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT`-määräyksen mukaan päätetään, lisätäänkö käsite ja arvomerkki; `IndexSpec::key_of` koodaa vain avaimen, poiston ja päällystindeksin uudelleenkäyttöön.
- `IndexSpec` väliinneyttää jaetun avainetuliiton ensikäytössä; myöhemmät komennot ja dekodointi eivät toista virityksen tarkistusta.
- `IndexSpec::decode`: Palauttaa avainvälit, `INCLUDE`-välit ja käsitteet.
- `supports_tikv_index_pushdown`: Palauttaa `false`, jos `INCLUDE`-väliä on olemassa.

### Osaindeksi ja lausekeindeksi

- `ExprPlan`: Käännetty `compile_expr`:llä hakemistoon tallennetuista tavuista; käyttää uudestaan `anydb_expr`:n litteän IR-arvotuksen.
- `Maintainer::on_update`: Kun predikaatti muuttuu `false/NULL <-> true` välillä, ainoastaan vastaavia kohtia lisätään tai poistetaan.

### Vektorindeksi

- `KvHnsw`: Naapurustorivien, vektoririvien, hautakivien ja yhdistettävän jonon avainväli; Mode A:n alueet eristyvät luonnostaan.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: Kirjaus, yhdistäminen, hautakivet ja haku; haku täydentää rajatulla naapurustolla harvalla graafilla, ei heilu koko vektorikannan skannaukseksi.
- `KvHnswIndex::with_logical_prefix`: Korvaa kutsujan looginen etuliite SQL-fyysisen taulun etuliitteen, jotta Valkey Search ja muut ei-SQL-moottorit voivat jakaa saman toteutuksen itsenäisellä organisaatio- ja palautusalueella.
- `KvHnswIndex::with_hnsw_params`: Määrittää ensimmäiselle asetusrivin kirjoitukselle käytettävät `M` ja `EF_CONSTRUCTION`.
- `UpperLayerCache`: `BoundedLru`:hin perustuva vain lukuun tarkoitettu naapurustorivien välimuisti; osumassa ei lukea hautakiviä erikseen, yhdistäminen mitätöi vain muokatut avaimet.

### Online-täyttö

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: Tilan mukaan päätetään, ylläpidetäänkö kirjoituksia ja poistoja.
- `write_reorg_batch`: Kirjoittaa rajatun määrän historiaan liittyviä kohtia yhden TiKV-transaktion sisällä; yhden vaiheen commit palauttaessaan `one_pc_commit_ts` lopettaa suoraan ilman erillistä `Commit`:iä. Kaksivaiheisessa commitissa otetaan `min_commit_ts`:n ja `tso`:n suurempi arvo, commitin epäonnistuessa pyritään kumoamaan lukot. `NULLS DISTINCT`-alennetuissa kohdissa ei enää liiteta `Assertion::NotExist`:iä, toistuva täyttö ei tuota virheellistä uniikkuuskonfliktia.
