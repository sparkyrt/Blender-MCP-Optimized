# Blender-MCP-Optimized

Espace privé de collaboration pour deux personnes. Phase de préparation uniquement.

[Objectifs](PROJECT.md) · [Jalons](TASKS.md) · [Consignes Codex](AGENTS.md) · [Mesures](BENCHMARKS.md) · [Premier essai](COLLABORATION.md)

## Inviter le binôme

Le propriétaire vérifie la mention Private sur GitHub puis ouvre Settings → Collaborators → Add people. Vérifier le pseudo avant d’envoyer l’invitation. Après acceptation, créer une issue « C03 — Vérifier le second poste », l’assigner au binôme et lui réserver COLLABORATION.md.

## Préparer chaque poste

Chacun se connecte à GitHub Desktop et à Codex avec ses propres comptes. Le binôme accepte l’invitation puis utilise File → Clone repository ou les commandes suivantes en remplaçant PROPRIETAIRE.

~~~sh
git clone https://github.com/PROPRIETAIRE/Blender-MCP-Optimized.git
cd Blender-MCP-Optimized
git remote -v
git status -sb
git var GIT_AUTHOR_IDENT
~~~

Si l’identité est absente ou incorrecte, définir localement les valeurs personnelles, avec l’adresse privée fournie par GitHub dans Settings → Emails si souhaité.

~~~sh
git config --local user.name "Mon pseudo"
git config --local user.email "Mon adresse GitHub"
~~~

Ouvrir la racine du clone comme projet Codex, de préférence hors d’un dossier possédant déjà un AGENTS.md. Vérifier le compte actif dans Codex. Chaque membre lance ses propres tâches depuis son poste. Aucune clé partagée ni automatisation distante.

Premier message proposé à chaque Codex

> Vérifie en lecture seule la branche, le statut Git et la phase active dans TASKS.md. Résume les consignes du dépôt en trois lignes. Ne modifie rien.

## Une branche par tâche

main reste stable. Utiliser une branche courte docs/pseudo-numero-sujet ou chore/pseudo-numero-sujet. Remplacer pseudo et 12 par son identifiant et le numéro du ticket. Partir d’un répertoire propre. Si le statut montre des changements inattendus, les préserver et vérifier leur origine avant de continuer.

~~~sh
git status -sb
git fetch origin
git switch -c docs/pseudo-12-accueil origin/main --no-track
~~~

Pour C03, demander à Codex de suivre COLLABORATION.md et de ne modifier que ce fichier. Examiner le résultat.

~~~sh
git diff -- COLLABORATION.md
git add -- COLLABORATION.md
git diff --cached --check
git diff --cached --stat
git commit -m "docs: verifier le second poste"
git push -u origin HEAD
~~~

Ouvrir une pull request vers main avec GitHub Desktop ou la commande ci-dessous. Remplacer le numéro de l’issue dans le modèle.

~~~sh
gh pr create --base main --web
~~~

L’autre personne relit le diff. Pour mettre la branche à jour avant fusion, utiliser git fetch origin puis git merge origin/main depuis la branche propre. En cas de conflit, se coordonner avec l’auteur. Pour annuler cette tentative de fusion, utiliser git merge --abort. Aucun push forcé. Après validation, fusionner avec Squash and merge. Sur chaque poste, depuis une copie propre, synchroniser puis repartir sur une branche neuve.

~~~sh
git switch main
git pull --ff-only origin main
~~~

La relecture est une convention d’équipe. Si le forfait GitHub du propriétaire autorise les règles de protection privées, il peut les appliquer à main après acceptation de l’invitation avec une pull request et une approbation de l’autre membre.

## Reprendre une tâche à faible coût

Indiquer à Codex le numéro de l’issue, le résultat attendu, les fichiers autorisés et le dernier contrôle. Si GitHub est inaccessible, copier uniquement ces éléments. Pour un relais, publier la branche puis noter dans la pull request le résultat, le contrôle, le blocage et la suite. Un seul auteur actif par branche.
