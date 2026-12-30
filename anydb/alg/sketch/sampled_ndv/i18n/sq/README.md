# Numërim i deduplikimit në rrjedhë

`sampled_ndv` pranon hash-e 64-bitëshe me shpërndarje të njëtrajtshme dhe ruan kampionët deri në kufirin e kapacitetit. I përshtatshëm për statistika të vizitorëve, çelësave të indeksit ose llojeve të ngjarjeve sipas fragmenteve.

## Përdorimi

Dy fragmente kanë një pjesë të çelësave të njëjtë. Pas bashkimit, çdo hash llogaritet vetëm një herë.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Saktësia dhe bashkimi

Përpara se të tejkalohet kapaciteti për herë të parë, rezultati është i barabartë me numrin e hash-eve të ndryshme. Përplasjet e hash-eve bashkojnë çelësa të ndryshëm. Pas tejkalimit të kufirit, kërkesa për zero të vazhdueshme në bitet e rendit të ulët rritet gradualisht; baza vlerësohet duke shumëzuar numrin e ruajtur me reciprokun e normës së kampionimit. Kur kapaciteti është shumë i vogël, kampioni mund të jetë bosh dhe rezultati mund të jetë zero. Mos futni drejtpërdrejt numra rendorë në rritje.

Fragmentet përdorin të njëjtin kapacitet, kodim të çelësave, algoritëm hash dhe farë. `merge` merr kushtet më të rrepta të kampionimit dhe pastaj deduplikon. Bashkimi i përsëritur i të njëjtit kampion nuk do të numërojë dy herë.

Përdorni `mask()` dhe `sample()` për të ruajtur gjendjen; rendi i përsëritjes nuk është i përcaktuar. `Sketch::restore` refuzon maskat e bitëve të ulët që nuk janë të vazhdueshme, hash-et e përsëritura, hash-et që nuk plotësojnë kushtet e kampionimit dhe fotografitë që tejkalojnë kapacitetin. Thirrësi është përgjegjës për regjistrimin e algoritmit, farës dhe kapacitetit.
