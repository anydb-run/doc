# anydb_valkey_proto

Pecyn craidd codiad/dadgodiant protocol llinell AnyDB Valkey(Redis), sy'n darparu dadansoddiad fframiau RESP2/RESP3 yn friddiadol heb gopïo, strwythurau meta-ddata ar gyfer 451 o orchymyn, ac ysgrifennwyr ymateb aml-fersiwn.

## Negodi protocol a chydnawsedd rhagfur â RESP2

- Mae cysylltiadau cleient newydd a galwadau sgript fewnol yn defnyddio RESP2 fel protocol cychwynnol rhagfur, ac yn newid fersiwn y cysylltiad drwy `HELLO 2` / `HELLO 3` a `RESET`.
- Mae `ScriptReply` a'r codwr ymateb yn cynnwys rheol lawn o ostwng i RESP2: mae gwerthoedd gwag, gwerthoedd boolean, rhifau degoglydd dwbl, mapiau, setiau, gwerthoedd sythgedynnol a strignau gair-er-gair o RESP3 yn cael eu hysgrifennu'n awtomatig fel `$ -1`, `:1 / :0`, strignau swmp a chyfresi fflat mewn sesiynau RESP2 yn ôl rheolau Valkey 9.2.
- Cadweir carg gorchymyn a pharamedr yn binïal-ddiogel bob amser (slice `&[u8]` craidd), heb orfodi trosi i UTF-8 na chopïo nodau.
