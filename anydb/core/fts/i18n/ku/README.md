# anydb_fts_core

Navenda pirzimanî ya tokenkirina tevahî-nivîsê û lêgerînê ye, ji dialektên taybet ên SQL û motorên depokirinê veqetandî ye. Di nav xwe de, ji bo tokenkirina nivîsa Çînî û zimanên tevlihev [mcut](https://crates.io/crates/mcut) bikar tîne, ku bi [lexf](https://crates.io/crates/lexf) ji bo normalîzekirina morfolojîk tê yekkirin; û ji aliyê `core/expr`, `engine/fts` û modûla lêgerîna tevahî ya Valkey ve tê parvekirin.

## Taybetmendiyên Sereke

- `TsConfig`eke yekgirtî (piştgiriya deteksiyona xweber a zimanê, Çînîya Hêsan/Kevneşopî, û zimanên wekî Îngilîzî, Fransavî, Almanî, Spanyî, Rûsî, Erebî, Îbrî, Japonî û Koreyî)
- Avakirin û serialîzekirina `TsVector` (pozîsyonên termên ji 1ê destpêkirî diparêze da ku lêgerîna nêzîkatiya hevokan bi `<->` û `<N>` piştgirî bike)
- Şîrovekirin û nirxandina `TsQuery` (hevgirtina pêşgir, parçûnkirina li gorî giranî, operatorên Boolean û hevokan, û pîvandina têkildariyê ya `ts_rank`)
