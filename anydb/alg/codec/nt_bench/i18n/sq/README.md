# nt_bench

Gjatë vlerësimit të analizuesve dhe bibliotekave të serializimit, matja vetëm e kohës nuk pasqyron presionin e memorieve që shkaktojnë alokimet në grumbull.

`nt_bench` ofron një bazë krahasimi për [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) dhe [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Duke përdorur [`nested-text`](https://docs.rs/nested-text) si bazë, maten njëkohësisht mesatarja e kohës dhe numri i alokimeve në grumbull për secilën veprim.

Përpara përfundimit të benchmark-ut, kryhet verifikim i kryqezuar i rezultateve të deserializimit dhe serializimit në çast, për të siguruar konsistencën semantike të të dyja palëve.

## Përdorimi

```bash
cargo run --profile bench -p nt_bench
```

Shembullat gjenerohen në memorie: 200 fjalore të vendosura brenda njëra-tjetrës, ku secili përmban dy vargje teksti, një listë me tre elementë dhe një nënfjalore me dy çelësa (ku `desc` është vlerë me shumë rreshta, tre rreshe).

Secili veprim ngrohët 10 herë fillimisht, pastaj maten 200 runde, duke shtypur mesataren e kohës dhe numrin e alokimeve për veprim të vetëm.

## Krahasimi i performancës

Test real në `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operacion                 | Kjo implementim                | [`nested-text`](https://docs.rs/nested-text) | Numri i alokimeve |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Verifikim i sintaksës     | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849       |
| Analizë në pemë vlerash   | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849     |
| Dezerializim（e zotuar）  | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682   |
| Dezerializim（e huazuar） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682     |
| Serializim                | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415       |

Koha absolute ndryshon sipas harduerit dhe parametrave të kompilimit; krahasimi horizontal i shumëfisheve ka më shumë vlerë referimi.

## Shpjegim

- Baza përdor `loads`, `from_str` dhe `to_string` të `nested-text`, me të njëjtën konfigurim ndërtimi të optimizuar si kjo depo.
- Numri i alokimeve gjurmohet përmjet mbështjellësit `GlobalAlloc`; si `alloc` ashtu edhe `realloc` llogariten si një.
- Shembullat gjenerohen në memorie, pa lexim/shkrim në diskut, duke përjashtuar ndikimin e hyrje-daljes së skedarëve.
- Përpara përfundimit, verifikohet që rezultetet e deserializimit të të dyja zbatimeve janë njësoj, se varianti i huazuar dhe ai i zotuar përputhen fushë për fushë, dhe se dalja e serializimit mund të përpunohet në çast.
