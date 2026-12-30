# anydb_ddl

anydb online DDL ir materializuotų vaizdų atnaujinimo sluoksnis.

`DdlJob` pagal `hash64(org_id)` pasiskirsto keliais `SYS_DDL_JOB` segmentais; skirtingų organizacijų `CREATE`, `ALTER`, `DROP` operacijos eina atskirais raktų kanalais – nėra nei globalaus rakto, nei karštų eilučių.

`TRUNCATE` ir `DROP TABLE` vienoje katalogo transakcijoje maino fizinį lentelės numerį arba apimtį, pašalina lentelės aprašą ir į GC eilę įrašo senus eilučių intervalus bei visus indeksų intervalus. Intervalų naikinimą valdo kiekvieno Keyspace `GcCoordinator`: `unsafe_destroy_range` kviečiama tik kai PD API v2 GC saugus taškas ir paslaugos saugus taškas abu pervažiuoja `drop_ts`, todėl priekinio plano laikas nepriklauso nuo lentelės dydžio.

`CREATE INDEX` vykdoma per keturis etapus – `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: nuo `WriteOnly` nauji rašymai aptarnauja indeksą, `WriteReorg` metu ribotose transakcijose perkeliama egzistuojanti eilučių duomenų, tik `Public` bus matomas optimizatoriui, o kiekvieno etapo progresas užrašomas į `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstanta>` atnaujina tik `ColumnMeta::default_val` ir didina `table_version`; skaitymo pusė stulpelį papildomą pagal numatytąją reikšmę, skenuoti nereikia. `random()`, sekos ir kitos kintamos numatytosios reikšmės keičiamos į riboto kiekio partijų atgalinį perkėlimą.

`ALTER TABLE` tikraškai rašo katalogo aprašą ir OID žemėlapį, fizinio lentelės numerio ar apimties keitimas draudžiamas; fizinės tapatybės keitimas turi būti atliktas per `TRUNCATE`.

Dalinamą Region naudojantys Mode A lentelės naudoja `StaleRead(target_ts)` su transakciniu skirtumo rašymu – Region nešaldomas; tik išskirtinė fizinė lentelė, gavus administratoriaus leidimą ir kai `target_ts >= gc_safe_point`, naudoja Region lygio atgalinį grįžimą.

Materializuoti vaizdai palaiko atomišką visos lentelės pakeitimo atnaujinimą bei konkurencinį atnaujinimą, remiantis unikalaus rakto išoriniu jungtimi. Konkurencinis atnaujinimas puslapiais skaito abiejų snapšotų turinį pagal unikalų raktą, ribotose transakcijose pateikia minimalų skirtumą ir nei vieno snapšo visuma į atmintį nepilama. CDC inkrementinė priežiūra priima tik algebrškai prižiūrimus užklausus ir naudoja `SYS_IVM_LEASE` vieno rašytojo nuomą, kad kontroliuotų daugmazinius atnaujinimus.

Visi katalogo rašymai ir jų `commit_ts` pateikiami toje pačioje transakcijoje; struktūriniai pokyčiai ir DML, kuriuos pastebi CDC, griežtai išdėstomi pagal pateikimo tvarką.

## Naudojimas

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // To paties organizmo DDL vykdoma sekvenciškai, kiti segmentai neįtakojami.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfeisai

### Segmentų eilės

- `DdlQueue::new`, `shard_of`: organizacija pagal hash funkciją priskiriama fiksuotam segmentui.
- `DdlQueue::submit`, `next`, `pending`, `complete`: užduočių rašymas, skaitymas ir šalinimas segmente.
- `DdlQueue::try_lease`: vieno segmento nuoma; skirtingi segmentai gali būti nuomojami vienu metu.

### Lentelės perkūrimas ir atgavimas

- `DdlExecutor::truncate_table`: Mode B priskiria naują fizinį lentelės numerį, Mode A perkelia apimtį, grąžina GC užduotį senam intervalui.
- `DdlExecutor::drop_table`: pašalina lentelės aprašą ir OID žemėlapį, registruoja visus intervalus.
- `DdlExecutor::alter_table`: didina lentelės versiją ir atomiškai pereina aprašą bei OID žemėlapį; fizinės tapatybės keitimas atmestinas.
- `DdlExecutor::create_index`: online indekso kūrimas, grąžina galutinį aprašą, atgalinio perkėlimo eilučių skaičių, `job_id` ir segmentą; nesėkmingo atvejo užduotis žymima kaip `Failed`, o jau pateikta etapai gali būti tęsiami pagal tai.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` ir `TRUNCATE` pateikimo metu atitinkamos lentelės loginis baitų skaitiklis nulinamas, apskaitos pusė nereikia laukti nuokrypio suderinimo.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: intervalai šalinami tik kai saugus taškas pervažiuoja `drop_ts`.
- `GcQueue::acquire_lease`: palyginant ir rašant katalogo eilutę gaunama ar atnaujinama nuoma; konkurencinio varžymosi atveju sėkmingas tik vienas branduolis, pasenusi nuoma apsaugoma didesniu `lease_epoch`.
- `prefix_next`, `table_range`: intervalo viršutinė riba be persikėlimo, kai `i64::MAX` baigiasi `b'u'`.

### Stulpeliai ir atkūrimas

- `DdlExecutor::add_column`: konstantinė numatytoji reikšmė tiesiog rašoma į katalogą; kintama numatytoji reikšmė grąžina `BackfillJob`.
- `DdlExecutor::run_backfill`: pagal vietinę Region talpyklą skaidomos skenuojamos užduotys, ribotose partijose perrašoma egzistuojančios eilutės; užklausos turi `not_fill_cache` ir `internal_ddl` šaltinį, rašymo konflikto atveju sumažinama partija ir kartojama, tarp ciklų bendradarbiaujama ir leista atidėti iškvietimą, visuma apribojama `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: `StaleRead` skenuojimas su skirtumo rašymu, eilutės ir visi antriniai indeksai atstatomi toje pačioje transakcijoje, Region nešaldomas.
- `DdlExecutor::flashback_isolated`: patikrinus administratoriaus leidimą ir saugų tašką kviečiama `RegionFlashbackHook`.
- `load_table`: pagal katalogo objekto raktą skaitomas naujausias lentelės aprašas.

### Materializuoti vaizdai ir inkrementinė priežiūra

- `MatView`: vaizdo identifikatorius, pavadinimas, matoma fizinė lentelė, monotoniškas atnaujinimo skaičius, ar yra užpildyta ir kandidatinių unikalių indeksų sąrašas; `MatView::new` sukuria užpildytą vaizdą, `MatView::new_without_data` – neužpildytą.
- `UniqueIndex`, `UniqueIndexSpec`: konkurenciniam atnaujinimui reikalingas unikalaus indekso aprašas; skirtumo derinimui tinka tik galiojantys, ne daliniai, ne vėluojantys, ne reiškininiai paprastų stulpelių unikalūs indeksai.
- `validate_concurrent`: atmeta neužpildytą vaizdą arba konkurencinį atnaujinimą be tinkamo unikaliojo indekso, grąžina `55000`.
- `refresh_full`: atomiškai pakeičia `phys_table_id`, senos lentelės intervalą perduoda `DestroyHost` vėlesniam atgavimui ir perkelia atnaujinimo skaičių.
- `refresh_concurrently`: pagal unikalųjį raktą puslapiu skaitomi senas ir naujas momentinis vaizdas, minimalūs skirtumai įteisinami riboto masto transakcijoje; `begin_refresh` pirmiausia užima atvaizdžiui priskirtą atnaujinimo barjerą, antrasis lygiagretus atnaujinimas iškart gauna `RefreshEpochChanged`; jei procesas nutrūksta viduryje, barjeras atleidžiamas, atvaizdis pažymimas kaip reikalaujantis pilno perkrovimo, kad matoma lentelė neliktų nepažymėtos pusiau atnaujintos būsenos.
- `MatViewHost`: šeimininko komponentas, atsakingas už lentelės keitimą, bendrą skaitymo laiko žymą, momentinių vaizdų skenavimą puslapiais, skirtumų taikymą viena transakcija, atnaujinimo barjero užėmimą ir jo atleidimą nepavykus; taikant skirtumus būtina patikrinti `expected_phys_table_id` ir `expected_refresh_epoch`.
- `ViewShape`, `action_for`: nustato, ar užklausą galima palaikyti inkrementaliai; filtravimas ir projekcija vienoje lentelėje, riboti pagrindinių ir išorinių raktų vidiniai sujungimai bei `COUNT`/`SUM`/`AVG` generuoja `Delta`, o kitais atvejais grįžtama prie pilno atnaujinimo.
- `ivm_lease_key`: inkrementaliojo palaikymo nuoma saugoma `SYS_IVM_LEASE`; raktą sudaro organizacija, duomenų bazė ir atvaizdis.
- `acquire`, `renew`, `mark_applied`, `release`: nuoma palaikoma palyginimo ir rašymo būdu; `acquire` atmeta nulinio savininko sargybinius (grąžina `22023`), pasibaigusią nuomą perima didesnio epocho numeris, o senasis rašytojas kitos rašymo operacijos metu užblokuojamas barjeru.
