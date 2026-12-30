## Évaluation des performances

L'environnement d'évaluation est un Apple M2 Max, avec le fichier de configuration `bench` (optimisation activée pour le maillage complet) ; les tests réels sur un échantillon de cent mille clés montrent une concordance totale entre les résultats vectoriels et scalaires.

- Valeurs sur 8 bits (`bits=8`) : 8,2557 bits/clé, surcoût de 0,03196, construction en 15,92 ms
- Recherche ponctuelle sur valeurs de 8 bits : vectoriel 162,65 M op/s, scalaire 21,64 M op/s (accélération de 7,52 fois)
- Recherche par lots sur valeurs de 8 bits : vectoriel 184,05 M op/s, scalaire 21,96 M op/s (accélération de 8,38 fois)
- Valeurs sur 32 bits (`bits=32`) : 32,6283 bits/clé, surcoût de 0,01964, construction en 10,83 ms
- Recherche ponctuelle sur valeurs de 32 bits : vectoriel 67,66 M op/s, scalaire 20,95 M op/s (accélération de 3,23 fois)
- Recherche par lots sur valeurs de 32 bits : vectoriel 85,45 M op/s, scalaire 20,69 M op/s (accélération de 4,13 fois)
