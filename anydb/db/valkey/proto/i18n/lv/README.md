# anydb_valkey_proto

AnyDB Valkey (Redis) līnijas protokola kodēšanas un dekodēšanas kodolpakotne, kas nodrošina straumētas bez kopēšanas RESP2/RESP3 kadru analīzi, 451 komandu metadatu struktūras un daudzversiju atbilžu rakstītāju.

## Protokola vienošanās un RESP2 noklusējuma saderība

- Jauniem klienta savienojumiem un iekšējiem skriptu izsaukumiem pēc noklusējuma vienmēr tiek izmantots RESP2 kā sākuma protokols, bet savienojuma versiju pārslēdz, izmantojot `HELLO 2` / `HELLO 3` un `RESET`.
- `ScriptReply` un atbilšu kodētājā ir iebūvēti pilnīgi RESP2 lejupslēgšanas noteikumi: RESP3 tukšā vērtība, booleans, dubultās precizitātes peldošais komats, karte, kopa, paziņojums un vārda pa vārdam virkne RESP2 sesijā saskaņā ar Valkey 9.2 noteikumiem tiek automātiski rakstīti kā `$ -1`, `:1 / :0`, masveida virkne un plakans masīvs.
- Komandu un parametru slodze vienmēr tiek saglabāta bināri drošā formātā (sākotnējais `&[u8]` šķēlums), neveicot UTF-8 piespiedu pārveidošanu vai simbolu apgriešanu.
