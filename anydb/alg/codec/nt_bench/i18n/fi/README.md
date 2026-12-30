# nt_bench

Kun arvioidaan jäsentimiä ja serialisointikirjastoja, pelkkä ajan mittaaminen ei kuvaa kekovarauksista aiheutuvaa muistipainetta.

`nt_bench` tarjoaa vertailuperusteen projekteille [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ja [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Käyttäen [`nested-text`](https://docs.rs/nested-text)-kirjastoa perustasona mitataan samanaikaisesti keskimääräistä kestoa ja kekovarauskertojen määrää operaatiota kohden.

Ennen benchmarkin päättymistä ristiintarkistetaan deserialisoinnin ja serialisoinnin edestakaisen kierron tulokset, jotta varmistetaan, että vertailtavien osapuolten semantiikka on yhdenmukainen.

## Käyttö

```bash
cargo run --profile bench -p nt_bench
```

Näytteet luodaan muistiin: 200 sisäkkäistä sanakirjaa, joista jokainen sisältää kaksi merkkijonoa, kolmen alkion listan ja kaksiavaimaisen alisanakirjan (jossa `desc` on kolmen rivin monirivinen arvo).

Jokainen operaatio esilämmitetään 10 kertaa, minkä jälkeen ajoitetaan 200 kierrosta ja tulostetaan keskimääräinen kesto sekä allokointikertojen määrä operaatiota kohden.

## Suorituskyvyn vertailu

`aarch64`-alustalla mitattu, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operaatio                   | Tämä toteutus                  | [`nested-text`](https://docs.rs/nested-text) | Allokaatioiden määrä |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaksintarkistus          | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849          |
| Jäsennys arvopuuksi         | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849        |
| Deserialisointi（omistava） | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682      |
| Deserialisointi（lainattu） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682        |
| Serialisointi               | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415          |

Absoluuttinen kesto vaihtelee laitteiston ja käännösparametrien mukaan, joten suhteellisten kertoimien vertailu antaa paremman kuvan.

## Selite

- Perustaso käyttää `nested-text`-kirjaston `loads`-, `from_str`- ja `to_string`-funktioita, ja se on samassa optimoidussa build-konfiguraatiossa kuin tämä repositorio.
- Allokointikertojen määrä lasketaan `GlobalAlloc`-kääreen kautta; sekä `alloc` että `realloc` lasketaan kerran.
- Näytteet luodaan muistiin, eikä levyltä lueta tai sinne kirjoiteta, jolloin tiedostojen luku- ja kirjoitushäiriöt suljetaan pois.
- Ennen lopetusta varmistetaan, että kahden toteutuksen deserialisointitulokset ovat yhtenevät, että lainattu ja omistava versio ovat kenttä kentältä samat ja että serialisointituloste voidaan jäsentää edestakaisin.
