# nt_bench

Parserite ja serialiseerimisteekide hindamisel ei peegelda ainult kuluva aja arvestamine kuhjaeralduse põhjustatud mälusurvet.

`nt_bench` on [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ja [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) võrdlusbaas.

Võttes aluseks [`nested-text`](https://docs.rs/nested-text), mõõdetakse samaaegselt keskmist kuluva aega ja kuhjaeralduste arvu operatsiooni kohta.

Enne benchmarki lõppu ristkontrollitakse deserialiseerimise ja serialiseerimise ringkäigu tulemusi, et tagada mõlema võrreldava poole semantiline ühtsus.

## Kasutamine

```bash
cargo run --profile bench -p nt_bench
```

Valim genereeritakse mälus: 200 pesastatud sõnastikku, millest igaüks sisaldab kahte stringi, ühte kolmeelemendilist loendit ja ühte kahe võtmega alamsõnastikku (kus `desc` on kolmerealise mitmerealise väärtusega).

Iga operatsiooni puhul tehakse esmalt 10 soojenduskorda, seejärel mõõdetakse 200 ringi ning trükitakse keskmine kuluva aeg ja eralduste arv ühe operatsiooni kohta.

## Jõudlusvõrdlus

`aarch64` mõõdetud, `--profile bench`（`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`）：

| Toiming                       | Käesolev implementatsioon     | [`nested-text`](https://docs.rs/nested-text) | Eraldiste arv   |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Süntaksi valideerimine        | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849     |
| Parsimine väärtuspuuks        | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849   |
| Deserialiseerimine (omanud)   | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682 |
| Deserialiseerimine (laenatud) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682   |
| Serialiseerimine              | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415     |

Absoluutne kuluva aeg sõltub riistvarast ja kompileerimisparameetritest; horisontaalsel võrdlemisel on kordajatel suurem väärtus.

## Selgitus

- Baasina kasutatakse `nested-text` funktsioone `loads`, `from_str` ja `to_string`, mis on samas optimeeritud ehituse konfiguratsioonis nagu käesolev hoidla.
- Eralduste arvu loendatakse `GlobalAlloc` ümbriskihi abil; nii `alloc` kui ka `realloc` loetakse üheks korraks.
- Valim genereeritakse mälus, failisüsteemi ei kasutata, et välistada faili lugemise ja kirjutamise häireid.
- Enne lõppu kontrollitakse, et mõlema implementatsiooni deserialiseerimistulemused on identsed, laenatud ja omandatud versioonid on väljade kaupa samad ning serialiseeritud väljundit saab ringkäiguna parsida.
