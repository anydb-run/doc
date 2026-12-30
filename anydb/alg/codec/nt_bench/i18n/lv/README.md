# nt_bench

Vērtējot parsētājus un serializācijas bibliotēkas, tikai izpildes laika mērīšana neatspoguļo kaudzes piešķīrumu radīto atmiņas spiedienu.

`nt_bench` nodrošina salīdzinājuma etalons [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) un [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Par bāzes līniju izmantojot [`nested-text`](https://docs.rs/nested-text), vienlaikus mēra vidējo izpildes laiku un kaudzes piešķīrumu skaitu uz vienu darbību.

Pirms etalona pabeigšanas krusteniski pārbauda deserializācijas un serializācijas aprites rezultātus, lai nodrošinātu, ka abām salīdzināmajām pusēm ir vienāda semantika.

## Lietošana

```bash
cargo run --profile bench -p nt_bench
```

Paraugs tiek ģenerēts atmiņā: 200 ligzdotas vārdnīcas, katra satur divas virknes, trīs elementu sarakstu un apakšvārdnīcu ar divām atslēgām (kur `desc` ir trīs rindu daudzrindu vērtība).

Katra darbība vispirms tiek uzsildīta 10 reizes, pēc tam tiek mērīta 200 kārtās, izdrukājot vidējo izpildes laiku un piešķīrumu skaitu uz vienu darbību.

## Veiktspējas salīdzinājums

`aarch64` faktiskie mērījumi, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operācija                      | Šī implementācija              | [`nested-text`](https://docs.rs/nested-text) | Alocēšanas skaits |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintakses validācija           | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 pret 13,849     |
| Parsēšana uz vērtību koku      | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 pret 13,849   |
| Deserializācija (ar īpašumu)   | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 pret 17,682 |
| Deserializācija (ar aizņēmumu) | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 pret 17,682   |
| Serializācija                  | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 pret 10,415     |

Absolūtais izpildes laiks mainās atkarībā no aparatūras un kompilācijas parametriem; lietderīgāk ir salīdzināt daudzkārtņus.

## Apraksts

- Bāzes līnijā izmanto `nested-text` `loads`, `from_str` un `to_string` ar tādu pašu optimizētas būvēšanas konfigurāciju kā šajā repozitorijā.
- Piešķīrumu skaitu uzskaita ar `GlobalAlloc` iesaiņotāju, un gan `alloc`, gan `realloc` tiek skaitīti vienreiz.
- Paraugs tiek ģenerēts atmiņā, netiek veikta diska lasīšana vai rakstīšana, tādējādi izslēdzot failu lasīšanas un rakstīšanas ietekmi.
- Pirms pabeigšanas pārbauda, vai abu implementāciju deserializācijas rezultāti sakrīt, aizņemtā un īpašumā esošā versija ir vienāda katrā laukā, un serializācijas izvadi var atkārtoti parsēt.
