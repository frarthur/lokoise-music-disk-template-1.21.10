<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# Lokoise Music Disk

Mod Fabric pour Minecraft 1.21.10 qui ajoute six chansons de Lokoise sous forme de disques de musique jouables. Le dépôt peut aussi servir de modèle pour créer ses propres disques.

## Fonctionnalités

- Six disques : *Je me give*, *J'aime le creep*, *Jfais des pelles en diams*, *Jgeek un max*, *Tous les zombies* et *SFR Un débit tout pourri*
- Jouables dans les jukebox, comme les disques du jeu de base
- Disponibles dans l'onglet créatif Outils et utilitaires
- Chansons stockées en OGG et diffusées en streaming depuis `src/main/resources/assets/lokoise_music_disk/sounds/`

## Prérequis

- Minecraft 1.21.10 avec Fabric Loader et Fabric API
- Java 21 pour compiler

## Installation

1. Installe Fabric Loader pour Minecraft 1.21.10 et place Fabric API dans ton dossier `mods`.
2. Compile le mod (voir ci-dessous).
3. Copie `build/libs/lokoise_music_disk-1.0.0.jar` dans `.minecraft/mods/`.

## Compilation

```bash
./gradlew build
```

Le JAR est généré dans `build/libs/`. Sous Windows, utilise `gradlew.bat build`.

## Utilisation

Prends un disque dans l'onglet créatif Outils et utilitaires ou tape `/give @s lokoise_music_disk:jemegive`, puis lis-le dans un jukebox.

Pour ajouter ton propre disque :

- Place le fichier OGG dans `src/main/resources/assets/lokoise_music_disk/sounds/` et déclare-le dans `sounds.json`.
- Crée la classe de l'item dans `src/main/java/com/lokoise/musicdisk/item/`, puis enregistre l'item et le son dans `LokoiseMusicDiskModItems` et `LokoiseMusicDiskModSounds`.
- Ajoute l'entrée dans `LokoiseMusicDiskModTabs`, le modèle dans `models/item/` et les traductions dans `lang/`.

## Licence

CC0 1.0 Universal
