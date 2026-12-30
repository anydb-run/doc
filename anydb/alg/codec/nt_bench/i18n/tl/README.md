# nt_bench

Kapag sinusuri ang mga parser at serialization library, ang pagbilang lamang ng tagal ay hindi nagpapakita ng pressure sa memorya na dulot ng heap allocation.

Ang `nt_bench` ay nagsisilbing pambaguhang benchmark para sa [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) at [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Gamit ang [`nested-text`](https://docs.rs/nested-text) bilang baseline, sabay na sinusukat ang average na tagal at bilang ng heap allocation sa bawat operasyon.

Bago matapos ang benchmark, i-cross-check ang resulta ng deserialization at serialization round-trip upang matiyak na pareho ang semantika ng dalawang pinaghahambing.

## Paggamit

```bash
cargo run --profile bench -p nt_bench
```

Ang sample ay nabuo sa memorya: 200 nested na diksyunaryo, bawat item ay may dalawang string, isang listahang may tatlong elemento, at isang sub-diksyunaryong may dalawang key (kung saan ang `desc` ay multi-line na value na may tatlong linya).

Bawat operasyon ay painitin muna nang 10 beses, pagkatapos i-timing sa 200 round, at i-print ang average na tagal at bilang ng allocation sa bawat isang operasyon.

## Paghahambing ng pagganap

Sinubukan sa `aarch64`，`--profile bench`（`opt-level = 3`、`lto = "fat"`、`codegen-units = 1`）：

| Operasyon                  | Implementasyong Ito           | [`nested-text`](https://docs.rs/nested-text) | Bilang ng Allocation |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Pag-verify ng Syntax       | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849          |
| Pag-parse sa Value Tree    | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849        |
| Deserialization (Owned)    | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682      |
| Deserialization (Borrowed) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682        |
| Serialization              | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415          |

Ang absolute na tagal ay nagbabago ayon sa hardware at mga parameter ng compilation; mas makabuluhan bilang sanggunian ang paghahambing ng mga multiplier nang pahalang.

## Paliwanag

- Ginagamit ng baseline ang `loads`, `from_str`, at `to_string` ng `nested-text`, at ito ay nasa parehong optimized build configuration ng repositoryong ito.
- Ang bilang ng allocation ay binibilang sa pamamagitan ng `GlobalAlloc` wrapper; ang `alloc` at `realloc` ay parehong binibilang nang isang beses.
- Ang sample ay nabuo sa memorya, walang pagbasa o pagsulat sa disk, upang maalis ang interference ng file I/O.
- Bago matapos, vinerify na pareho ang resulta ng deserialization ng dalawang implementasyon, magkapareho ang bawat field ng borrowed at owned na bersyon, at ang serialization output ay maaaring i-parse pabalik sa round-trip.
