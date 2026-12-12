# anydb_fts_core

Navenda pirzimanî ya parçekirina peyvan û lêgerîna tevahî ya ji dialekta taybet a SQL û motora depokirinê serbixwe ye; di asta binîn de bi [mcut](https://crates.io/crates/mcut) ve metna Çînî û tevlihev parçe dike, û bi [lexf](https://crates.io/crates/lexf) re yekbûna şêweyên peyvan temam dike; herwiha ji `core/expr`, `engine/fts` û modûla lêgerîna tevahî ya Valkey ve tê dubare bikaranîn.

## Kapasîteyên sereke

- Yekkirina `TsConfig` (piştgiriya tespîtkirina xweser a ziman, Çînîya sade û kevneşopî, Îngilîzî, Fransî, Almanî, Spanyî, Rûsî, Erebî, Îbranî, Japonî, Koreyî û zimanên din)
- Avakirin û seriyalîzekirina `TsVector` (agahiyên cihê peyvan ên 1-based diparêjin da ku lêgerîna dûrahiya hevokan bi `<->` û `<N>` piştgirî bikin)
- Şîrovekirin û nirxandina `TsQuery` (hevgirtina pêşgir, parzûnkirina bi giranî, operatorên Boolean û hevokan, û pûandana têkiliyê bi `ts_rank`)
