# anydb_valkey_proto

AnyDB:n Valkey(Redis)-linjaprotokollan koodaus- ja purkupaketti; tarjoaa suoratoimisen nollakopiointisen RESP2/RESP3-kehyksen analysoinnin, 451 komennon metatietorakenteen sekä useiden versioiden vastauskirjoittimen.

## Protokollaneuvottelu ja oletusyhteensopivuus RESP2:n kanssa

- Uudet asiakasyhteydet ja sisäiset skriptikutsut käyttävät oletusarvoisesti RESP2:ta aloitusprotokollana, ja yhteyden versiota vaihdetaan komendoilla `HELLO 2` / `HELLO 3` sekä `RESET`.
- `ScriptReply` ja vastauskoodaaja sisältävät täydelliset RESP2-taaksepäinsovitussäännöt: RESP3:n tyhjät arvot, totuusarvot, kakspistetuken liukuluvut, kartiot, joukot, lähetetyt arvot ja merkkimerkityt merkkijonot kirjoitetaan RESP2-istunnoissa automaattisesti Valkey 9.2 -sääntöjen mukaisesti muodoissa `$ -1`, `:1 / :0` sekä massamerkkijonoina ja tasaisina taulukkoina.
- Komennot ja parametrien hyötykuorma säilytetään aina binaarisesti turvallisina alkuperäisinä `&[u8]`-viipaleina ilman UTF-8-pakotettua muunnosta tai merkkien leikkaamista.
