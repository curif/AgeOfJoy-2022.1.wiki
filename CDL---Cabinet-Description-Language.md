# This document describes the CDL (Cabinet Description Language)

The term CDL refers to the characteristics of a cabinet for a specific game.

## Cabinets have two parts:

* **Cabinet Model**: Consider a piece of wood furniture that is unpainted and has the shape and components of an arcade cabinet.
* **Cabinet assets**: is a zip file that contains the side art stickers, bezels, marquees, and so on, as well as a description file that describes how to paint, how to place the stickers, marquee color light, tv (crt) position, the video to play on the screen when nobody is playing, etc.

The **models** of the cabinets, such as Galaga and Xevious, are included in the game, developed by an graphic artist, in a way that its design allows you to *re-skin* them. New versions of the game should include new models.

> Starting at version 0.2.0 models can be included in the cabinet asset too.

Without any special knowledge, it is possible to reuse a cabinet model, personalize it, zip the files, and copy it to the headset. Because all cabinets are made in this manner, the game does not include any cabinets assets bundled on it; however, you can create your own or download them starting with a base design. In fact, you can use a "galaga" design and change the side art, bezel, marquee, and so on. And then make a new one.

![](https://img.itch.zone/aW1nLzExMjU5MTA0LnBuZw==/original/EGHPf6.png)

> Note: You don’t need to be a programmer or a graphics designer to make new cabinets assets starting of a base model.

# YAML

CDL is written in YAML. YAML is a very simple way to document information in a way that a person can read/write it easily and a computer too; it's a good interface person-machine. Read more about YAML in [Wikipedia](https://es.wikipedia.org/wiki/YAML).

The special file ```description.yaml``` describes the parts of the cabinet.

## description.yaml

YAML is composed by `keys` and `values` in the form:
```
key: value
```

Dependency are indicated by tabs. 

Values can be anything, included lists of documents (each element of the lists starts with a `-`)

## description.yaml elements

```
---
name: xevious
year: 1982

rom: xevious.zip
timetoload: 18
md5sum: fe6e9e3d5d1faaab2f53d97fed83c562

enablesavestate: false
statefile: state.nv

material: black
```
* `name`: name of the cabinet, usually the same name of the ROM. if the ROM is `dkong.zip`, then the cabinet asset file name is `dkong.zip` too and the name of the cabinet is `dkong`. Please don't confuse files, that happens because usually cabinet assets and ROMs have the same file name, but it's easy to know witch cabinet asset is made for each ROM using this way, just store those files in different folders. 
> Remember: We are unable to distribute ROMs; you must be the owner of the ROM in order to use it.
* `year`: game distribution year (*)
* ROM: file name of the rom file.
* `timetoload`: Time to load is the time that the engine wait after load the game. It instruct MAME to load the game, wait N timetoload secs, and instruct to insert coin. There isn't any way to know when MAME finished the boot phase, then the only way is to wait. Obviously not all games take the same, and for that we need to configure `timetoload`. To obtain a `timetoload` just counts the seconds that the boot phase take.
* md5sum: MD5 can be used as a [checksum](https://en.wikipedia.org/wiki/Checksum) to verify [data integrity](https://en.wikipedia.org/wiki/Data_integrity) against unintentional corruption ([Wikipedia](https://en.wikipedia.org/wiki/MD5)) We register [in this database](https://curif.notion.site/AGE-of-Joy-Rom-compatibility-Database-a3793cebeb5c4a7f9b1cd2c3306d2ee1) the MD5 of each ROM that we knows works well in AGE of Joy. To verify if your ROM is the same that the one we tested, go to [this page](https://curif.github.io/AgeOfJoy-ROMCRC/index.html) and get the MD5 of your ROM, compare it with the registered.
* `enablesavestate`: Enable if AGE of Joy will save the state after the `timetoload` period. Each game has its own boot process, which is the same process that is initiated when the arcade gallery owner turns on the cabinet. To bypass this process, AGE of Joy saves the state of the game after the `timetoload` period. Next time that the game run will start at that point, without the load phase and ready to accept the first coin. This key is optional, defaults to false. (**)
* `statefile`: file name of the state file. This key is optional, defaults to `state.nv`. (**)
* `material`: a material to use for all parts of the cabinet. materials are explained below.

### Cabinet models

```
style: xevious
```
* `style`: is the name of the *Cabinet Model*. The most common cabinets are bundled in the game and can be reused. Members of the AGE of Joy community frequently reuse some cabinet model to create a new cabinet.
```
model:
  file: NeoGeo.glb
  style: mslug
```

* `model`: a document to describe the cabinet model to use when the model is bundled in a cabinet asset (not inside the game). The model key and the style key are mutually exclusive and cannot exists in the same `description.yaml` file at the same time. 
* `file`: file key is part of the model document. Is the file name of the model. These models files are in `glb` (gLTF) binary format. The cabinet asset must contain the file unless a `style` key exists.
* `style`: part of the model document, refers to a previous loaded cabinet asset model. In the example, the `mslug.zip` file cabinet asset must contain a `NeoGeo.glb` model. This key is optional, defaults to the actual model.

## Introduction videos

Every game runs it's own introduction when nobody is playing, showing the game play or instructions. Because of the limited power of some devices, not all games can run at the same time to display these screens. To solve this problem and to obtain the more accurate experience possible an introduction video is playing when the player is not in game mode (playing the game). Those videos are obtained usually using RetroArch (by running the game and recording the introduction part), the result is a `MKV` file that can be included in the cabinet asset.
 
```
video: 
  file: video12.mkv
    inverty: true
    invertx: true
```
* `video`: optional, a document describing the video to play.
* `file`: file name of the video, must be included in the cabinet asset.
* `invertx`: flip the video by the x axis (optional).
* `inverty`: flip the video by the y axis (optional).

## configuring cabinet parts
tips:
* A part is a component of the model.
* Each part of the cabinet can be configured using the CDL.
* Not all cabinet models use the same parts.

### parts
```
parts:
  - name: left
    art: 
      file: left.png
      invertx: true
      inverty: true
```
* `parts`: optional. A list of documents describing the parts of the model. If is missing, the engine will configure all the parts using the `material` key in the root of the document. Each `part` document describes the way the part is skinned: can be a `material`, a `color` or an `art`.
* `name`: name of the part to be configured. Each part that is not described in the list is configured according the `material` key (root).
### color parts
### material parts

### ART parts
Art document describe the way the part is skinned, can be a material, a color or an art.

## References
(*) only for information, don't affect the game.
(**) ignored in v0.2.0.
 
