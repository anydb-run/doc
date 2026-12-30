# Odhad frekvencie v prúde

`freq_sketch` odhaduje počet výskytov bajtových kľúčov v pevne stanovenej pamäti. Nie je potrebné ukladať pôvodné kľúče; podporuje zapísanie počtu opakovaní jedným krokom a spájanie rôznych fragmentov s rovnakou konfiguráciou.

## Použitie

Príklad spočítania výskytov rovnakého produktu v dvoch fragmentoch.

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

## Výber parametrov

- `Sketch<W, D>` pozostáva z D riadkov, pričom každý riadok obsahuje W bez znamienka počítadiel a zaberá 4 × W × D bajtov pamäte na počítadlá. Šírka riadka musí byť druhou mocninou čísla väčšieho než jedna, počet riadkov musí byť kladný. Súčet všetkých indexov riadkov nesmie prekročiť 64 bitov; veľkosť sa overuje počas kompilácie.
- `add` a `estimate` vypočítavajú hash kľúča iba raz. Každý riadok vyberá slot pomocou navzájom sa neprekrývajúcich bitových segmentov; dopyt berie minimálnu hodnotu počítadla naprieč riadkami. Kolízie hashovania môžu viesť k nadhodnoteným výsledkom. Pri pevnom počte riadkov zvyčajne zvýšenie šírky riadka znižuje počet kolízií.
- `add_hash` a `estimate_hash` využívajú už existujúci rovnomerný hash. Za sebou idúce čísla nemožno priamo použiť ako hash. Všetky fragmenty, dopyty a aktualizácie musia používať rovnaké kódovanie, algoritmus hashovania a seed.
- `merge` sčítava hodnoty podľa slotov; váhy rovnakého kľúča v rôznych fragmentoch sa sčítajú. Opakované spájanie vedie k opakovanému započítavaniu. Keď slot dosiahne `u32::MAX`, jeho rast sa zastaví a frekvencie presahujúce túto hodnotu môžu byť podhodnotené. `total` samostatne hromadí celkovú váhu; po dosiahnutí `u64::MAX` sa jeho rast zastaví.

Aktualizácia a dopyt prístupujú každý k D slotom; spájanie prechádza celú tabuľku počítadiel.

## Ukladanie a obnovenie

`write` pripája do bajtového buffera celkovú váhu, šírku počítadiel a počet skupín. Každých osem slotov označí jeden bajt nenulové polohy; zapisujú sa iba nenulové hodnoty a celá tabuľka sa kóduje malým endianom s dĺžkou od jedného do štyroch bajtov podľa maximálnej hodnoty.

`read` načíta celý snímok a overí jeho dĺžku a váhu jednotlivých riadkov. Po nasýtení počítadiel môže súčet riadkov klesať pod celkovú váhu. Volajúci je zodpovedný za zaznamenanie hraníc snímkov a zachovanie rovnakého počtu riadkov, šírky riadkov, kódovania kľúčov a algoritmu hashovania. Po obnovení možno pokračovať v aktualizáciách aj spájaní.
