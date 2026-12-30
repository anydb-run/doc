# ultra_loglog

Bibliotekë vlerësimi i kardinalitetit UltraLogLog që mbështet `no_std` dhe `alloc`, me zbatimin e kodimit të regjistrave 8-bit dhe estimatorit FGRA në formë të mbyllur, të propozuar nga Otmar Ertl në VLDB 2024.

Përdor [fearless_simd](https://crates.io/crates/fearless_simd) për nxitje vektoriale të bashkimit të regjistrave, përdor [libm](https://crates.io/crates/libm) për llogaritje matematikore pa bibliotekën standarde, dhe përdor [ihash](https://crates.io/crates/ihash) për hash-in e parazgjedhur të bajteve.

## Vlerësimi i performancës

Rezultatet e matura nga ekzekutimi i benchmark-ut në ndërtimin për publikim me Apple Silicon janë si më poshtë.

Prodhuesshmëria e bashkimit (krahasim midis implementimit vektorial dhe referencës skalar):

- `p=10` (regjistra 1024 bajta): vektorial `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, përshpejtim `10.30x`
- `p=12` (regjistra 4096 bajta): vektorial `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, përshpejtim `11.19x`
- `p=14` (regjistra 16384 bajta): vektorial `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, përshpejtim `17.60x`

Prodhuesshmëria e futjes së vetme dhe e futjes në grupe me zhvlim në katër rrugë (1 milion hash 64-bit të rastësishme):

- `p=10`: e vetme `1.75 ns/op` (`570.5 M/s`), grupe `1.59 ns/op` (`630.5 M/s`)
- `p=12`: e vetme `2.32 ns/op` (`431.2 M/s`), grupe `2.16 ns/op` (`463.4 M/s`)
- `p=14`: e vetme `3.79 ns/op` (`263.6 M/s`), grupe `3.44 ns/op` (`290.7 M/s`)

Vlerësimi i saktësisë (kardinalitet `100000`, 256 prova të pavarura):

- `p=10` (memorije 1024 bajta): devijim mesatar `-0.034%`, gabim relativ standard i matur `2.304%`, vlerë teorike `2.444%`, vlerë teorike e HyperLogLog me memorie të njëjtë `3.250%`
- `p=12` (memorije 4096 bajta): devijim mesatar `-0.162%`, gabim relativ standard i matur `1.200%`, vlerë teorike `1.222%`, vlerë teorike e HyperLogLog me memorie të njëjtë `1.625%`

## Karakteristikat

- Intervali i parametrit të saktësisë është i kufizuar në `4..=20`, kthen gabim të eksplicit kur del jashtë kufijve ose kur saktësia nuk përputhet
- Regjistrat me një bajt kohen sipas kodimit `(k << 2) | h`, ku `0` përfaqëson slot bosh, 6 bit-et e sipërme regjistrojnë radhën kryesore, dhe 2 bit-et e poshtme regjistrojnë bit-et historike të dytësorit
- Futja dhe bashkimi përdorin të njëjtat rregulla tranzicioni të regjistrave, duke plotësuar ligjin komutativ, ligjin asociativ dhe ligjin idempotent
- Bërthama e bashkuesit është e implementuar me udhëzime vektoriale pa degëzime, e ekuivalente bajt-për-bajt me implementimin referenc skalar
- Formati i serializimit i integruar përfshin numër magjik, version, fusha të rezervuara dhe kontrollin e legalitetit të regjistrave, mbështet pamjet zero-copy për vlerësim të drejtpërdrejtë
- Implementim i pastër i sigurisë në Rust, zero `unsafe`

## Shembull përdorimi

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Shkruajmë grupe të kyçeve me pranim në dy skica të pavarura.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Përdorim bashkim vektorial të regjistrave.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializojmë dhe lexojmë/verifikojmë përmes pamjeve zero-copy.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Përshkrimi i ndërfaqes

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstantet e kufijve të saktësisë dhe gjatësisë së kokës së serializimit
- `UltraLogLog`: skicë e vlerësimit të kardinalitetit e ndryshueshme, ofron `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: pamje vetëm-për-lexim zero-copy bazuar në bajtet e serializuara, ofron `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funksion bashkimi bajtesh të regjistrave në vend bazuar në udhëzime vektoriale
- `merge_bytes_scalar`, `merge_reg_scalar`: funksione referimi skalar të bashkuesit, për verifikim ekuivalence dhe krahasime performançe
- `Error`: enum i gabimeve i kthyer kur dështon verifikimi i parametërve, bashkimi ose dezerializimi, implementon `Display` dhe `core::error::Error`
