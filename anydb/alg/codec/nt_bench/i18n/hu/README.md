# nt_bench

A parser és a szerializáló könyvtárak értékelésekor pusztán az eltelt idő mérése nem tükrözi a heap-allocációk által kiváltott memória-terhelést.

Az `nt_bench` összehasonlítási alapot biztosít az [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) és a [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) projektek számára.

Az [`nested-text`](https://docs.rs/nested-text) basist használva egyidejűleg méri az átlagos futási időt és üzemelvenkénti heap-allocációk számát.

A benchmark lezárása előtt keresztnyilvántartásba veszi a deszerializációs és szerializációs kör eredményeit, hogy biztosítsa az összehasonlított felek szemantikai egységét.

## Használat

```bash
cargo run --profile bench -p nt_bench
```

A minták memóriában generálódnak: 200 beköltözött szótár, amelyek mindegyike tartalmaz két sztringet, egy három elemű listát és egy két kulcsos al-szótárat (a `desc` három soros, több soros érték).

Minden üzemelvet 10-szer bemelegít, majd 200 köröt mér, és kinyomtatja az átlagos futási időt és üzemelvenkénti allocációk számát.

## Teljesítmény-összehasonlítás

`aarch64`-en mérések alapján, `--profile bench` beállítással (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Művelet                       | Jelenlegi megvalósítás        | [`nested-text`](https://docs.rs/nested-text) | Allokációk száma |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Szintaktikus érvényesítés     | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849      |
| Értékfa elemzése              | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849    |
| Deszerializálás (tulajdonosi) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682  |
| Deszerializálás (kölcsönzött) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682    |
| Szerializálás                 | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415      |

Az abszolút futási idő a hardver és a fordítóparaméterektől függően változik, ezért a relatív tényezők összehasonlítása referencértékesebb.

## Leírás

- A basist a `nested-text` `loads`, `from_str` és `to_string` függvényei adják, azonos optimalizált build-konfigurációval, mint a jelen tárhely.
- Az allocációk számát egy `GlobalAlloc` wrapperrel mérik; az `alloc` és `realloc` egyaránt egy allocációnak számít.
- A minták memóriában generálódnak, nincs lemezirás-olvasás, kizárva a fájl I/O zavarait.
- A lezárás előtt ellenőrizzük, hogy a két implementáció deszerializációs eredménye megegyezik, a kölcsönzött és a birtokolt verzió mezőnként azonos, és a szerializált kimenet körkörös parsolása megvalósítható.
