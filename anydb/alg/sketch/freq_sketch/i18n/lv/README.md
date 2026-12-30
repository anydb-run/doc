# Plūsmas biežuma novērtēšana

`freq_sketch` izmanto fiksētu atmiņas apjomu, lai novērtētu baitu atslēgu parādīšanās reizes. Sākotnējās atslēgas nav jāglabā; atbalstāta ir vienreizēja ierakstīšana ar parādīšanās reižu skaitu, kā arī dažādu fragmentu ar vienādu konfigurāciju apvienošana.

## Lietošana

Piemērs parāda, kā saskaitīt vienas un tās pašas preces parādīšanās reizes divos fragmentos.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametru izvēle

- `Sketch<W, D>` sastāv no D rindām, kurās katrā ir W nesignālu skaitītāji; tas aizņem 4 × W × D baitus skaitīšanas atmiņā. Rindu platībai jābūt veselai pakāpei, kas ir lielāka par vienu, bet rindu skaitam — pozitīvam. Visu rindu indeksu kopējais apjoms nedrīkst pārsniegt 64 bitus, un izmērs tiek pārbaudīts kompilācijas laikā.
- `add` un `estimate` atslēgai aprēķina tikai vienu hašu. Katrā rindā slota izvēlei izmanto savstarpēji nepārklājošos bitu segmentus, bet vaicājumā tiek ņemts mazākais skaitījums visās rindās. Hašu sadursmes var padarīt rezultātu pārvērtētu. Fiksēta rindu skaita gadījumā platības palielināšana parasti samazina sadursmes.
- `add_hash` un `estimate_hash` izmanto jau esošu vienmērīgu hašu. Secīgi numurētus vērtījumus nevar tieši izmantot kā hašus. Visiem fragmentiem, vaicājumiem un atjauninājumiem jāizmanto vienāda kodēšana, hašēšanas algoritms un sēklas vērtība.
- `merge` summē vērtības pa slotām, tāpēc vienas un tās pašas atslēgas svars fragmentos tiek saskaitīts. Atkārtota apvienošana izraisa dubultu skaitīšanu. Kad vienas slotas vērtība sasniedz `u32::MAX`, tā vairs nepalielinās, tādēļ biežumus, kas pārsniedz šo vērtību, var novērtēt par zemu. `total` neatkarīgi uzkrāj kopējo svaru un, sasniedzot `u64::MAX`, vairs nepalielinās.

Atjaunināšana un vaicājums piekļauj D slotām, bet apvienošana iziet cauri visai skaitīšanas tabulai.

## Saglabāšana un atjaunošana

`write` pievieno baitu buferim kopējo svaru, skaitīšanas platību un grupu skaitu. Katras astoņas slots tiek apzīmētas ar vienu baitu, norādot nenulles pozīcijas; tiek rakstītas tikai nenulles vērtības, un visa tabula tiek kodēta mazākā bita sākumā, izmantojot no viena līdz četriem baitiem atkarībā no maksimālās vērtības.

`read` nolasī pilnīgu momentuzņēmumu un pārbauda tā garumu un katras rindas svaru. Pēc skaitīšanas piesātināšanas rindu summa var būt mazāka par kopējo svaru. Izsaucējam ir jāreģistrē momentuzņēmumu robežas un jāuztur nemainīgs rindu skaits, rindu platība, atslēgu kodēšana un hašēšanas algoritms. Pēc atjaunošanas turpināt atjaunināšanu un apvienošanu joprojām ir iespējams.
