# Blender-MCP-Optimized

## Décision actuelle

Préparer une collaboration privée entre deux personnes. Chacune utilise sa propre copie Git, son compte GitHub et sa session Codex personnelle. Le dépôt transmet les décisions et les modifications. Les conversations restent locales à chaque compte.

## Objectif à terme

Réduire le volume de tokens nécessaire pour piloter Blender via Codex, à fidélité artistique et précision technique comparables au serveur officiel. Le cas prioritaire est l’animation faciale crédible sur personnages réalistes ou stylisés. Le traitement vidéo différé et le transfert éventuel vers Unreal restent des usages futurs.

## Cadre retenu

- D’abord évaluer un serveur Blender, avec le pont officiel si sa compatibilité est confirmée. Une extension propre et un adaptateur Unreal dépendent de résultats ultérieurs.
- Conserver l’accès à bpy, le travail sans souris, les vérifications visuelles, l’édition des animations et la possibilité de corriger les défauts.
- Examiner en priorité les informations répétées, la taille des réponses et les allers-retours. Les essais ne garantissent aucun gain par simple filtrage des outils.
- Repère expérimental proposé pour plus tard — réduire de 20 % les entrées hors cache et sorties cumulées à qualité comparable. Aucun gain encore établi pour un serveur personnalisé.

## Environnement de référence

Poste initial sous Windows, Blender 5.3.1, serveur officiel 1.0.2, extension 1.0.0, Python Blender 3.13.13, Codex CLI 0.177.4, RTX 5080, 32 Go. Ces versions proviennent des bilans historiques. Git et Codex suffisent pour la collaboration documentaire.

## Où écrire

AGENTS.md porte les consignes courtes. TASKS.md fixe les jalons. Les tickets portent les affectations et les critères de fin. Les pull requests gardent les preuves et les relais. BENCHMARKS.md conserve les références chiffrées.
