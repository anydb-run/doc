## Évaluation des performances

Tests réalisés sur Apple M2 Max avec le fichier de configuration `bench` (optimisation lors de l'activation du lien complet), taux de charge 0,9042 ; aucune perte lors des insertions et suppressions, résultats vectoriels et scalaires identiques.

- `Vf8` Occupation mémoire : 1,106 B/clé (environ 8,85 bits/clé)
- `Vf8` Débit d'insertion : 57,27 M op/s, débit de suppression : 99,28 M op/s
- `Vf8` Requête ponctuelle : vecteur 533,10 M op/s, scalaire 186,83 M op/s (accélération ×2,85)
- `Vf8` Requête par lots : vecteur 593,25 M op/s, scalaire 209,03 M op/s (accélération ×2,84)
- `Vf16` Occupation mémoire : 2,212 B/clé
- `Vf16` Débit d'insertion : 55,94 M op/s, débit de suppression : 99,08 M op/s
- `Vf16` Requête ponctuelle : vecteur 488,95 M op/s, scalaire 144,43 M op/s (accélération ×3,39)
- `Vf16` Requête par lots : vecteur 530,92 M op/s, scalaire 171,24 M op/s (accélération ×3,10)
