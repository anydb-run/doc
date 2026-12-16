# anydb_fts_core

Cró iomláin téacs ilteangach do theicniú agus d'iarratais, scoite ó dhialaigh SQL ar leith agus ó innill stórála ar leith. Faoi bhun an scáil, úsáideann sé [mcut](https://crates.io/crates/mcut) chun téacs Síneach agus téacs ilteangach a theicniú, in éineacht le [lexf](https://crates.io/crates/lexf) chun gnáthú morfacholaíoch a dhéanamh, agus roinntear é ag `core/expr`, `engine/fts`, agus modúl cuardaigh iomláin téacs Valkey.

## Príomhghnéithe

- `TsConfig` aonaithe (tacaíonn le braiteadh uathoibríoch teanga, le Síonais Shamhlaithe/Thraidisiúnta, agus le teangacha ina measc Béarla, Fraincis, Gearmáinis, Spáinnis, Rúisis, Arabais, Eabhraise, Seapáinis, agus Cóiréis)
- Tógáil agus seicheamhú `TsVector` (coinníonn suíomhanna téarmaí bunaithe ar 1 chun cuardach garachta frásaí `<->` agus `<N>` a chur ar cíos)
- Pharsáil agus meastóireacht `TsQuery` (comhfhreagras roimhréamh, scagadh bunaithe ar mhéad mheáchain, oibreoirí Booleacha agus frásaí, agus scóráil ábharthaíochta `ts_rank`)
