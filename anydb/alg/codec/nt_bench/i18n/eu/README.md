# nt_bench

Parser eta serializazio-liburutegiak ebaluatzean, denbora soilik neurtzeak ez du islatzen heap esleipenek eragindako memoria-presioa.

`nt_bench` [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) eta [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) proiektuei erreferentzia-estandar konparagarria eskaintzen die.

Oinarri gisa [`nested-text`](https://docs.rs/nested-text) hartuta, aldi berean neurtzen dira batez besteko denbora eta eragiketa bakoitzeko heap esleipen kopurua.

Benchmarka amaitu aurretik, deserializazioaren eta serializazioaren joan-etorriko emaitzak gurutzatuta egiaztatzen dira, konparatutako bi aldeen semantika bat datorrela ziurtatzeko.

## Erabilera

```bash
cargo run --profile bench -p nt_bench
```

Laginak memorian sortzen dira: 200 hiztegi habiaratu, elementu bakoitzak bi kate, hiru elementuko zerrenda bat eta bi gakoko azpidikzionario bat ditu (`desc` hiru lerroko balio multilinea da).

Eragiketa bakoitza lehenengo 10 aldiz berotzen da, gero 200 txandatan neurtzen da, eta batez besteko denbora eta eragiketa bakoitzeko esleipen kopurua inprimatzen dira.

## Errendimendu konparazioa

`aarch64`-n neurtuta, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Eragiketa                   | Uneko inplementazioa           | [`nested-text`](https://docs.rs/nested-text) | Banaketa-zenbakia |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintaxia-baluatzea          | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849       |
| Balio-larretan deskribatzea | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849     |
| Deskosketa（jabetza）       | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682   |
| Deskosketa（mailean）       | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682     |
| Serosketa                   | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415       |

Denbora absolutuak hardwarearen eta konpilazio-parametroen arabera aldatzen dira; zeharkako alderaketarako, ratioek erreferentzia-balio handiagoa dute.

## Azalpena

- Oinarriak `nested-text`-en `loads`, `from_str` eta `to_string` erabiltzen ditu, eta biltegi honekin optimizatutako build-konfigurazio berean dago.
- Esleipen kopurua `GlobalAlloc` bilgarri baten bidez zenbatzen da; `alloc` eta `realloc` bietako bakoitza behin zenbatzen da.
- Laginak memorian sortzen dira; diskora ez da irakurtzen ez idazten, fitxategi-irakurketa/idazketaren interferentzia baztertuz.
- Amaitu aurretik egiaztatzen da bi inplementazioen deserializazio-emaitzak bat datozela, mailegatutako bertsioa eta jabetzakoa eremu bakoitzean berdinak direla, eta serializazio-irteera joan-etorrian parseatu daitekeela.
