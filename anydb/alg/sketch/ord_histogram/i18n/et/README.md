# Järjestatud võtmete histogramm

`ord_histogram` töötleb järjestatavaid võtmeid. Ühe järjestamise käigus määratakse iga võtme sagedus, algne asukoht ja võtmejärjestusega seotud korrelatsioonikoefitsient; toetab ka histogrammi koostamist erineva kastide arvuga. Sobib baidijadade, täisarvude ja liitvõtmete jaoks.

## Kasutamine

Sama võti jääb alati samasse kasti. Isegi kui populaarne väärtus ületab sihtkastide piiri, säilib selle sagedus täielikult.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Hinnangumeetodid

- `Ranked::new` järjestab võtmed; samasid võtmeid esitatakse keskmise järjestusnumbriga. Sagedused surutakse kokku ühes puhveris ja kovariatsioon liidetakse rühmade kaupa. Tühja valimi ja konstantse muutuja korrelatsioonikoefitsiendiks võetakse kokkuleppeliselt üks.
- `histogram` kohandab sihtmärki järelejäänud ridade ja kastide arvu põhjal, nii et igasse kasti jääb vähemalt üks erinev võti. Iga kastis registreeritakse mõlema otsa võtmed ja sagedused, kumulatiivne ridade arv ning kastis olevate erinevate väärtuste arv.
- `selectivity_eq` lokaliseerib kastid binaarotsinguga. Kastide piiride sagedused on täpsed; kastide vahelised vapid tagastavad nulli. Kastis olevate teiste võtmete puhul kasutatakse kahe piirväärtuse eemaldamise järel saadud keskmist sagedust, mistõttu võib olematute võtmete sagedust üle hinnata.
- `selectivity_range` eristab `Bound` abil avatud ja suletud vahemikke; lahenduse saab leida kahe binaarotsinguga. Täiskastid ja teadaolevad piirid arvutatakse tegeliku ridade arvu põhjal. Kui võtmetel on ainult järjestus, ei saa kastisiseseid vahemaid tuletada; ühe tundmatu piiri korral võetakse kasutusele sisemine keskne järjestusnumber, ning kui kaks erinevat piiri jäävad samasse kasti, hinnatakse oodatavat ulatust ühtlase jaotuse alusel. Kallutatud või kitsaste vahemike korral tuleks kastide arvu suurendada või säilitada täpsed arvutused.

## Mälu ja keerukus

Valimi järjestamine võtab aega O(n log n); pärast järjestamist jaotatakse andmed lineaarselt erinevate võtmete arvu järgi kastidesse. Histogramm kopeerib ainult piirivõtmed ning päring võtab aega O(log b), kus b on kastide arv. `into_counts` annab järjestamispuhvri üle. `retain_frequent` valib esmalt ja järjestab seejärel, säilitades eesliite sageduse järgi kahanevas ning sama sagedusega võtmete puhul tõusvas järjekorras. Mõlemad säilitavad algse mahutavuse; väikese tulemuse pikaajaliseks hoidmiseks saab seda vajaduse korral vähendada.

## Juba agregeeritud sagedused

Kui võtmete jaoks on juba olemas rangelt kasvavate täisarvuliste sagedustega andmed, saab histogrammi otse konstrueerida funktsiooniga `Histogram::from_counts`. Selle kulu kasvab lineaarselt erinevate võtmete arvuga ega laiene kaalude põhjal. Järjestamata, korduvate võtmete, nullkaalude või summa üleujutuse korral tagastatakse `None`.

`compact_counts` ühendab kohapeal külgnevate võtmete kaalud rühma suurima võtme alla; sobib piiratud ulatusega statistika salvestusmahu vähendamiseks. Kui mahutavus on suurem kui üks, säilitatakse minimaalne ja maksimaalne võti ning kaalude summa jääb samaks. Tagastatud väärtus on selle ühendamistsükli käigus tekkinud suurim kumulatiivne ridade arvu viga. Mitme tihendamise korral tuleb vigade ülempiiri kumulatiivselt arvestada. Pärast tihendamist ei saa kaalusid kasutada üksikute võtmete täpsete sagedustena.
