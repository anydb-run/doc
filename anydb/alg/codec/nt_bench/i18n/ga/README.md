# nt_bench

Nuair a bhfuil parlaitheoirí agus leabharlanna sraitheaithe á meast, ní thaispeanann tairseach ama amháin an straidhn cuimhne ón n-aiséad sa ghuaise.

Tugann `nt_bench` eangú comparáideach do [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) agus do [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Le [`nested-text`](https://docs.rs/nested-text) mar bhunlíne, tomhais an tairseach ama meánach agus líon na n-aiséad sa ghuaise gach oibríocht ar an am céanna.

Roimh dheireadh an bhunús, déan seiceáil chroschreach ar thoradh na de-sraitheaithe agus ar fholtáil an sraitheaithe, chun cinntiú go bhfuil comhchiall ag an dá thaobh den chomparáid.

## Úsáid

```bash
cargo run --profile bench -p nt_bench
```

Ginear na samplaí sa chuimhne: 200 chainníomáire nascacha, gach ceann acu ina bhfuil dhá shreang, liosta trí eilimint agus cainníomáire pháirteach dhá eochra (áit a bhfuil `desc` ina luach il-ghráinn aonair).

Téamh gach oibríocht 10 uair ar dtús, ansin tomhais 200 cuairt, agus priontaigh an tairseach ama meánach agus líon na n-aiséad gach oibríocht aonair.

## Comparáid Fheidhmíochta

Tástáil ar `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Oibríocht                  | An chur i gcrích seo           | [`nested-text`](https://docs.rs/nested-text) | Líon dáileáil   |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Seiceáil sintéise          | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Parsáil go crann luach     | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| Dí-séicseáil（úinéil）     | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| Dí-séicseáil（emortaithe） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| Séicseáil                  | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

Athraíonn an tairseach ama absalóide de réir an áirde agus na n-éaramaíocht; tá comparáid comhfhreagrach níos úsáideach.

## Míniú

- Baintear úsáid as `loads`, `from_str` agus `to_string` ó `nested-text` mar bhunlíne, faoin gcumraic easmhála céanna le ceann an stórais seo.
- Tomhaistear líon na n-aiséad tríd an bpacáiste `GlobalAlloc`, áirithar `alloc` agus `realloc` mar aon uair.
- Ginear na samplaí sa chuimhne, gan aon léamh ná scríobh ar an gcliseáin, chun cur isteach ó leithéid a scagadh amach.
- Roimh dheireadh, seiceáil go bhfuil toradh na de-sraitheaithe céanna ag an dá chur i gcumas, go bhfuil an leagan iarmhairt agus an leagan úinéireachta comhsheachta réamhréim, agus go bhfuil aschur an sraitheaithe inléamh de bhun áirithe.
