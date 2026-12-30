# myers_dist

`no_std` babesarean funtzionatzen duten Myers-en bit-paraleloko editatu-distantziaren eta Ukkonen-en banda-zerrendako Levenshtein distantzia pisatuen liburutegia; [fearless_simd](https://crates.io/crates/fearless_simd) oinarritutako prefiko eta sufiko partekatuen kentzea barnean.

Kostu unitarioko eszenatokian Myers-en bit-paraleloko bidea hartzen da; pisu pertsonalizatu ez-negatiboak eta atalase bidezko mozketa dituen eszenatokian, Ukkonen-en banda asimetriko plangintza dinamiko asimetrikoa erabiltzen da. Semantika PostgreSQL-eko `levenshtein` eta `levenshtein_less_equal` funtzioen berdina da.

## Errendimenduaren ebaluazioa

Ebaluazio-ingurunea Apple M2 Max da; `bench` konfigurazio-fitxategia erabiliz (estekak guztiz aktibatzean optimizatu) neurri errealak egindakoan, bide guztien egiaztapen-hatzmarkak bat datoz.

- ASCII luzera 16: Myers 63.12 ns, plangintza dinamiko eskalarra 250.68 ns (3.97 aldiz azkarragoa)
- ASCII luzera 64: Myers 277.41 ns, plangintza dinamiko eskalarra 3581.13 ns (12.91 aldiz azkarragoa)
- ASCII luzera 128: Myers 857.79 ns, plangintza dinamiko eskalarra 18604.90 ns (21.69 aldiz azkarragoa)
- ASCII luzera 255: Myers 2176.60 ns, plangintza dinamiko eskalarra 69448.55 ns (31.91 aldiz azkarragoa)
- Unicode luzera 16: karaktere-banaketa 80.02 ns, kateak 122.71 ns, plangintza dinamiko eskalarra 337.07 ns (4.21 aldiz azkarragoa)
- Unicode luzera 64: karaktere-banaketa 369.12 ns, kateak 650.58 ns, plangintza dinamiko eskalarra 4393.22 ns (11.90 aldiz azkarragoa)
- Unicode luzera 128: karaktere-banaketa 1620.96 ns, kateak 1163.87 ns, plangintza dinamiko eskalarra 18795.30 ns (11.60 aldiz azkarragoa)
- Unicode luzera 255: karaktere-banaketa 3309.11 ns, kateak 4949.59 ns, plangintza dinamiko eskalarra 72872.69 ns (22.02 aldiz azkarragoa)
- 256 byte-ko prefiko partekatua (240. posizioan desadostasuna): bide bektoriala 6.69 ns, bide eskalarra 95.93 ns (14.33 aldiz azkarragoa)

## Ezaugarriak

- Prefiko eta sufiko partekatuak lehenik SIMD bidez kentzen dira; UTF-8 kateak karaktere-mugen arabera bateratzen dira, kalkulu nagusiaren luzera murrizteko
- Kostu unitarioko kasuetan, Myers-en bit-paraleloko algoritmoa erabiltzen da: sarrera laburren kasuan hitz bakarreko bidea hartzen da; sarrera ertainen kasuan, stackean kokatutako hitz-bloke anitzeko bidea; sarrera oso luzeen kasuan, `alloc` gaituta badago, heap-eskainitzara itzultzen da
- Edozein pisu ez-negatibo onartzen ditu txertatzeko, ezabatzeko eta ordezteko, baita atalase bidezko mozketa ere; banda-zabalera desplazamendu diagonal errealaren arabera mugatzen du, eta kostu zeroa eta pisu asimetrikoak behar bezala tratatzen ditu
- Rust garbi eta seguruko implementazioa, `unsafe` erabilera gabe; `alloc` desaktibatuta dagoenean ere, stackeko edukieraren barruan eskeinirik gabe exekuta daiteke

## Erabilera-adibidea

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Kostu unitarioko byte-lerro editatu-distantzia (Myers-en bit-paralelokoa).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD bidez partekatutako prefikoaren eta sufikoaren luzera.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 kate baten Unicode editatu-distantzia.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL-en semantikara egokitutako Levenshtein distantzia pisatua.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Pisu negatiboak baztertzen ditu.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Interfazearen azalpena

- `Cost`: operazio-pisu ez-negatiboen egitura; `ins`, `del` eta `sub` eremuak ditu, baita `UNIT`, `new`, `try_new` eta `is_unit` ere
- `Error`: errore-enumerazioa; `NegativeCost`, `InputTooLong` eta `Overflow` hartzen ditu barne, eta `Display` eta `core::error::Error` inplementatzen ditu
- `edit_bytes`: kostu unitarioko byte-banaketen editatu-distantzia (`alloc` ezaugarria aktibatu behar da)
- `try_edit_bytes`, `try_edit_chars` eta `try_edit_str`: errorea itzul dezaketen kostu unitarioko editatu-distantziak; eskeinirik gabeko `no_std` deietarako aukera ematen dute
- `try_distance_bytes`, `try_distance_chars` eta `try_distance_str`: edozein pisu ez-negatiboarekin kalkulatutako editatu-distantzia pisatu zehatza
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` eta `try_distance_str_less_equal`: atalase bidez moztutako editatu-distantzia pisatua; `min(distance, max_d + 1)` itzultzen du
- `common_prefix_len` eta `common_suffix_len`: bektore-instrukzioen bidez kalkulatutako byte-prefiko eta -sufiko partekatu lueneak
