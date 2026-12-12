# Charte de collaboration

## Flux de travail

1. Créer une branche à partir de `main`.
2. Effectuer les modifications et les valider dans des commits atomiques.
3. Ouvrir une pull request vers `main`.
4. Résoudre les éventuels commentaires ou conflits.
5. Fusionner uniquement après approbation et passage des vérifications.

## Convention de nommage des branches

Les branches doivent être créées depuis `main` et suivre le format suivant :

```text
<type>/<description-en-kebab-case>
```

Types autorisés :

- `feature/` : nouvelle fonctionnalité ou nouveau contenu ;
- `fix/` : correction d'un défaut ;
- `docs/` : documentation ;
- `chore/` : maintenance ou configuration ;
- `test/` : ajout ou modification de tests.

Exemples : `docs/ajout-readme`, `feature/configuration-ci`, `fix/branche-vide`.
Les noms doivent être courts, lisibles et en minuscules.

## Règles de commits

- Faire des commits atomiques : un commit = une modification cohérente.
- Utiliser l'impératif et rester concis dans le sujet.
- Commencer le sujet par un type suivi de deux-points : `docs:`, `feat:`, `fix:`, `test:`, `chore:`.
- Limiter idéalement le sujet à 72 caractères.
- Décrire le pourquoi et les effets importants dans le corps du message si nécessaire.
- Ne jamais ajouter de secret, de fichier généré ou de fichier temporaire.
- Un commit direct sur `main` est interdit ; passer par une branche et une revue.

Exemple :

```text
docs: ajouter le guide de démarrage

Décrire les prérequis et les commandes Git nécessaires.
```

## Critères de revue

Toute modification est soumise à une pull request avant fusion.

Avant validation, le relecteur vérifie que :

- la demande répond à l'objectif annoncé ;
- le contenu est lisible, complet et cohérent avec le dépôt ;
- aucun secret, fichier temporaire ou modification non liée n'est présent ;
- les règles de nommage et de formatage sont respectées ;
- les commandes ou exemples ajoutés ont été vérifiés ;
- aucun conflit n'est laissé dans les fichiers ;
- les vérifications automatisées disponibles réussissent.

Les commentaires doivent être factuels, précis et proposer une amélioration quand possible.
L'auteur corrige les demandes de changements, relance une revue et obtient au moins une approbation avant la fusion.

## Traitement des conflits

1. Mettre à jour la branche locale et sa branche principale :

   ```bash
   git switch main
   git pull --ff-only
   git switch <branche>
   git merge main
   ```

2. Identifier les fichiers en conflit avec `git status`.
3. Lire les deux versions, conserver les changements nécessaires et supprimer entièrement les marqueurs `<<<<<<<`, `=======` et `>>>>>>`.
4. Vérifier le résultat puis indexer les fichiers :

   ```bash
   git add <fichiers-resolus>
   git commit
   ```

En cas de désaccord sur la bonne version, demander l'avis d'un autre contributeur avant de terminer le merge.
Le conflit peut aussi être résolu par rebase si tous les collaborateurs concernés en sont informés :

```bash
git rebase main
```

## Definition of Done

Une tâche est considérée comme terminée lorsque :

- les exigences demandées sont entièrement implémentées ;
- les modifications ont été testées ou vérifiées avec les outils disponibles ;
- la documentation directement concernée est à jour ;
- aucun secret ou fichier temporaire n'est versionné ;
- les conflits sont résolus ;
- une pull request claire décrit le changement ;
- au moins une revue a approuvé la modification ;
- les vérifications automatisées passent ;
- la branche est fusionnée dans `main` et peut être supprimée.