# anydb_fts_core

Monikielinen kokonaistekstin tokenisoinnin ja kyselyn ydin, joka on irrotettu tietyistä SQL-dialekteista ja tallennusmoottoreista. Se käyttää sisäisesti [mcut](https://crates.io/crates/mcut) -kirjastoa kiinalaisen ja monikielisen tekstin tokenisointiin sekä [lexf](https://crates.io/crates/lexf) -kirjastoa morfologiseen normalisointiin. Ydintä jakavat `core/expr`, `engine/fts` ja Valkeyn kokonaistekstihakumoduuli.

## Keskeiset ominaisuudet

- Yhdistetty `TsConfig` (tukee automaattista kielentunnistusta, yksinkertaistettua ja perinteistä kiinaa sekä kieliä kuten englantia, ranskaa, saksaa, espanjaa, venäjää, arabiaa, hepreaa, japania ja korea)
- `TsVector`-rakenteen luonti ja sarjakuvaus (säilyttää 1-pohjaiset termissijainnit, jotta `<->`- ja `<N>`-lauseiden läheisyysnoudot toimivat)
- `TsQuery`-kyselyn käsittely ja arviointi (alkumerkin matchaus, painotukseen perustuva suodatus, Boolean- ja lauseoperaattorit sekä `ts_rank`-tärkeyslajittelu)
