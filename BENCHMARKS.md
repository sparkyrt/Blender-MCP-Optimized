# Mesures historiques

Source — bilans transmis par le propriétaire dans la conversation de préparation. Chiffres retranscrits, sans nouvelle exécution ni audit des journaux. Codex CLI 0.177.4, gpt-6.3-astra, effort moyen.

## Visage stylisé

Une exécution par configuration. Buste créé depuis une scène vide, 150 images à 25 i/s avec regard, clignement, surprise, sourire, clin d’œil et retour au repos. Six vues frontales (1, 40, 70, 95, 115, 150) et une vue de trois quarts à 115. Maximum trois cycles de correction.

| Configuration | Bruts | Cache | Entrées hors cache | Sorties | Hors cache + sorties | Appels MCP |
|---|---:|---:|---:|---:|---:|---:|
| 01 Blender officiel | 381137 | 354541 | 18788 | 7808 | 26596 | 28 |
| 02 Frugal | 526218 | 494709 | 20837 | 10672 | 31509 | 55 |
| 03 Ahujasid complet | 380428 | 351441 | 20041 | 8946 | 28987 | 51 |
| 04 Ahujasid filtré | 469068 | 436634 | 23220 | 9214 | 32434 | 41 |
| 08 Unreal Micro | 1225178 | 1175050 | 37078 | 13050 | 50128 | 81 |

Le total brut additionne les entrées et les sorties. Le cache est inclus dans les entrées et le raisonnement dans les sorties. Aucun de ces compteurs ne donne directement le quota Plus consommé.

L’officiel Blender a utilisé un cycle de correction, plusieurs autres essais trois. Le matériel de rendu et les instructions Unreal différaient. La qualité visuelle reste à évaluer. Les valeurs servent de repères exploratoires.

05 Production ne prenait pas en charge le départ à vide. 05B sur sphère a donné un résultat partiel (810062 bruts, 30759 hors cache + sorties). 06 annulé. Le résultat Unreal communiqué porte le numéro 08.

## Exercices techniques sans rendu

| Campagne | Unreal officiel | Blender officiel |
|---|---:|---:|
| V1, sept exercices, tokens bruts | 2149914 | 558243 |
| V1, exercices 1, 4 et 7 | 1001681 | 244915 |
| V2, exercices 1, 4 et 7 | 1008203 | 243302 |

Les trois exercices communs sont les cubes, l’interpolation et le visage simplifié de 100 images. Les 1008203 tokens Unreal regroupent les trois. Les validations des sept exercices V1 ont réussi dans les deux logiciels. Le test des cubes Unreal V2 a ajouté des clés de pose superflues.

## Comparaisons futures

À autoriser séparément. Figer les versions, le brief, la scène de départ, le moteur de rendu, le matériel et les critères visuels. Séparer installation, création et réutilisation. Relever les erreurs, reprises, appels, durée et compteurs. Comparer à l’aveugle les mêmes poses, les transitions et le caractère éditable. Consigner les limites et la dispersion avant toute conclusion. Conserver les données brutes hors Git.
