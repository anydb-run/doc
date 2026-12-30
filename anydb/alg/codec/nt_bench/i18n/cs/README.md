# nt_bench

Při hodnocení analyzérů a knihoven pro serializaci měření pouze času neodráží zátěž paměti způsobenou alokacemi v kódu (heapu).

`nt_bench` poskytuje srovnávací benchmark pro [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) a [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

S referenčním bodem [`nested-text`](https://docs.rs/nested-text) se současně měří průměrný čas i počet alokací v kódu (heapu) na každou operaci.

Před ukončením benchmarku se křížově ověří výsledky round-trip (deserializace a serializace), aby se zajistila semantická shoda obou porovnávaných implementací.

## Použití

```bash
cargo run --profile bench -p nt_bench
```

Vzorová data se generují v paměti: 200 zanořených slovníků, každý obsahuje dva řetězce, seznam se třemi prvky a podřízený slovník se dvěma klíči (kde `desc` je vícerádková hodnota – tři řádky).

Každá operace se předem otepluje 10×, poté se měří 200 kol; vypíše se průměrný čas i počet alokací na jednu operaci.

## Porovnání výkonu

Naměřeno na `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operace                     | Tato implementace             | [`nested-text`](https://docs.rs/nested-text) | Počet alokací   |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Kontrola syntaxe            | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13 849     |
| Parsování do stromu hodnot  | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13 849   |
| Deserializace (vlastnictví) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2 438 vs 17 682 |
| Deserializace (vypůjčení)   | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17 682   |
| Serializace                 | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10 415     |

Absolútní časy se liší dle hardwaru a parametrů kompilace; srovnání násobků mezi implementacemi je informativnější.

## Vysvětlení

- Referenční bod používá `loads`, `from_str` a `to_string` z `nested-text` za stejných optimalizačních nastavení kompilace jako tento repozitář.
- Počet alokací se počítá přes obal `GlobalAlloc`; `alloc` i `realloc` se počítají jako jedna alokace.
- Vzorová data se generují v paměti bez čtení či zápisu na disk, čímž se eliminuje vliv souborové I/O.
- Před ukončením se ověří, že deserializované výsledky obou implementací odpovídají, že vypůjčená i vlastnická verze se shodují po pole a že výstup serializace lze zpětně analyzovat (round-trip).
