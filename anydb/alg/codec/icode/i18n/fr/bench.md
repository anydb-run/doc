Basé sur les quatre jeux de données de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; le code d’évaluation se trouve dans [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), voici les résultats de la moyenne géométrique obtenus sur les plateformes Apple M2 Max et AMD EPYC, comparés à `bitcode 0.6.9` : le volume du codage brut est réduit de 33,2 % (`zlib` : réduction de 13,4 % ; `zstd` : réduction de 9,2 %), la désérialisation est accélérée de 1,25 ×, et la compression secondaire avec `zstd` est accélérée de 2,15 ×. Pour le détail complet des performances par scénario, consultez la section « Détails de l’évaluation des performances » à la fin de ce document.

![Comparaison des vitesses de sérialisation, de désérialisation et de compression zstd inter-plateformes](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Comparaison du volume de codage et du volume après compression secondaire](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Ratio d'accélération moyen géométrique sur les deux plateformes (`bitcode / icode` ; une valeur supérieure à `1.00x` indique qu'`icode` est plus rapide) :

| Plateforme | Sérialisation | Désérialisation | Décodage par emprunt | Compression zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
