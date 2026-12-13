# anydb_valkey_proto

AnyDB Valkey(Redis) linia-protokola kod- kaj malkod-kerna paketo, kiu provizas fluigan senkopian analizon de RESP2/RESP3-kadroj, metadatumstrukturojn de 451 komandoj kaj plurversian respondskribilon.

## Protokola proponado kaj defaŭlta RESP2-kongrueco

- Novaj klientaj konektoj kaj internaj skriptaj alvokoj unue uzas RESP2 kiel defaŭltan komenca protokolo, kaj ŝanĝas la konektan version per `HELLO 2` / `HELLO 3` kaj `RESET`.
- `ScriptReply` kaj la respondkodigo enhavas kompletajn enkonstruitajn RESP2-malsuprenigajn regulojn: nuloj, buleoj, duoble precizaj flosnumeroj, mapoj, aroj, puŝoj kaj vortecaj ĉenoj de RESP3 estas aŭtomate skribataj en RESP2-sesioj laŭ la Valkey 9.2-reguloj kiel `$ -1`, `:1 / :0`, amasaj ĉenoj kaj plataj vektoroj.
- Komandoj kaj parametroŝarĝoj ĉiam konserviĝas binare sekuraj (krudaj `&[u8]`-tranĉaĵoj), sen UTF-8-a fortigo aŭ fortranĉado de signoj.
