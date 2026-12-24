# Repository di documentazione di AnyDB

Repository unificato per la documentazione multilingua di AnyDB: centralizza le sorgenti e le traduzioni nelle cartelle `i18n/` dell'engine principale e dei repository periferici, evitando che un gran numero di file di traduzione gonfi la dimensione dei repository di codice.

## Mappatura delle directory

Le directory `i18n` nelle root e nelle sottocrate di ciascun repository di codice puntano, tramite link simbolici relativi, ai percorsi corrispondenti in questo repository:

- [anydb](https://atomgit.com/anydb/anydb): `anydb/i18n` e `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat): `compat/i18n`
- [bench](https://atomgit.com/anydb/bench): `bench/i18n`
- [ref](https://atomgit.com/anydb/ref): `ref/i18n`

## Traduzione e generazione

Eseguire `i18n-site` nella root del repository (legge `i18n.nt` dalla root, usando `zh` come lingua sorgente per scansionare `./**/i18n`), quindi eseguire `bun x mdt .` in ciascun repository di codice per generare l'ultimo `README.md` da `README.mdt`.
