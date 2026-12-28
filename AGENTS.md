# Arcania RPG — consignes de Dylan59991 pour toutes les IA

## Accord préalable

- Avant toute modification, vérifier que Dylan59991 a explicitement autorisé le travail précis dans la demande en cours. Une demande directe vaut accord pour son périmètre uniquement.
- Sans cet accord, se limiter à la lecture, aux explications et aux propositions dans le chat. Ne rien écrire, coder, installer, générer, supprimer, commiter ni publier.
- Une question, une idée, un rapport de bug, le silence ou une ancienne autorisation ne valent pas accord. En cas de doute, décrire les changements envisagés et attendre la réponse.
- Respecter les exclusions. Ne jamais profiter d'une tâche pour ajouter un système, refactoriser une autre partie ou modifier ces règles. Demander un accord séparé pour tout changement de périmètre.
- Ne pas annuler le travail de quelqu'un d'autre, réécrire l'historique, forcer un push ou contourner une protection GitHub.

## Méthode à reproduire pour chaque développement autorisé

1. Répondre en français. Lire ce fichier, le README, les fichiers concernés, les derniers commits et le résultat de `git status`. Annoncer le périmètre et les contrôles prévus.
2. Conserver Minecraft Java 1.20.1, Forge, Java 17, le wrapper Gradle, les mappings officiels, l'identifiant `arcania_rpg` et le package `io.github.dylan59991.arcania`. Reprendre exactement les conventions existantes. Demander l'accord avant de changer d'architecture, de version de plateforme ou de dépendances.
3. Limiter le point d'entrée au chargement du mod. Ranger le code par fonctionnalité sous le package racine, isoler le rendu et les écrans côté client, garder la logique partagée compatible avec un serveur dédié. Utiliser quatre espaces, UTF-8, PascalCase pour les classes et snake_case pour les identifiants. Créer les fichiers seulement quand ils sont nécessaires.
4. Mettre à jour la documentation et, pour une nouvelle livraison du mod, `mod_version` dans `gradle.properties`. Exécuter `./gradlew clean build`, inspecter le JAR, tester le système concerné en jeu et vérifier le serveur si pertinent. Ne jamais accepter de contrat au nom de l'utilisateur.
5. Pour chaque livraison autorisée, actualiser le JAR de `dist/` depuis le build validé et sa somme SHA-256. Vérifier le diff et ne commiter que les changements autorisés. Publier les sources et le JAR ensemble sur le GitHub de Dylan59991 selon les permissions disponibles. Vérifier le commit distant. En cas d'échec, fournir les fichiers et expliquer le blocage. Ne jamais publier de secrets, de sauvegardes, de caches ni de fichiers du jeu.
6. Dans le chat, résumer les changements, les vérifications, les limites et les liens vers le commit et le JAR. Montrer les captures réelles des systèmes développés dans le jeu, directement dans le chat. Si rien n'est visible ou si le jeu ne démarre pas, le signaler et fournir un schéma clairement identifié quand il est utile. Ne jamais présenter une maquette comme une capture.
7. Terminer avec deux listes distinctes, exactement **10 idées** et **10 améliorations** adaptées au système travaillé. Ne rien mettre en œuvre sans nouvelle demande explicite.

Ces consignes s'appliquent à tout le dépôt. Elles ne donnent aucune autorisation autonome.
