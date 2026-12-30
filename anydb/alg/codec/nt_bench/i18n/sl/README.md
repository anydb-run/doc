# nt_bench

Pri ocenjevanju razčlenjevalnikov in knjižnic za serializacijo samo merjenje porabljenega časa ne odraža pomnilniškega pritiska zaradi dodeljevanja na kopici.

`nt_bench` zagotavlja referenčno merilo za [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) in [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Z [`nested-text`](https://docs.rs/nested-text) kot izhodiščem hkrati meri povprečni čas in število dodelitev na kopici na operacijo.

Pred koncem merjenja navzkrižno preveri rezultate deserializacije in povratnega kroga serializacije, da zagotovi enako semantiko obeh primerjanih strani.

## Uporaba

```bash
cargo run --profile bench -p nt_bench
```

Vzorci se ustvarijo v pomnilniku: 200 gnezdenih slovarjev, vsak vnos vsebuje dva niza, seznam s tremi elementi in podslovar z dvema ključema (kjer je `desc` trivrstična večvrstična vrednost).

Vsaka operacija se najprej 10-krat ogreje, nato se meri 200 krogov; izpišeta se povprečni čas in število dodelitev na posamezno operacijo.

## Primerjava zmogljivosti

Izmerjeno na `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operacija                        | Ta implementacija              | [`nested-text`](https://docs.rs/nested-text) | Število razdelitev |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Preverjanje sintakse             | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849        |
| Razčlenjevanje v drevo vrednosti | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849      |
| Dezarilizacija（lastniško）      | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682    |
| Dezarilizacija（posojeno）       | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682      |
| Serializacija                    | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415        |

Absolutni časi se spreminjajo glede na strojno opremo in parametre prevajanja, zato je za referenco bolj uporabna primerjava razmerij.

## Razlaga

- Izhodišče uporablja `loads`, `from_str` in `to_string` iz `nested-text`, z enako konfiguracijo optimizirane gradnje kot ta repozitorij.
- Število dodelitev se meri z ovojem `GlobalAlloc`; `alloc` in `realloc` se štejeta vsak po enkrat.
- Vzorci se ustvarijo v pomnilniku, brez branja in pisanja na disk, s čimer se izločijo motnje datotečnega branja in pisanja.
- Pred koncem se preveri, da sta rezultata deserializacije obeh implementacij enaka, da se izposojena in lastniška različica ujemata po vsakem polju ter da je serializirani izhod mogoče razčleniti v povratnem krogu.
