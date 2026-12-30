# Tvarkytų raktų histograma

`ord_histogram` apdoroja tvarkomus raktus. Viena surikiavimo eiga suteikia kiekvieno rakto dažnį, pradinę poziciją ir koreliacijos koeficientą tarp rakto reikšmės bei jo tvarkos, taip pat leidžia sukurti histogramą pagal skirtingą dėžių skaičių. Tinka baitų sekoms, sveikiesiems skaičiams ir sudėtiniams raktams.

## Naudojimas

Identiški raktai visada patenka į tą pačią dėžę. Net jei populiarus raktas persikloja su tiksline dėžės riba, jo dažnis išsaugomas visiškai.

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

## Vertinimo metodai

- `Ranked::new` surikiuoja raktus, o esant lygiavertiams raktams skaičiuoja vidutinę rangą. Tame pačiame buferiuje sutraukia dažnius, grupėmis sumuoja kovariaciją. Tuščios imties ir konstantos koreliacijos koeficientas pagal susitarimą lygus vienetui.
- `histogram` pagal likusių eilučių skaičių ir dėžių skaičių koreguoja tikslą, kiekvienoje dėžėje išlaikydamas bent vieną skirtingą raktą. Kiekvienoje dėžėje registruojami abu kraštiniai raktai ir jų dažniai, kumuliacinis eilučių skaičius ir dėžėje esančių skirtingų reikšmių skaičius.
- `selectivity_eq` dvejetainio paieskos metodu nustato dėžę. Dėžių kraštinių taškų dažniai yra tikslūs, o tarpai tarp dėžių grąžina nulį. Kitiems raktams dėžėje naudojamas vidutinis dažnis, apskaičiuotas pašalinus abu kraštinius taškus, todėl neegzistuojantys raktai gali būti įvertinti per didelėmis reikšmėmis.
- `selectivity_range` per `Bound` atskiria atvirąsias ir uždarąsias intervalas, o sprendinys gaunamas atlikus dvi dvejetainio paieskos operacijas. Visos dėžės ir žinomi kraštiniai taškai skaičiuojami pagal faktinį eilučių skaičių. Kai raktai turi tik tvarkos informaciją, neįmanoma nustatyti atstumų dėžės viduje; kai nežinoma viena riba, naudojama vidutinė vidinė ranga, o dvi skirtingos ribos, esančios toje pačioje dėžėje, įvertinamos pagal tolygiai pasiskirsčiusių pozicijų tikėtiną atstumą. Posvyriams arba siauriems intervalams reikėtų didinti dėžių skaičių arba išlaikyti tiksliąsius skaičiavimus.

## Atmintis ir sudėtingumas

Imties surikiavimas užtrunka O(n log n), o surikiavus, dėžės suskirstomos tiesiškai pagal skirtingų raktų skaičių. Histograma kopijuoja tik kraštinius raktus, todėl užklausos užtrunka O(log b), kur b – dėžių skaičius. `into_counts` perduoda surikiavimo buferį. `retain_frequent` pirmiausia atrenka, o paskui surikiuoja, išlaikydama prefiksą, surikiuotą mažėjančia dažnio tvarka, o to paties dažnio raktus – didėjančia tvarka. Abi operacijos išlaiko pradinę talpą; ilgą laiką išlaikant nedidelius rezultatus, talpą galima prireikus sumažinti.

## Jau aggreguoti dažniai

Jei raktams jau priskirti griežtai didėjantys teigiami sveikieji dažniai, histogramą galima tiesiogiai sukurti naudojant `Histogram::from_counts`. Laikas didėja tiesiškai pagal skirtingų raktų skaičių ir nėra išskleidžiamas pagal svorius. Netvarkinga tvarka, pasikartojantys raktai, nulinis svoris arba bendro skaičiaus perpildymas grąžina `None`.

`compact_counts` vietoje sujungia gretimų raktų svorius į didžiausią grupės raktą, todėl tinka riboto diapazono statistikos saugojimo apimčiai mažinti. Kai talpa didesnė nei vienas, išlaikomi mažiausias ir didžiausias raktai, o bendras svoris lieka nepakitęs. Grąžinama vertė yra didžiausia šiame sujungimo etape įvesta kumuliacinių eilučių paklaida. Atliekant kelis suspaudimus, reikia kaupti paklaidos viršutinę ribą. Suspaustų svorių negalima naudoti kaip tikslių atskirų raktų dažnių.
