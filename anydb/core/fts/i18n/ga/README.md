# anydb_fts_core

Croílár ilteangach do roinnt focal téacs iomláin agus do chuardach, atá neamhspleách ar dhialaite SQL ar leith nó ar inneall stórála ar leith; bunaithe ar [mcut](https://crates.io/crates/mcut) chun téacs Shínise agus téacs measctha a roinnt, i gcomhaire le [lexf](https://crates.io/crates/lexf) chun foirmeacha focal a chomhchuibhisiú, agus ar fáil chun athúsáid a dhéanamh leis ag `core/expr`, `engine/fts` agus modúl cuardaigh téacs iomláin Valkey.

## Príomhchumais

- `TsConfig` aonfhoirmeach (ag tacú le braite uathoibríoch teanga, le Shínis shimplí agus le Shínis thraidisiúnta, agus le teangacha amhail Béarla, Fraincis, Gearmáinis, Spáinnis, Rúisis, Arabais, Eabhráis, Seapáinis agus Cóiréis)
- `TsVector` a thógáil agus a shérialú (ag coinneáil faisnéise suíomh focal 1-bhunaithe chun cuardaigh inbhunaithe frásaí `<->` agus `<N>` a chumasc)
- `TsQuery` a anailísiú agus a mheas (maithiúnas réamhfhocail, scagadh meáchain, oibreoirí booleacha agus frásacha, agus scóráil gaolmhaireachta `ts_rank`)
