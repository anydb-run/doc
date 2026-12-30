# vacuum_filter

Dinamika Vakua Filtrilo, subtenanta altŝarĝajn skribojn, serĉojn kaj forigojn, celita al `no_std` kaj porteblaj vektorigaj scenaroj.

Bazita sur la adresasado Alternate Range kaj la simetria involucia mapado de Wang & Zhou (VLDB), ĝi subtenas altan utiligon de fendoj samtempe konservante lokalecon. Kiam la forpel-ĉeno superas la limon, ĉiuj anstataŭigoj estas retroigitaj en inversa ordo, kaj `Error::Full` estas redonita, garantante ke jam skribitaj ŝlosiloj ne perdiĝos.

Ofertanta `Vf8` kaj `Vf16` kun malsamaj largecoj de fingrospuroj, ambaŭ kun enkonstruita kerno por vektora uja kongruigo sen ioma `unsafe`; en `no_std`-medio ĝi aŭtomate uzas la bazan backend-on de la celplatformo.

${ ./bench.md }

## Uzo

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Forigu unu ŝlosilon; la ceteraj jam skribitaj ŝlosiloj restas atingeblaj.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Grupa serĉo reuzas antaŭkalkulitajn haskvalorojn kaj uzas interplektitan vektoran kongruigon.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 malpliigas la falspozitivan proporcian; la interfaco restas simetria al tiu de Vf8.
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

## Interfaco

`Vf8` kaj `Vf16` ekspozicias simetrian aron da metodoj:

- `with_capacity(item_n)`: asignu la ujoaron laŭ la celkapacito, aŭtomate traktante nulajn kaj tre malgrandajn kapacitojn.
- `insert_hash(hash)` / `insert_key(key)`: skribu antaŭkalkulitan haskvaloron aŭ originan ŝlosilon; kiam la forpela limo estas superita, plene retroiru kaj redonu `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: paralele kongruigu la fingrospuraĵojn de la ĉefaj kaj rezervaj ujoj.
- `contains_batch(hash_li, out)`: faru grupan serĉon laŭ la komuna antaŭsfikso de la eniga kaj eliga tranĉaĵoj.
- `delete_hash(hash)` / `delete_key(key)`: forigu unu kongruan fingrospuran kopion kaj redonu, ĉu la forigo sukcesis.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: legu la nunan staton kaj la memorokoston de fingrospura stoko.
- `clear()`: malplenigu ĉiujn fendojn kaj konservu la jam asignitan memoron.

## Erartipoj

- `Error::Full`: atingiĝis la forpela limo, do plua enmeto ne eblas; ĉiuj operacioj jam estis retroigitaj.
- `Error::CapacityOverflow`: la kalkulita kapacito superas la adresseblan memoran amplekson.

## Trajtoj kaj dependaĵoj

La trajto `std` estas defaŭlte aktivigita por ebligi dumrulan asignadon de vektoraj instrukcioj; post malaktivigo de la defaŭlta trajto, la kodo dependas nur de `alloc`.

- [ihash](https://crates.io/crates/ihash): kalkulo de haskvaloroj por originalaj ŝlosiloj.
- [fearless_simd](https://crates.io/crates/fearless_simd): sekura kaj portebla vektora kongruigo.
