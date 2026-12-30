# nt_bench

Pri procjeni parsera i biblioteka za serijalizaciju, samo mjerenje vremena ne odražava memorijski pritisak uzrokovan heap alokacijama.

`nt_bench` služi kao referentna točka za usporedbu s [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) i [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Uz [`nested-text`](https://docs.rs/nested-text) kao osnovu, istovremeno mjeri prosječno vrijeme i broj heap alokacija po operaciji.

Prije završetka benchmarka unakrsno provjerava rezultate deserijalizacije i povratnog kruga serijalizacije kako bi se osigurala semantička dosljednost obiju strana usporedbe.

## Korištenje

```bash
cargo run --profile bench -p nt_bench
```

Uzorci se generiraju u memoriji: 200 ugniježđenih rječnika, pri čemu svaka stavka sadrži dva stringa, popis od tri elementa i podrječnik s dva ključa (u kojem je `desc` višeredna vrijednost od tri retka).

Svaka operacija najprije se zagrijava 10 puta, zatim se mjeri 200 rundi te se ispisuju prosječno vrijeme i broj alokacija po operaciji.

## Usporedba performansi

Izmjereno na `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operacija                       | Ova implementacija            | [`nested-text`](https://docs.rs/nested-text) | Broj alocacija  |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Provjera sintakse               | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849     |
| Parsiranje u stablo vrijednosti | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849   |
| Deserializacija (posjedovana)   | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682 |
| Deserializacija (posuđena)      | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682   |
| Serializacija                   | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415     |

Apsolutno vrijeme ovisi o hardveru i parametrima kompilacije; za usporedbu je korisniji relativni omjer.

## Objašnjenje

- Osnova koristi `loads`, `from_str` i `to_string` iz `nested-text`, uz istu optimiziranu konfiguraciju builda kao ovaj repozitorij.
- Broj alokacija mjeri se pomoću `GlobalAlloc` wrappera, pri čemu se i `alloc` i `realloc` računaju jednom.
- Uzorci se generiraju u memoriji, bez čitanja ili pisanja na disk, čime se isključuje smetnja od datotečnog I/O.
- Prije završetka provjerava se da su rezultati deserijalizacije dviju implementacija jednaki, da su posuđena i vlasnička verzija polje po polje identične te da se serijalizirani izlaz može ponovno parsirati.
