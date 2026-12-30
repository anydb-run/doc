# nt_bench

Bij het evalueren van parsers en serialisatiebibliotheken is alleen de doorlooptijd niet voldoende om de geheugendruk van heapallocaties weer te geven.

`nt_bench` biedt een vergelijkingsbenchmark voor [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) en [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Met [`nested-text`](https://docs.rs/nested-text) als referentie worden de gemiddelde doorlooptijd en het aantal heapallocaties per bewerking tegelijk gemeten.

Vóór het einde van de benchmark worden de ontserialiserings- en serialisatieresultaten kruisgecontroleerd om semantische consistentie tussen beide implementaties te garanderen.

## Gebruik

```bash
cargo run --profile bench -p nt_bench
```

Monsters worden in geheugen gegenereerd: 200 geneste dictionaries, elk met twee strings, een lijst met drie elementen en een subdictionary met twee sleutels (waarbij `desc` een meerregelswaarde van drie regels is).

Elke bewerking wordt eerst 10 keer opgewarmd, daarna 200 ronden getimed, met weergave van de gemiddelde doorlooptijd en het aantal allocaties per enkele bewerking.

## Prestatievergelijking

Gemeten op `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operatie                  | Huidige implementatie         | [`nested-text`](https://docs.rs/nested-text) | Aantal allocaties |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaxisvalidatie         | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849       |
| Parseren naar waardenboom | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849     |
| Deserialisatie (owned)    | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682   |
| Deserialisatie (borrowed) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682     |
| Serialisatie              | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415       |

Absolute doorlooptijden variëren met hardware en compilerinstellingen; relatieve vermenigvuldigingsfactoren zijn meer zignificatief.

## Uitleg

- De referentie gebruikt `loads`, `from_str` en `to_string` van `nested-text`, met dezelfde geoptimaliseerde bouwconfiguratie als dit repository.
- Het aantal allocaties wordt geteld via een `GlobalAlloc`-wrapper; zowel `alloc` als `realloc` tellen als één allocatie.
- Monsters worden in geheugen gegenereerd, zonder schijf-I/O, om storende factoren van bestandslezen en -schrijven uit te sluiten.
- Vóór beëindiging wordt geverifieerd dat de ontserialiseringsresultaten van beide implementaties identiek zijn, dat de len-versie en bezit-versie veld voor veld overeenkomen, en dat de serialisatieoutput herkenbaar is via round-trip-parsen.
