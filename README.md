<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# Lokoise Music Disk

Fabric mod for Minecraft 1.21.10 that adds six Lokoise songs as playable music discs. The repository can also serve as a template for adding your own custom music discs.

## Features

- Six music discs: *Je me give*, *J'aime le creep*, *Jfais des pelles en diams*, *Jgeek un max*, *Tous les zombies* and *SFR Un débit tout pourri*
- Playable in jukeboxes, like vanilla music discs
- Available in the Tools & Utilities creative tab
- Songs stored as OGG files and streamed from `src/main/resources/assets/lokoise_music_disk/sounds/`

## Requirements

- Minecraft 1.21.10 with Fabric Loader and Fabric API
- Java 21 to build

## Installation

1. Install Fabric Loader for Minecraft 1.21.10 and put Fabric API in your `mods` folder.
2. Build the mod (see below).
3. Copy `build/libs/lokoise_music_disk-1.0.0.jar` into `.minecraft/mods/`.

## Build

```bash
./gradlew build
```

The JAR is written to `build/libs/`. On Windows, use `gradlew.bat build`.

## Usage

Take a disc from the Tools & Utilities creative tab or run `/give @s lokoise_music_disk:jemegive`, then play it in a jukebox.

To add your own disc:

- Put the OGG file in `src/main/resources/assets/lokoise_music_disk/sounds/` and declare it in `sounds.json`.
- Create the item class in `src/main/java/com/lokoise/musicdisk/item/`, then register the item and the sound in `LokoiseMusicDiskModItems` and `LokoiseMusicDiskModSounds`.
- Add the creative tab entry in `LokoiseMusicDiskModTabs`, the model in `models/item/` and the translations in `lang/`.

## License

CC0 1.0 Universal
