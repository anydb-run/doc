# anydb_valkey_proto

AnyDB Valkey(Redis) liiniprotokollide kodeerimise ja dekodeerimise põhipakett, mis pakub voolupõhist nullkoopiata RESP2/RESP3 raamide analüüsi, 451 käsu metainfostruktuure ning mitmeversioonilisi vastuse kirjutajaid.

## Protokolliläbirääkimine ja vaikimisi RESP2 ühilduvus

- Uued klientühendused ja sisemised skriptikõned kasutavad ühtsealt vaikimisi algprotokollina RESP2, ühenduse versiooni vahetatakse käskudega `HELLO 2` / `HELLO 3` ja `RESET`.
- `ScriptReply` ja vastusekodeerija sisaldavad sisseehitatud täielikke RESP2 tagasivõtmise reegleid: RESP3 tühiväärtused, boole'väärtused, topeltpikkusega komaarvud, kaardistused, hulgad, tõuked ja sõnasõnalised stringid kirjutatakse RESP2 seansis automaatselt Valkey 9.2 reeglite kohaselt kujul `$ -1`, `:1 / :0`, plokistringidena ja lamedate massiividena.
- Käsude ja parameetrite kasuload säilitatakse alati binaarselt ohutult (algsed `&[u8]` lõiked) ning neid ei teisendata sunniviisiliselt UTF-8 kodeeringusse ega kärbita märke.
