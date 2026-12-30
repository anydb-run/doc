# nt_bench

Įvertinant parserius ir serijavimo bibliotekas, vien laiko matavimas neatspindi atminties spaudimo, kurį sukelia kėlinio priskyrimai.

`nt_bench` yra [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ir [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) palyginimo etalonas.

Naudojant [`nested-text`](https://docs.rs/nested-text) kaip bazę, vienu metu matuojamas vidutinis laiko intervalas ir kėlinio priskyrimų skaičius per operaciją.

Prieš baigiant etaloninį testą, kryžmenis deseriaavimo ir serijavimo grandininių rezultatų patikrinimas užtikrina, kad abu palyginami objektai būtų semantiškai identiški.

## Naudojimas

```bash
cargo run --profile bench -p nt_bench
```

Pavyzdžiai generuojami atmintyje: 200 įdėvinių žodynių, kiekviename – du ekrainiai, trijų elementų sąrašas ir dviejų raktų požodynis (kuris `desc` – trijų eilučių reikšmė).

Kiekviena operacija pirmiausia šildoma 10 kartų, po to matuojama 200 ratų, spausdinant vidutinį laiko intervalą ir priskyrimų skaičių vienai operacijai.

## Našumo palyginimas

Matavimai atlikti `aarch64` platformoje, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Veiksmas                        | Ši realizacija                | [`nested-text`](https://docs.rs/nested-text) | Alternacijų skaičius |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintaksos patikra               | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849          |
| Analizė į vertybių medį         | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849        |
| Deserializacija (valdymą)       | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682      |
| Deserializacija (pasinaudojimą) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682        |
| Serializacija                   | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415          |

Absoliutūs laiko intervalai keičiasi priklausomai nuo techninės įrangos ir kompiliavimo parametrų; santykiniai daugikliai yra informatyvesni.

## Aprašymas

- Bazine vertė naudojama iš `nested-text` `loads`, `from_str` ir `to_string`, su to paties optimizavimo konfigūracija kaip šioje repozitorijoje.
- Priskyrimų skaičiavimas atliekamas per `GlobalAlloc` apvalkalą; tiek `alloc`, tiek `realloc` skaičiuojami kaip vienas.
- Pavyzdžiai generuojami atmintyje, nedarant disko I/O, išvengiant failo skaitymo ir rašymo triukšmo.
- Prieš pabaigą patikrinama, kad abi implementacijos duoda sutapdančius deseriaavimo rezultatus, kad paskolinta ir savinios versijos yra laukais identiškos, ir kad serijavimo išėjimas gali būti grąžintai parsiuotas.
