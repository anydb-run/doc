# anydb_valkey_proto

AnyDB Valkey (Redis) linijinio protokolo kodavimo ir dekodavimo pagrindinis paketas, teikiantis srautinį nulinio kopijavimo RESP2/RESP3 kadrų analizavimą, 451 komandos metaduomenų struktūrą ir kelių versijų atsakymų rašiklį.

## Protokolo derinimas ir numatytasis RESP2 suderinamumas

- Kurant naują kliento ryšį ir atliekant vidinius skriptų kvietimus, kaip numatytasis pradinis protokolas visada naudojamas RESP2, o ryšio versija perjungiama komandomis `HELLO 2` / `HELLO 3` ir `RESET`.
- `ScriptReply` ir atsakymų koduotuve įdiegtos pilnos RESP2 atgalinio pritaikymo taisyklės: RESP3 tuščia vertė, loginė vertė, dvigubo tikslumo slankstelio skaičius, žodynėlis, rinkinys, stūmimo pranešimas ir baitų eilutė RESP2 sesijoje automatiškai užrašomos pagal Valkey 9.2 taisykles kaip `$ -1`, `:1 / :0`, masinės eilutės ir plokščiosios masyvai.
- Komandų ir parametrų naštą visada išlaikoma binariškai saugiai (pradiniai `&[u8]` griežinėliai), be priverstinio konvertavimo į UTF-8 ar simbolių apkarpymo.
