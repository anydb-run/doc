# nt_bench

Þegar þáttarar og raðgreiningarsöfn eru metin, endurspeglar mæling eingöngu á tímanotkun ekki minnisálagið sem hrúgúthlutun veldur.

`nt_bench` veitir samsætiviðmið fyrir [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) og [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Með [`nested-text`](https://docs.rs/nested-text) sem grunnlínu eru samtímis mæld meðaltímanotkun og fjöldi hrúgúthlutana fyrir hverja aðgerð.

Áður en viðmiðinu lýkur eru niðurstöður afraðgreiningar og raðgreiningar í hringferð krossathugaðar til að tryggja að báðir samanburðaraðilar séu merkingarlega samhljóða.

## Notkun

```bash
cargo run --profile bench -p nt_bench
```

Sýnið er búið til í minni：200 hreiðraðar orðabækur, hver færsla inniheldur tvo strengi, lista með þremur þáttum og undirorðabók með tveimur lyklum（þar sem `desc` er marglínugildi á þremur línum）.

Fyrir hverja aðgerð er fyrst forhitun 10 sinnum, síðan tímasetning í 200 umferðir, og prentuð er meðaltímanotkun og fjöldi úthlutana á hverja aðgerð.

## Afköstarbering

`aarch64` raunmælt, `--profile bench`（`opt-level = 3`、`lto = "fat"`、`codegen-units = 1`）：

| Aðgerð                | Staðandi útfærsla              | [`nested-text`](https://docs.rs/nested-text) | Fjöldi skiptinga |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Munnatriðsstaðfesting | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849      |
| Greining í gildjatré  | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849    |
| Afséríerun（eigandi） | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682  |
| Afséríerun（lán）     | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682    |
| Séríerun              | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415      |

Alger tímanotkun er breytileg eftir vélbúnaði og þýðingarbreytum; samanburður á margföldum hefur meira gildi.

## Skýring

- Grunnlínan notar `loads`, `from_str` og `to_string` úr `nested-text`, í sömu fínstilltu byggingarstillingu og þetta verkefni.
- Fjöldi úthlutana er talinn með `GlobalAlloc` umbúðum; bæði `alloc` og `realloc` teljast einu sinni.
- Sýnið er búið til í minni; ekki er lesið eða skrifað á disk til að útiloka truflun frá skráalestri og skráarskrift.
- Áður en lokið er er staðfest að afraðgreiningarniðurstöður beggja útfærslna séu eins, að lánaða útgáfan og eignuð útgáfan séu eins reit fyrir reit, og að hægt sé að þátta raðgreiningarúttakið í hringferð.
