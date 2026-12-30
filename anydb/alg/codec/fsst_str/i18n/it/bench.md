## Valutazione delle prestazioni

L'ambiente di valutazione è Apple M2 Max; i test effettivi sono stati eseguiti con il file di configurazione `bench` (ottimizzazione abilitata durante il linking completo). Tutti i percorsi hanno superato la verifica di coerenza dell'impronta digitale dei risultati deterministici.

- Dimensione del campione originale: 338583 B
- Dimensione dopo la codifica: 78088 B (rapporto di compressione 0,231, riduzione di circa 4,33 volte)
- Dimensione della tabella dei simboli serializzata: 1885 B
- Tempo di addestramento della tabella dei simboli: 1,574 ms
- Throughput di compressione: 573,0 MB/s
- Throughput del percorso di decompressione vettoriale: 1532,9 MB/s
- Throughput del percorso di decompressione scalare: 1210,6 MB/s (accelerazione vettoriale 1,27 volte)
