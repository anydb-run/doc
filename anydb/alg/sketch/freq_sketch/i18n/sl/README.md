# Ocenjevanje frekvence v pretoku

`freq_sketch` z uporabo stalnega prostora ocenjuje število pojavov bajtnih ključev. Izvornih ključev ni treba shranjevati; podpira enkratno zapisovanje števila ponovitev ter združevanje različnih fragmentov z enako konfiguracijo.

## Uporaba

Primer prikazuje število pojavov istega izdelka v dveh fragmentih.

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

## Izbira parametrov

- `Sketch<W, D>` sestavlja D vrstic, od katerih ima vsaka W neznakovnih števec, kar zavzame 4 × W × D bajtov prostora za štetje. Širina vrstice mora biti potenca števila 2, večja od 1, število vrstic pa mora biti pozitivno. Vsi indeksi vrstic skupaj uporabljajo največ 64 bitov; velikost se preverja že med prevajanjem.
- `add` in `estimate` za ključ izračunata le enkrat vrednost heša. Vsaka vrstica uporablja med seboj neprekrivajoče se bitovske odseke za izbiro slotov; pri poizvedbi se vzame najmanjša vrednost števca med vsemi vrsticami. Trki heširanja lahko povzročijo previsoko oceno. Pri stalnem številu vrstic povečanje širine vrstic običajno zmanjša število trkov.
- `add_hash` in `estimate_hash` ponovno uporabljata že obstajajoč enakomeren heš. Zaporednih številk ni mogoče neposredno uporabiti kot heš. Vsi fragmenti, poizvedbe in posodobitve morajo uporabljati enako kodiranje, algoritem heširanja in semensko vrednost.
- `merge` sešteva vrednosti po slotih, zato se uteži istega ključa v fragmentih seštejejo. Večkratno združevanje povzroči dvojno štetje. Ko slot doseže `u32::MAX`, se preneha povečevati, zato so lahko frekvence, ki presegajo to vrednost, podcenjene. `total` neodvisno sešteva skupno utež in se preneha povečevati, ko doseže `u64::MAX`.

Posodobitev in poizvedba dostopata do D slotov; združevanje preleti celotno tabelo števcev.

## Shranjevanje in obnovitev

`write` bajtnemu pomnilniškemu polju doda skupno utež, širino števcev in število skupin. Vsakih osem slotov označi en bajt, ki navaja položaje z nenuličnimi vrednostmi; zapišejo se le nenulične vrednosti, celotna tabela pa se v zapisku little-endian kodira z enim do štirimi bajti glede na največjo vrednost.

`read` prebere popoln posnetek in preveri dolžino ter utež vsake vrstice. Po nasičenju števcev je lahko vsota vrstic manjša od skupne uteži. Kličujoči je odgovoren za beleženje mej posnetkov ter ohranjanje enakega števila vrstic, širine vrstic, kodiranja ključev in algoritma heširanja. Po obnovitvi je mogoče nadaljevati s posodobitvami in združevanjem.
