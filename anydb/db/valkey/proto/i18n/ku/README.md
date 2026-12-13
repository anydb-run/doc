# anydb_valkey_proto

Pakêta bingehîn a kodkirin û vekodîna protokola xêzî ya AnyDB Valkey(Redis), ku analîza çarçoveyên RESP2/RESP3 a herikbar û bê-kopî, avahiya metayetîyên 451 fermanan û nivîskarên bersivê yên pir-versiyonê pêşkêş dike.

## Hevpeymaniya protokolê û lihevhatina bingehîn a RESP2

- Girêdanên nû yên karyar û bangkirinên skriptên hundirîn bi yekgirtîbûn RESP2 wekî protokola destpêkê ya bingehîn digirin, û bi `HELLO 2` / `HELLO 3` û `RESET` versiyona girêdanê diguherînin.
- `ScriptReply` û kodkerê bersivê rêzikên temam ên paşveçûna RESP2 di xwe de hene: nirxên vala, boolean, hejmarên xal-kevnar ên du-qatî, nexşe, kom, push û stringên bi-tûk di civîna RESP2 de, bi awayekî xweber li gorî rêzikên Valkey 9.2 wek `$ -1`, `:1 / :0`, stringên mezin û arrayên pûç tên nivîsandin.
- Ferman û barê parametreyan bi hemû awayî ewlehiya binary têne parastin (slice-ên orîjînal ên `&[u8]`), bêyî veguherandina bi zorê ya UTF-8 an qutkirina karakteran.
