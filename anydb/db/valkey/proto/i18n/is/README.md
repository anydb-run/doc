# anydb_valkey_proto

Kjarnapakki AnyDB Valkey(Redis) fyrir kóðun og afkóðun línuprótons, sem veitir streymisbundna núllafritandi greiningu á RESP2/RESP3-kerrum, gagnasnið fyrir 451 skipun og svarritara fyrir margar útgáfur.

## Prótolsamkomulag og sjálfgefin samhæfni við RESP2

- Bæði nýjar viðskiptavinn tengingar og innri skiptaköll nota RESP2 sem sjálfgefna upphafsprótól, en tengingarútgáfa er skipt um með `HELLO 2` / `HELLO 3` og `RESET`.
- `ScriptReply` og svarritarinn innihalda fullfjölgaðar niðurstigunarreglur fyrir RESP2: tóm gildi, booleans, tvístöðugleifur, kort, mengi, sendi og staf-fyrir-staf-strengir úr RESP3 eru sjálfkrafa rituð í RESP2-samskiptum samkvæmt reglum Valkey 9.2 sem `$ -1`, `:1 / :0`, hóprestir og flatar fylkir.
- Skipanir og stikagögn eru alltaf haldin örugg í tvíundarformi (upphaflegir `&[u8]`-skurðir), án þess að umbreyta þeim í UTF-8 eða skera af stafina.
