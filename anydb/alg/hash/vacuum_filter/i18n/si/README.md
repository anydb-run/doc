# vacuum_filter

ගතික Vacuum Filter, ඉහළ භාර ලිඛන, විමසීම් සහ ඉවත් කිරීම් සඳහා සහාය සපයයි; `no_std` සහ ගෙනයාම හැකි දෛශිකීකරණ පරිද්ද සඳහා නිර්මිතයි.

Wang & Zhou (VLDB) විසින් හඳුන්වා දී ඇති Alternate Range ලාබ්‍ය ප්‍රවේශය සහ සමමිතික ප්‍රති-සංයෝජන මූලිකත්වය මත පදනම්ව, ස්ථානීයතාවය රැකගනිමින් උසස් කුහර උපයෝජනය සපයයි. ඉවත් කිරීමේ දාම සීමාව අධික වූ විට, මූලික අනුපිළිවෙලෙන් ආදේශ සියල්ල ප්‍රතිසංස්කරණය කර `Error::Full` ආපසු ලබා දී, ලියන ලද යතුරු නිර්වචනය වීම වළක්වයි.

`Vf8` සහ `Vf16` වෙනස් අච්ඡු පළල සපයයි; දෙකෙහිම `unsafe` රහිත දෛශික බෝටු මෙට්චින් පේළි ඇතුළත් වේ; `no_std` පරිසරයේදී ලක්ෂ්‍ය ගුවන් හමුල් පද්ධතියේ පාදක පරිපහන්තය ස්වයංක්‍රීයව භාවිතා වේ.

${ ./bench.md }

## භාවිතය

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // යතුරක් ඉවත් කරයි; අනෙක් ලියන ලද යතුරු ලබාගත හැකි පරිදි පවතී.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // ගොඩනැගිල්ල විමසීම් පෙර-හැෂ් අගයන් යළි භාවිතා කර, දෛශික දූර්ව මෙට්චින් භාවිතා කරයි.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 වැරදි ධන අනුපාතය අඩු කරයි; අතුරුමුහුණු Vf8 සමඟ සමමිතිකව පවතී.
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

## අතුරුමුහුණු

`Vf8` සහ `Vf16` සමමිතික ක්‍රියාකාරීතා කට්ටලය පළමු කරයි:

- `with_capacity(item_n)`: නියමිත ධාවනතාවය අනුව බෝටු සුසරය පරිමාණ වෙන් කරයි; ශුන්‍ය ධාවනතාවය සහ අවම ධාවනතාවය සීමා ස්වයංක්‍රීයව සකසා ගනී.
- `insert_hash(hash)` / `insert_key(key)`: පෙර-හැෂ් අගයක් හෝ මුල් යතුරක් ලියයි; ඉවත් කිරීමේ සීමාව අධික වූ විට සම්පූර්ණ ප්‍රතිසංස්කරණය කර `Error::Full` ආපසු ලබා දේ.
- `contains_hash(hash)` / `contains_key(key)`: ප්‍රධාන බෝටු සහ ආරක්ෂණ බෝටුවල අච්ඡු කුහර අග්‍ර සමාන්තරව මැටේ කරයි.
- `contains_batch(hash_li, out)`: ඇතුල්වීම සහ ප්‍රතිදාන කප්පිතාවල පොදු ඉදිරි කොටස අනුව ගොඩනැගිල්ල විමසීම් කරයි.
- `delete_hash(hash)` / `delete_key(key)`: ගැලපෙන අච්ඡු පිටපතක් ඉවත් කර, ඉවත් කිරීම සාර්ථක වුණාද යන්න ආපසු ලබා දේ.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: වර්තමාන තත්ත්වය සහ අච්ඡු ගබඩා වියදම කියවයි.
- `clear()`: සියලුම කුහර හිස් කර, වෙන් කරන ලද ස්මෘතිය පවත්වා ගනී.

## දෝෂ වර්ග

- `Error::Full`: ඉවත් කිරීමේ සීමාවට ළඟා වී තවත් ඇතුල් කිරීමකට නොහැක; සියලුම ප්‍රතිසංස්කරණයන් සම්පූර්ණ වී ඇත.
- `Error::CapacityOverflow`: ධාවනතාව ගණනය කිරීම ලාබ්‍ය ප්‍රවේශ කළ හැකි ස්මෘති පරිද්ද ඉක්මවා යයි.

## ලක්ෂණ සහ අවංගතතා

සාමාන්‍යයෙන් `std` ලක්ෂණය සක්‍රීයව පවතින අතර, ධාවන කාල දෛශික න්‍යාය ප්‍රතිදානය විවෘත කරයි; සාමාන්‍ය ලක්ෂණ නැවුම් කළ පසු `alloc` වෙත පමණක් අවංග වේ.

- [ihash](https://crates.io/crates/ihash): මුල් යතුරු හැෂ් ගණනය.
- [fearless_simd](https://crates.io/crates/fearless_simd): ආරක්ෂිත, ගෙනයාම හැකි දෛශික මෙට්චින්.
