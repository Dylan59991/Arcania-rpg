# Arcania RPG

Mod pour **Minecraft Java 1.20.1**, développé avec **Forge 47.4.32** et **Java 17**.

La version **0.1.0** contient uniquement le point d'entrée Forge et les métadonnées. Aucun système RPG, écran, objet, bloc ou contenu de démonstration n'est inclus.

![Structure et compilation du mod](docs/structure.png)

## Installation

1. Installer le profil [Forge pour Minecraft 1.20.1](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html) avec Java 17.
2. Télécharger [le JAR du mod](dist/arcania-rpg-1.20.1-0.1.0.jar) et le placer dans le dossier `mods` de cette instance. Retirer toute ancienne version du même mod.
3. Démarrer le profil Forge et chercher **Arcania RPG** dans le menu **Mods**.

L'empreinte du fichier se trouve dans [SHA256SUMS](dist/SHA256SUMS). Pour la vérifier sous Linux, exécuter `sha256sum -c dist/SHA256SUMS` depuis la racine du dépôt.

## Développement

Lire [AGENTS.md](AGENTS.md) avant toute intervention. L'accord de Dylan59991 est requis pour chaque tâche. Les propositions restent dans le chat tant qu'elles ne sont pas approuvées.

Utiliser un JDK 17 et ouvrir la racine comme projet Gradle. Le wrapper télécharge Gradle 8.8 et les dépendances lors du premier lancement. Sous Windows, remplacer `./gradlew` par `.\gradlew.bat`.

| Commande | Fonction |
| --- | --- |
| `./gradlew clean build` | Compiler et préparer le JAR pour Forge dans `build/libs/` |
| `./gradlew runClient` | Lancer le client de développement avec affichage graphique |
| `./gradlew runServer` | Lancer le serveur de développement, sous réserve d'acceptation de la licence Minecraft par l'utilisateur |

Les versions et l'identifiant du mod se trouvent dans `gradle.properties`. Le point d'entrée est [ArcaniaRpg.java](src/main/java/io/github/dylan59991/arcania/ArcaniaRpg.java). Les métadonnées sont dans `src/main/resources/`. Les futurs éléments visuels iront dans `assets/arcania_rpg/` et les données de jeu dans `data/arcania_rpg/` sous ce répertoire.

Pour chaque livraison approuvée, garder dans `dist/` uniquement le JAR courant issu de `build/libs/`, puis exécuter `sha256sum dist/*.jar > dist/SHA256SUMS` et actualiser les liens. Les versions antérieures restent disponibles dans l'historique Git.
