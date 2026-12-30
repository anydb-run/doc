# vacuum_filter

Dinamički Vacuum Filter, podržava visoko opterećenje upisa, upita i brisanja, namijenjen scenarijima `no_std` i portabilnog vektora.

Zasniva se na Alternate Range adresiranju i simetričnom involucijskom mapiranju (Wang & Zhou, VLDB), uz održavanje lokalnosti uz istovremeno visoko iskorištavanje slotova. Pri prekoračenju gornje granice lanca evicije, sve zamjene se poništavaju u obrnutom redoslijedu i vraća `Error::Full`, čime se jamči da upisani ključevi nisu izgubljeni.

Pruža različite širine otisaka za `Vf8` i `Vf16`, s ugrađenom jezgrom vektorskog podudaranja koševa bez `unsafe` koda; u `no_std` okruženju automatski koristi baseline backend ciljne platforme.

${ ./bench.md }

## Uporaba

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Brisanje jednog ključa, ostali upisani ključevi ostaju pristupačni.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batch upiti ponovno koriste prethashirane vrijednosti i primjenjuju naizmjenično vektorsko podudaranje.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 smanjuje stopu lažno pozitivnih, sučelje ostaje simetrično s Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Sučelje

`Vf8` i `Vf16` izlagaju simetričan skup metoda:

- `with_capacity(item_n)`: Alocira polje koševa prema ciljanom kapacitetu, automatski obrađuje granice praznog i vrlo malog kapaciteta.
- `insert_hash(hash)` / `insert_key(key)`: Upisuje prethashiranu vrijednost ili izvorni ključ; pri prekoračenju granice evicije puno se poništavanje i vraća `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: Paralelno podudara otiske slotova glavnog i rezervnog koša.
- `contains_batch(hash_li, out)`: Batch upit prema zajedničkom prefiksu ulaznog i izlaznog reza.
- `delete_hash(hash)` / `delete_key(key)`: Uklanja jedan podudaran primjerak otiska, vraća je li brisanje uspješno.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Čitanje trenutnog stanja i troška pohrane otiska.
- `clear()`: Ispraznjava svih slotova uz zadržavanje alocirane memorije.

## Tipovi grešaka

- `Error::Full`: Dosegnuta je gornja granica evicije, daljnji upis nije moguć, izvršeno je potpuno poništavanje.
- `Error::CapacityOverflow`: Računica kapaciteta premašuje raspon adresabilne memorije.

## Značajke i ovisnosti

Zadano je aktivna značajka `std` radi pokretanja vektorskog dispatcha instrukcija u runtime; nakon isključivanja zadanih značajki, ovisnost je isključivo na `alloc`.

- [ihash](https://crates.io/crates/ihash): Računanje hash izvornih ključeva.
- [fearless_simd](https://crates.io/crates/fearless_simd): Sigurno i portabilno vektorsko podudaranje.
