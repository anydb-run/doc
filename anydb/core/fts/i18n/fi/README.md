# anydb_fts_core

Monikielinen täysitekstin sanoitus- ja kyselyydin, joka on eristetty tietystä SQL-dialektilta ja tallennusmoottorilta. Toteutuksessa käytetään [mcut](https://crates.io/crates/mcut) -kirjastoa kiinalaisen ja sekakielisen tekstin sanoittamiseen sekä [lexf](https://crates.io/crates/lexf) -kirjastoa sanamuotojen normalisointiin. Ydintä jaetaan moduulien `core/expr`, `engine/fts` ja Valkeyn täysitekstihakuosion kesken.

## Ydintoiminnot

- Yhtenäinen `TsConfig` (tukee automaattista kielentunnistusta, yksinkertaistettua ja perinteistä kiinaa sekä englantia, ranskaa, saksaa, espanjaa, venäjää, arabiaa, hepreaa, japania ja koreaa)
- `TsVector`-rakenteen luonti ja sarjaus (säilyttää 1:stä alkavat sanatapahtumat, jotta `<->`- ja `<N>`-lauseiden läheisyyshaku on mahdollista)
- `TsQuery`-kyselyn analysointi ja arviointi (etuliitevastaukset, painotukseen perustuva suodatus, boole- ja lauseoperaattorit sekä `ts_rank`-osuvuusarvo)
