# nt_bench

Pri hodnotení parserov a serializačných knižníc samotné meranie času nedokáže odrážať pamäťový tlak spôsobený alokáciami na halde.

`nt_bench` slúži ako referenčný rámec pre [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) a [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Ako základ sa používa [`nested-text`](https://docs.rs/nested-text), pričom sa súčasne meria priemerný čas a počet alokácií na halde na jednu operáciu.

Pred ukončením benchmarku sa krížovo overujú výsledky deserializácie a spätného serializačného cyklu, aby bola zaručená sémantická zhoda oboch porovnávaných strán.

## Použitie

```bash
cargo run --profile bench -p nt_bench
```

Vzorky sa generujú v pamäti: 200 vnorených slovníkov, pričom každá položka obsahuje dva reťazce, zoznam s tromi prvkami a podslovník s dvoma kľúčmi (kde `desc` je trojriadková viacriadková hodnota).

Každá operácia sa najprv 10-krát zahreje, potom sa meria 200 kôl a vypíše sa priemerný čas a počet alokácií na jednu operáciu.

## Porovnanie výkonu

Namerané na `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operácia                         | Aktuálna implementácia         | [`nested-text`](https://docs.rs/nested-text) | Počet alokácií  |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaktická kontrola             | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Parsovanie do hodnotivého stromu | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserializacia (vlastné)         | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| Deserializacia (zapožiadané)     | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| Serializácia                     | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

Absolútny čas sa mení v závislosti od hardvéru a parametrov kompilácie, väčšiu výpovednú hodnotu má preto vzájomné porovnanie násobkov.

## Vysvetlenie

- Základom sú `loads`, `from_str` a `to_string` z `nested-text` s rovnakou konfiguráciou optimalizovaného zostavenia, akú má tento repozitár.
- Počet alokácií sa meria pomocou obalu `GlobalAlloc`, pričom `alloc` aj `realloc` sa počítajú ako jedna.
- Vzorky sa generujú v pamäti, bez čítania a zápisu na disk, čím sa vylučuje rušenie zo súborových operácií.
- Pred ukončením sa overuje, že výsledky deserializácie oboch implementácií sú zhodné, že požičaná a vlastnená verzia sú pole po poli rovnaké a že serializovaný výstup možno spätne parsovať.
