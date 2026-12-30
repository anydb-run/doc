# vacuum_filter

Chujio cha Vacuum cha Dinamu, kinachounga mkono uingizaji, uchunguzi na uondoaji wa mzigo mkubwa, kinacholenga mazingira ya `no_std` na uunganishaji wa vekta unaobebeka.

Kwa msingi wa uanishaji wa Alternate Range na uunganishaji wa kielekanyo ulioingiliana wa Wang & Zhou (VLDB), kinahifadhi ukaribu huku kikiruhusu matumizi ya juu ya nafasi. Mnyororo wa uondoleaji unapozidi kikomo, ubadilishaji wote hurejeshwa kwa mpangilio kinyume, na `Error::Full` hurudishwa, hivyo kuhakikisha kuwa ufunguo ulioingizwa hupotei.

Hutoa upana tofauti wa vidokezo wa `Vf8` na `Vf16`, yote yakiwa na kiini cha ndani cha ulinganishaji wa mabaki ya vekta bila `unsafe` yoyote; katika mazingira ya `no_std`, hutumia kiotomatiki kichwa cha nyuma cha msingi cha jukwaa lengwa.

${ ./bench.md }

## Matumizi

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Ondoa ufunguo mmoja, huku ufunguo mwingine ulioingizwa ukiendelea kuwezekana kufikiwa.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Uchunguzi wa jumla hutumia tena thamani zilizohashishwa mapema na kutumia ulinganishaji wa vekta uliochanganyika.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 hupunguza kiwango cha matukio ya uongo, huku kiolesura chikiendelea kuwa sawa na Vf8.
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

## Kiolesura

`Vf8` na `Vf16` hutoa seti iliyo sawa ya mbinu:

- `with_capacity(item_n)`: Hugawanya mfuatano wa mabaki kulingana na uwezo unaolengwa, huku ikishughulikia kiotomatiki mipaka ya uwezo mtupu na uwezo mdogo sana.
- `insert_hash(hash)` / `insert_key(key)`: Huingiza thamani iliyohashishwa mapema au ufunguo halisi; unapozidi kikomo cha uondoleaji, inarejesha kikamilifu na kurudisha `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: Hulinganisha kwa pamoja nafasi za vidokezo za kikapu kuu na kikapu cha akiba.
- `contains_batch(hash_li, out)`: Hufanya uchunguzi wa jumla kwa kutumia kiini cha pamoja cha vipande vya ingizo na tokeo.
- `delete_hash(hash)` / `delete_key(key)`: Huondoa nakala inayolingana ya kidokezo, hurudisha ikiwa uondoaji umefanikiwa.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Hurejea hali ya sasa na gharama ya uhifadhi wa vidokezo.
- `clear()`: Huondoa nafasi zote huku ikidumisha kumbukumbu iliyogawanywa.

## Aina za Hitilafu

- `Error::Full`: Kikomo cha uondoleaji kimefikwa na uingizaji hauwezi kuendelea; ubadilishaji wote umerejeshwa.
- `Error::CapacityOverflow`: Kukokotoa uwezo kumepita kikomo cha kumbukumbu inayoweza kuainishwa.

## Sifa na Utegemezi

Sifa ya `std` huwasha kiotomatiki ili kufungua ugawaji wa maagizo ya vekta wakati wa utekelezaji; baada ya kuzima sifa chakiotomatiki, hutegemea tu `alloc`.

- [ihash](https://crates.io/crates/ihash): Kukokotoa hashi za ufunguo halisi.
- [fearless_simd](https://crates.io/crates/fearless_simd): Ulinganishaji wa vekta salama na unaobebeka.
