# anydb_valkey_proto

AnyDB Valkey (Redis) kable-protokoloaren kodetze-deskodetze pakete zentralea; fluxu bidezko zero-kopia RESP2/RESP3 marken analisia, 451 aginduren metadatu-egiturak eta bertsio anitzeko erantzun-idazleak eskaintzen ditu.

## Protokoloen negoziazioa eta RESP2rekin berezko bateragarritasuna

- Bezero-konexio berriak eta barruko eskuizkrien deialdiak RESP2 erabiltzen dute hasierako protokolo gisa, eta `HELLO 2` / `HELLO 3` eta `RESET` bidez aldatzen da konexioaren bertsioa.
- `ScriptReply`-k eta erantzun-kodetzaileak RESP2ra jaisteko arau osoak dituzte barnean: RESP3ko balio hutsak, balio booleoak, bikoitza zehaztasuneko flotatzaileak, mapak, bildumak, bidalketak eta hitzez hitzeko kateak Valkey 9.2ren arauen arabera idazten dira automatikoki RESP2ko saioetan: `$ -1`, `:1 / :0`, kate multzoak eta array lausoak.
- Agindiak eta parametroen kargak bitseguruak mantentzen dira beti (jatorrizko `&[u8]` zatikiak), UTF-8rako beharrezko bihurketarik edo karaktere-trenkamendurik gabe.
