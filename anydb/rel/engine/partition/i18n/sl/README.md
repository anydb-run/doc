# anydb_partition

Deklarativen sloj razdeljevanja v anydb.

`RANGE`, `LIST`, `HASH` in večstopnjevno podrazdeljevanje skupno uporabljajo en sam imenik razdelkov. Vsak razdelek ima samostojen `phys_table_id`; `DROP PARTITION` uniči le en fizični interval, čas izvedbe pa ni odvisen od števila zgodovinskih vrstic.

Odstranjevanje razdelkov ni odvisno od še neizvedenega `TypePartitionTableScan` v TiKV: planer najprej odstrani po predikatih, nato pa zadete razdelke razširi v omejeno vzporedno `Append`. Usmerjanje po območju je binarno iskanje po zaporednih mejah, usmerjanje po seznamu je eno iskanje normaliziranega tupla, usmerjanje po zgoščenju pa eno iskanje po modulu.

Medrazdelkovni `UPDATE` ob razliki med izvirno in ciljno fizično tabelo prepoveduje enofazno potrjevanje in vedno uporablja eno samo Percolator transakcijo. Osveževanje materializiranih pogledov in inkrementalno vzdrževanje CDC glejte v `anydb_ddl`.

## Uporaba

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Ko se zadene en razdelek, se pošlje le eno skeniranje; ko se zadene več kot deset tisoč razdelkov, okno še vedno ne presega proračuna.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Vmesnik

### Imenik razdelkov

- `SchemeCfg`, `PartitionScheme::new`: deklaracija ključa za razdeljevanje, strategije in identitete korenske tabele; ob konstrukciji preveri širino mej, tipe in prekrivanja.
- `PartitionMeta`: ime razdelka, logična številka tabele, fizična številka tabele, izbirna nadomestitev `TierPolicy` in stanje življenjskega cikla.
- `PartitionDirectory::route`: usmerjanje na listni razdelek po ključu za razdeljevanje na vsaki stopnji, za uporabo s `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: odstranjevanje po `PartPred`, vrne seznam listnih razdelkov v vrstnem redu območij; `Detached` razdelki so samodejno izpuščeni.
- `PartitionDirectory::attach`, `create_default`: pred dodajanjem novega razdelka skeniranje obstoječih vrstic v razdelku `DEFAULT`; ob zadetju nove meje ali izrecnega razdelka zavrne.
- `PartitionDirectory::set_tier_policy`: nadomestitev tabelne strategije po razdelkih; `Hash` razdelki zavrnejo samodejno razdeljevanje po območjih.
- `begin_detach`, `poll_detach`, `drop_partition`: dvofazni odklop; najprej zavrnejo nove zapise in čakajo, da se stare transakcije izpraznijo za vsako listno fizično tabelo pod tem razdelkom in njegovim poddrevesom, nato uničijo te fizične tabele; ob neuspehu je klic mogoče ponoviti.
- `PartitionDirectory::publication_identity`: ko je `publish_via_partition_root` resnično, logična številka tabele prevzame korensko tabelo, fizična številka tabele pa vedno kaže na listni razdelek.

### Razvejanje in urejena zgodnja ustavitev

- `FanoutBudget`: ovojnica za adaptivno okno v `kv/flow`, `max_in_flight` določa zgornjo mejo vzporednosti za posamezno okno.
- `AppendPlan::execute`: oddaja skeniranja po oknih, gostitelj vzporedno izvaja znotraj okna, število oken raste linearno s številom razdelkov, medtem ko število skeniranj v teku ostaja omejeno.
- `AppendPlan::execute_stream`: ob koncu vsake strani jo takoj izroči kličočemu za porabo, ne hrani zgodovinskih vrstic razdelkov; ko povratni klic vrne `ControlFlow::Break`, takoj preneha, ne skenira več naslednjih razdelkov in na začetku vsakega okna preveri proračun stavka.
- `OrderedAppendPlan`: ko `ORDER BY` začenja s popolnim ključem razdeljevanja po območjih in ni preostalih predikatov za filtriranje, skeniranje poteka v vrstnem redu razdelkov s predčasnim zaključkom; privzeti razdelek, neobmočna strategija ali neusklajeno urejanje samodejno povrne navadni `Append`. Neporavnavana krajša stran velja za kršitev gostitelja.

### Medrazdelkovni premik vrstic

- `MovePlan`: izvirna in ciljna pot, dvojni ključ za razdeljevanje, stara in nova vrstica s svojimi indeksi ter unikatne omejitve, ki zahtevajo ponovno preverjanje.
- `move_row`: zaklene staro vrstico in preveri, da njene vrednosti ustrejajo vrstici v načrtu, izbriše staro vrstico in indekse, preveri ciljne meje in unikatne omejitve, vstavi novo vrstico in indekse ter v vrstnem redu PostgreSQL-a sproži `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` in `RETURNING`; dogodek `BEFORE UPDATE` vsebuje vrednosti OLD in NEW. Če zaklenjene vrednosti ne ustreza, vrne `40001`, da prepreči premik vrstice, ki jo je vzporedno spremenil.
- Ko se izvirna in ciljna fizična tabela razlikujeta, je `MoveTxnReq::forbid_one_pc` vedno resnično; strežnik ob enofaznem potrjevanju še vedno vrne napako.
- `MoveHost`: vloga gostitelja `!Send` za zaklepanje znotraj transakcije, branje in pisanje vrstic ter indexov, preverjanje unikatnosti ter sprožilcev.
