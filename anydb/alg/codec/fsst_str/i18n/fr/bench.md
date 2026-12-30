## Évaluation des performances

L'environnement d'évaluation est un Apple M2 Max. Les tests ont été réalisés avec le fichier de configuration `bench` (optimisation activée lors du lien complet). Tous les chemins ont été validés par empreinte de résultat déterministe, assurant leur cohérence.

- Taille du jeu de données brut : 338583 B
- Taille après encodage : 78088 B (taux de compression de 0,231, soit une réduction d'environ 4,33 fois)
- Taille de la table de symboles sérialisée : 1885 B
- Temps d'entraînement de la table de symboles : 1,574 ms
- Débit de compression : 573,0 Mo/s
- Chemin de décompression vectoriel : 1532,9 Mo/s
- Chemin de décompression scalaire : 1210,6 Mo/s (accélération vectorielle de 1,27 fois)
