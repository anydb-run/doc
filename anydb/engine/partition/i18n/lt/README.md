# anydb_partition

Deklaratyvusis „anydb" skirstymo sluoksnis.

`RANGE`, `LIST`, `HASH` ir daugiasluoksnis subskirstymas naudoja bendrą skirstinių katalogą. Kiekviena skirstinė turi savitą `phys_table_id`, todėl `DROP PARTITION` sunaikina tik vieną fizinį intervalą, o operacijos trukmė nepriklauso nuo istorinių eilučių skaičiaus.

Skirstinių apkarpymas nepriklauso nuo TiKV dar neįgyvendinto `TypePartitionTableScan`: planuotojas pirmiausia atlieka apkarpymą pagal predikatus, o tada atitinkančias skirstines išskleidžia kaip riboto lygiagretumo `Append` operacijas. Intervalų maršrutizavimas atliekamas dvinarės paieškos būdu pagal gretimas ribas, sąrašų maršrutizavimas – vienu normalizuoto tuplo paieškos žingsniu, o maišos maršrutizavimas – vienu modulio operacijos žingsniu.

Kai skirstinių apimanti `UPDATE` operacija naudoja skirtingas šaltinio ir tikslo fizines lenteles, vieno etapo commit yra draudžiamas, o operacija vykdoma per vieną Percolator transakciją. Materializuotųjų vaizdų atnaujinimą ir CDC inkrementinę priežiūrą žr. `anydb_ddl`.

## Naudojimas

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
  // Atitikus vieną skirstinę atliekamas tik vienas skenavimas; net atitikus dešimtis tūkstančių skirstinių, langas neviršija biudžeto.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Sąsajos

### Skirstinių katalogas

- `SchemeCfg`, `PartitionScheme::new`: deklaruoja skirstymo raktą, strategiją ir pagrindinės lentelės identifikatorių; konstravimo metu tikrinamas ribų plotis, tipas ir persidengimai.
- `PartitionMeta`: skirstinės pavadinimas, loginis lentelės numeris, fizinis lentelės numeris, neprivalomas `TierPolicy` persidengimas ir gyvavimo ciklo būsena.
- `PartitionDirectory::route`: maršrutizuoja pagal kiekvieno sluoksnio skirstymo raktą į lapines skirstines; naudojama `INSERT`/`UPDATE` operacijoms.
- `PartitionDirectory::prune`: atlieka apkarpymą pagal `PartPred` ir grąžina pagal intervalų tvarką surūšiuotą lapinių skirstinių sąrašą; `Detached` skirstinės automatiškai atmetamos.
- `PartitionDirectory::attach`, `create_default`: prieš pridedant naują skirstinę nuskaito esamas `DEFAULT` skirstinės eilutes ir atmeta operaciją, jei atitinka naują ribą arba aiškiai nurodytą skirstinę.
- `PartitionDirectory::set_tier_policy`: persidengia lentelės lygio strategiją pagal skirstinę; `Hash` skirstinėms draudžiamas automatinis sluoksniavimas intervalų pagrindu.
- `begin_detach`, `poll_detach`, `drop_partition`: dviejų etapų atskyrimas; pirmiausia atmetamos naujos įrašos ir laukiama, kol pasibaigs senos transakcijos šioje skirstinėje bei kiekvienoje jos submedžio lapinėje fizinėje lentelėje, o tada šios fizinės lentelės sunaikinamos; nepavykus, procedūrą galima pakartotinai kviesti.
- `PartitionDirectory::publication_identity`: kai `publish_via_partition_root` yra `true`, loginis lentelės numeris imamas iš pagrindinės lentelės, o fizinis lentelės numeris visada nurodo į lapinę skirstinę.

### Išsklaida ir tvarkingas ankstyvas sustabdymas

- `FanoutBudget`: apgaubia `kv/flow` adaptacinį langą, kurio `max_in_flight` nustato didžiausią lygiagretumo ribą viename lange.
- `AppendPlan::execute`: skenavimas įteisinamas langais, valdanti programa juose vykdo operacijas lygiagrečiai; langų skaičius auga tiesiškai didėjant skirstinių skaičiui, tačiau vienu metu vykdomų skenavimų skaičius išlieka ribotas.
- `AppendPlan::execute_stream`: baigus suformuoti kiekvieną puslapį, jis perduodamas kvičėjui vartoti, o istorinės skirstinių eilutės nesaugomos; jei grąžinamas `ControlFlow::Break`, skenavimas nedelsiant sustabdomas, tolesnės skirstinės neskenuojamos, o kiekvieno lango pradžioje tikrinamas teisinimo biudžetas.
- `OrderedAppendPlan`: jei `ORDER BY` prasideda nuo visos intervalinės skirstymo rakto dalies ir nėra likusių filtravimo predikatų, skenuojama skirstinių tvarka ir anksti sustabdoma; numatytoji skirstinė, neintervalinė strategija arba nesusiderinęs rūšiavimas automatiškai grąžina prie paprasto `Append`. Jei trumpas puslapis neišnaudojamas iki galo, tai laikoma valdančios programos sutarties pažeidimu.

### Eilučių perkėlimas tarp skirstinių

- `MovePlan`: šaltinio ir tikslo keliai, dviejų sluoksnių skirstymo raktai, sena ir nauja eilutės bei jų indeksų įrašai, taip pat unikalumo apribojimai, kuriuos reikia dar kartą patikrinti.
- `move_row`: užrakina seną eilutę ir patikrina, ar jos reikšmės sutampa su planu nurodytomis senomis reikšmėmis; ištrina seną eilutę ir jos indeksus, patikrina tikslo ribas bei unikalumo apribojimus, įterpia naują eilutę ir jos indeksus, o pagal PostgreSQL tvarką sukelia `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` bei `RETURNING` įvykius; `BEFORE UPDATE` įvykis kartu perduoda ir OLD, ir NEW reikšmes. Jei užrakintos reikšmės nesutampa, grąžinama klaida `40001`, kad nebūtų perkeltos eilutės, kurias jau pakeitė konkurentiškos operacijos.
- Kai šaltinio ir tikslo fizinės lentelės skiriasi, `MoveTxnReq::forbid_one_pc` visada yra `true`; galinė sistema vis tiek grąžina klaidą, bandant atlikti vieno etapo commit.
- `MoveHost`: transakcijos metu užrakina duomenis, skaito ir rašo eilutes bei indeksus, atlieka unikalumo patikrą ir sukelia trigerius; tai yra `!Send` valdančios programos rolė.
