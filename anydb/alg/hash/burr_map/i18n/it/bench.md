## Valutazione delle prestazioni

L'ambiente di valutazione è Apple M2 Max, con il file di configurazione `bench` (ottimizzazione al linking completo) impiegato per i test effettivi; su un campione di centomila chiavi, i risultati vettoriali e scalari sono tutti identici.

- Valori a 8 bit (`bits=8`): 8,2557 bit/chiave, overhead aggiuntivo 0,03196, costruzione 15,92 ms
- Query singola, valori a 8 bit: vettoriale 162,65 M op/s, scalare 21,64 M op/s (accelerazione 7,52×)
- Query batch, valori a 8 bit: vettoriale 184,05 M op/s, scalare 21,96 M op/s (accelerazione 8,38×)
- Valori a 32 bit (`bits=32`): 32,6283 bit/chiave, overhead aggiuntivo 0,01964, costruzione 10,83 ms
- Query singola, valori a 32 bit: vettoriale 67,66 M op/s, scalare 20,95 M op/s (accelerazione 3,23×)
- Query batch, valori a 32 bit: vettoriale 85,45 M op/s, scalare 20,69 M op/s (accelerazione 4,13×)
