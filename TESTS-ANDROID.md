# Tests manuels — Carnet de Cuisine (Android)

Ce document complète les contrôles du code. Il ne signifie pas que les scénarios ont déjà été exécutés sur un téléphone.

## Règle de sécurité avant tout essai

- [ ] Créer une sauvegarde complète depuis l'application.
- [ ] Vérifier que le fichier JSON a bien été téléchargé et qu'il n'est pas vide.
- [ ] Conserver cette sauvegarde hors du stockage de l'application (par exemple dans Téléchargements ou sur un autre support).
- [ ] Ne jamais tester une restauration destructive sur le seul exemplaire du carnet.
- [ ] Pour tester une restauration, utiliser de préférence un second appareil ou un environnement de test disposant d'une copie de la sauvegarde.

## A. Vérification de la mise à jour PWA

- [ ] Ouvrir l'application depuis son adresse GitHub Pages.
- [ ] Vérifier que la version affichée est V16.6.59.
- [ ] Fermer complètement l'application installée, puis la rouvrir.
- [ ] Vérifier que les recettes et les images existantes sont toujours présentes.
- [ ] Vérifier que l'application s'ouvre après un rechargement de page.

Résultat attendu : la version affichée correspond à la version déployée et les données locales restent présentes.

## B. Sauvegarde complète

- [ ] Exporter une sauvegarde contenant plusieurs recettes.
- [ ] Inclure au moins une recette avec photo principale.
- [ ] Inclure une recette avec plusieurs photos dans sa galerie.
- [ ] Inclure au moins un PDF source associé à une recette.
- [ ] Vérifier que le nom du fichier contient la version réelle de l'application.
- [ ] Vérifier que le fichier JSON est téléchargé sans message d'erreur.

Résultat attendu : la sauvegarde annonce les volumes cohérents de recettes, photos et PDF. Le nom de fichier et le champ `version` du JSON indiquent la même version.

## C. Importation photo

- [ ] Importer un petit lot de photos de recettes.
- [ ] Vérifier les résultats de l'analyse avant validation.
- [ ] Sélectionner une partie des recettes détectées et valider.
- [ ] Vérifier le nombre de fiches réellement créées.
- [ ] Ouvrir les fiches créées et vérifier les photos.
- [ ] Relancer l'import du même lot et vérifier que les éléments déjà importés sont reconnus.
- [ ] Vérifier que les éléments non sélectionnés restent disponibles dans la file.

Résultat attendu : pas de doublon créé par une simple relance ; les éléments non sélectionnés ne sont pas supprimés silencieusement.

## D. Importation PDF

- [ ] Importer un PDF contenant une recette.
- [ ] Importer un PDF contenant plusieurs recettes si possible.
- [ ] Laisser l'analyse se terminer et vérifier le nombre de recettes détectées.
- [ ] Valider une seule recette puis vérifier que les autres restent dans la file.
- [ ] Ouvrir la fiche créée et ouvrir son PDF source.
- [ ] Relancer l'import du même PDF et vérifier que la recette déjà importée est reconnue.
- [ ] Si une recette ressemble à une fiche existante, vérifier que l'application demande confirmation avant de la compléter.

Résultat attendu : les recettes sélectionnées sont enregistrées, les autres restent disponibles, et les associations PDF sont conservées.

## E. Reprise après interruption

- [ ] Lancer une analyse sur un petit lot de test.
- [ ] Fermer l'application uniquement après avoir vérifié que la file a enregistré son état.
- [ ] Rouvrir l'application et vérifier l'état des éléments.
- [ ] Reprendre l'analyse si l'application le propose.
- [ ] Vérifier qu'un même fichier n'est pas compté deux fois comme deux nouveaux imports.

Résultat attendu : les tâches interrompues restent identifiables et reprenables lorsque leur état le permet. Android peut suspendre une tâche en arrière-plan ; ne pas conclure à une perte tant que la file n'a pas été rouverte et contrôlée.

## F. Restauration sur un environnement de test

- [ ] Utiliser un appareil ou un environnement qui ne contient pas l'unique exemplaire du carnet.
- [ ] Restaurer le fichier JSON exporté.
- [ ] Vérifier le nombre de recettes.
- [ ] Ouvrir plusieurs photos, y compris une photo de galerie.
- [ ] Ouvrir le PDF source associé à une recette.
- [ ] Vérifier les listes de courses et le planning.
- [ ] Si des fiches Muse sont en attente, vérifier aussi leurs photos, galeries et PDF associés.
- [ ] Valider une fiche Muse comportant une photo et vérifier que la photo est toujours présente dans la recette créée.
- [ ] Vérifier l'historique et les files d'import si elles étaient présentes dans la sauvegarde.

Résultat attendu : les données et les médias sont accessibles après restauration, et les liens entre recettes et documents sont conservés.

## G. Contrôles d'échec à ne pas provoquer sur le carnet principal

Ces cas doivent être testés uniquement sur un environnement jetable :
- sauvegarde JSON tronquée ou modifiée ;
- média manquant dans la sauvegarde ;
- stockage presque plein pendant la restauration ;
- interruption volontaire pendant une écriture IndexedDB.

Résultat attendu : l'application refuse une restauration invalide avant de remplacer le carnet existant, ou signale explicitement l'échec. Ne pas effectuer ces tests sur la seule copie des données.

## Compte rendu d'essai

Pour chaque test, noter :
- appareil et navigateur ;
- version affichée ;
- scénario réalisé ;
- résultat observé ;
- message d'erreur exact, le cas échéant ;
- capture d'écran si utile.

Les contrôles statiques du code et la réussite du déploiement ne remplacent pas ces essais réels.
