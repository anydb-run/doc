## Suorituskykyarvio

Arviointiympäristönä käytettiin Apple M2 Max -suoritinta. Mittaukset suoritettiin `bench`-määritystiedostolla (optimointi täydellisen linkkauksen kanssa käytössä). Kaikkien polkujen tulokset vahvistettiin determinististen sormenpätketunnusten vastaavuudella.

- Alkuperäisen näytteen tavut: 338583 B
- Koodatun datan tavut: 78088 B (pakkaussuhde 0.231, noin 4,33-kertainen pienennys)
- Serialisoidun symbolitaulukon koko: 1885 B
- Symbolitaulukon koulutusaika: 1.574 ms
- Pakkauksen läpimeno: 573.0 MB/s
- Dekompressioiden vektoripolun nopeus: 1532.9 MB/s
- Dekompressioiden skaalarpolun nopeus: 1210.6 MB/s (vektorikiihdytys 1,27-kertainen)
