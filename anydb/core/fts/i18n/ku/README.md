# anydb_fts_core

Navenda pirzimanî ya parçelkirina peyvan û lêgerîna tevahî, ku ji dialektên taybet ên SQL û motorên depokirinê serbixwe ye. Di asta binîn de ji bo parçelkirina metnên bi Çînî û zimanên tevlihev [mcut](https://crates.io/crates/mcut) bi kar tîne û bi [lexf](https://crates.io/crates/lexf) yekgirtina şêweyên peyvan pêk tîne; ev yek ji `core/expr`, `engine/fts` û modûla lêgerîna tevahî ya Valkey re tê parvekirin.

## Taybetmendiyên bingehîn

- `TsConfig`eke yekgirtî (piştgirî ji bo tespîtkirina xweber a ziman, Çînîya sade û kevneşopî, herwiha Îngilîzî, Fransî, Almanî, Spanî, Rûsî, Erebî, Îbrânî, Japonî û Koreyî)
- Çêkirin û serialîzekirina `TsVector` (agahiyên cihê têgehan ku ji 1 dest pê dikin diparêze, da ku lêgerîna nêzîkatiya hevokan bi `<->` û `<N>` were piştgirîkirin)
- Vekolîn û nirxandina `TsQuery` (hevgirtina pêşgirî, parzûnkirina li gorî giranî, operatorên Boolean û hevokan, herwiha pûana têkiliyê ya `ts_rank`)
