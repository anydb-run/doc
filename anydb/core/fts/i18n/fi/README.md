# anydb_fts_core

Kieliryhmäkohtainen kokonaistekstien tokenisointia ja hakua käsittelevä ydin, joka on irtautettu tietystä SQL-murteesta ja tallennusmoottorista. Pohjana on [mcut](https://crates.io/crates/mcut) kiinalaisen ja sekatekstin tokenisoimiseksi sekä [lexf](https://crates.io/crates/lexf) sanamuotojen normalisoimiseksi. Sen käyttävät myös `core/expr`, `engine/fts` ja Valkeyn kokonaistekstihakumoduuli.

## Keskeiset ominaisuudet

- Yhtenäinen `TsConfig` (tukee automaattista kielentunnistusta sekä yksinkertaistettua ja perinteistä kiinaa, englantia, ranskaa, saksaa, espanjaa, venäjää, arabiaa, hepreaa, japania ja koreaa)
- `TsVector`in rakentaminen ja sarjakuvaus (säilyttää 1-pohjaiset sanapaikkatiedot `<->`- ja `<N>`-lauseiden etäisyyshausta varten)
- `TsQuery`-kyselyiden jäsennys ja arviointi (etuliitteen vastaavuus, painotusfiltraus, booleiset ja lauseoperaattorit, `ts_rank`-askeuttomuuslaskenta)
