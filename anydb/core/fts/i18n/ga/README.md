# anydb_fts_core

Croílár ilteangach do roinnt focal agus do chuardach téacs iomláin, neamhspleách ar dhialaith SQL ná ar inneall stórála ar leith. Úsáideann a bhunleibhéal [mcut](https://crates.io/crates/mcut) chun téacs Síneach agus measctha a roinnt ina fhocail, agus nascann sé sin le [lexf](https://crates.io/crates/lexf) chun caighdeánú gnéith focal a dhéanamh, le go mbeidh sé ar fáil go coiteann do `core/expr`, `engine/fts` agus modúl cuardaigh téacs iomláin Valkey.

## Príomhfheidhmeanna

- `TsConfig` aontaithe (ag tacú le braite uathoibríoch teanga, le Síonais shimplí agus thraidisiúnta, chomh maith le Béarla, Fraincis, Gearmáinis, Spáinnis, Rúisis, Arabais, Idirís, Seapáinis agus Cóiréis)
- Tógáil agus seicheamhú `TsVector` (ag coinníolladh faisnéis suímh tearmaí a thosaíonn ó 1, chun cuardach comharsanachta frásaí `<->` agus `<N>` a thacú)
- Anailís agus luacháil `TsQuery` (maíomh réamhfhocail, scagadh bunaithe ar mheáchain, oibreoirí Booleacha agus frásaí, chomh maith le scór ábharthaíochta `ts_rank`)
