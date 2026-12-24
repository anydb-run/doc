# anydb_valkey_proto

Pacáiste lárnach chún prótacail líne AnyDB Valkey(Redis) a chódú agus a dhíchódú, a sholáthraíonn anailís sreangán RESP2/RESP3 gan chóipeáil, struchtúir meiteashonraí do 451 ordú, agus scríbhneoirí freagartha illeagain.

## Comhaontú prótacail agus comhoiriúnacht réamhshocraithe le RESP2

- Úsáidtear RESP2 mar phrotacal réamhshocraithe tosaigh le haghaidh nascadh cliant nua agus glaoiteacha scripte inmheánacha araon, agus athraítear leagan an naisc trí `HELLO 2` / `HELLO 3` agus `RESET`.
- Tá rialacha iomlána ísleáite RESP2 ionsuite in `ScriptReply` agus san encoder freagartha: scríobhtar luachanna folmha, booleacha, uimhreacha snámhphointe dúbailte, léarscáileanna, tacair, brúiteanna agus sreanganna le fíorfhocail ó RESP3 go huathoibríoch i seisiún RESP2 mar `$ -1`, `:1 / :0`, sreanganna slán agus sraitheanna cothromaithe, de réir rialacha Valkey 9.2.
- Coinnítear orduithe agus luchtanna sonraí argóintí go léir sábháilte ó thaobh bhinéid de (mar shliotáin bhunaidh `&[u8]`), gan iad a fhorchur go UTF-8 ná carachtair a ghearradh.
