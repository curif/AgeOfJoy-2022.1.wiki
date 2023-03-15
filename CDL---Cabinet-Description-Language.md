# This document describes the CDL (Cabinet Description Language)

The term CDL refers to the characteristics of a cabinet for a specific game.

## Cabinets contains two main components:

* **Cabinet Model**: Consider a piece of wood furniture that is unpainted and has the shape and components of an arcade cabinet.
* **Cabinet assets**: is a zip file that contains the side art stickers, bezels, marquees, and so on, as well as a description file that describes how to paint, how to place the stickers, marquee color light, tv (crt) position, the video to play on the screen when nobody is playing, etc.

The **models** of the cabinets, such as Galaga and Xevious, are included in the game, developed by an graphic artist, in a way that its design allows you to *re-skin* them. New versions of the game should include new models.

> Starting at version 0.2 models can be included in the cabinet asset too.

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
The keys can only contain non-capital letters and no special characters.

Dependency are indicated using tabs. 

Values can be anything:
* integers
* floats (dot decimal delimited): 3.1416
* strings
* booleans: `true` or `false`.
* a *document* (a group of key/values) 
* a *list of values* (each element of a list starts with a `-`)

A detailed tutorial: [YAML Tutorial: Everything You Need to Get Started in Minutes](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started).

## description.yaml elements
A yaml document usually starts with `---`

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
* `name`: name of the cabinet, usually the same name of the ROM. if the ROM is `dkong.zip`, then the cabinet asset file name is `dkong.zip` too and the name of the cabinet is `dkong`. Please don't confuse files, that usually happens because cabinet assets and ROMs have the same file name, but, by using this way, it's easy to know witch cabinet asset is made for each ROM, just store those files in different folders. 
> Remember: We are unable to distribute ROMs; you must be the owner of the ROM in order to use it.
* `year`: game distribution year[^1]
* `rom`: file name of the rom file.
* `timetoload`: (optional) Time to load is the time that the engine wait after load the game. It tells MAME to load the game, wait N timetoload seconds, and then tells it to insert a coin. There isn't any way to know when MAME finished the boot phase, then the only way is to wait. Obviously not all games take the same, and because of that we need to configure `timetoload`. To obtain a `timetoload` just counts the seconds that the boot phase take.
* `md5sum`: MD5 can be used as a [checksum](https://en.wikipedia.org/wiki/Checksum) to verify [data integrity](https://en.wikipedia.org/wiki/Data_integrity) against unintentional corruption ([Wikipedia](https://en.wikipedia.org/wiki/MD5)). We registered [in this database](https://curif.notion.site/AGE-of-Joy-Rom-compatibility-Database-a3793cebeb5c4a7f9b1cd2c3306d2ee1) the MD5 of each ROM that we knows works well in AGE of Joy. To verify if your ROM is the same that the one we tested, go to [this page](https://curif.github.io/AgeOfJoy-ROMCRC/index.html) and get the MD5 of your ROM, compare it with the registered, must be the same.
* `enablesavestate`: Enable it (true) if AGE of Joy should save the state after the `timetoload` period. This key is optional, defaults to false. [^2]
* `statefile`: file name of the state file. This key is optional, defaults to `state.nv`. [^2]
* `material`: (optional) a material to use for all parts of the cabinet. materials are explained below.

### The `enablesavestate` key
Each game has its own boot process, which is initiated when the arcade gallery owner powers on the cabinet. Bypassing the boot process is a desirable feature that allows the player to skip the boot process every time he or she wants to play.

To avoid this process, AGE of Joy saves the game's state (memory, CPU states, etc.) after the 'timetoload' period of time has passed. The game will re-start at that point the next time it is run, skipping the boot load phase and arriving at the point where the game is ready to accept the first coin. It's similar to how a computer goes and back from hibernation.

### Cabinet models reference

```
style: xevious
```
* `style`: is the name of the *Cabinet Model*. The most common cabinets are bundled in the game and can be reused. Members of the AGE of Joy community frequently reuse cabinet models to create a new one.

```
model:
  file: NeoGeo.glb
  style: mslug
```

* `model`: a document to describe the cabinet model to use when the model is bundled in a cabinet asset (not inside the game). The model key and the style key are mutually exclusive and cannot exists in the same `description.yaml` file at the same time. 
* `file`: Is the file name of the model. These models files are in `glb` (gLTF) binary format. The cabinet asset must contain the file unless a `style` key exists.
* `style`: part of the model document, refers to a previous uploaded cabinet asset model. In the example, the `mslug.zip` file cabinet asset must contain a `NeoGeo.glb` model. This key is optional, defaults to the actual model.

## Introduction videos

Every game runs it's own introduction when nobody is playing, showing the game play or instructions. Because of the limited power of some devices, not all games can be emulated at the same time to display these screens. To solve this problem and to obtain the more accurate experience possible an introduction video is playing when the player is not in game mode (playing the game). These videos are typically obtained using RetroArch (by running the game and recording the introduction part), the result is a `.mkv` file that can be included in the cabinet asset.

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

## Configuring cabinet parts

tips:

* A part is a component of the model, like the left wall, the bezel or the marquee.
* Each part of the cabinet can be configured.
* Not all cabinet models use the same parts.

### Parts
```
parts:
  - name: left
    type: default
    art: 
      file: left.png
      invertx: true
      inverty: true
```
* `parts`: optional. A list of documents describing the parts of the model. If is missing, the engine will configure all the parts using the `material` key in the root of the document. Each `part` document describes the way the part is skinned: can be a `material`, a `color` or an `art`.
* `name`: name of the part to be configured. Each part that is not described in the list is configured according the `material` key (root). Each part registered in 'description.yaml' must have a component in the cabinet model.
* type: can be `bezel`, `marquee` or `default`. Optional key, defaults to `default` if missing.

Type parts:

* default: For a common component, like the left wood.
* bezel: to apply to a component that will show an image with transparency. Usually for a bezel.
* marquee: to show images with background lights. Typically for the marquee, but some cabinets (such as xevious or tron) have more than one.

### Coloring parts
The [RGB color](https://en.wikipedia.org/wiki/RGB_color_model) to apply to the cabinet component.
Example:
```
    color:
      r: 238
      g: 232
      b: 176
      intensity: 1
```
* color: the color document
* r: red color component (integer 0-255)
* g: green color component (integer 0-255)
* b: blue color component (integer 0-255)
* intensity: intensity multiplier, integer, can be negative to obtain darker variants of the color.

### Apply a material to parts
A material is a pre-configured color, may be skinned (with textures) or not. They are included in the game.
Example:
```
  - name: bordercrt
    material: plastic
```
* `material`: the name of one included material in the game.
options:
* black
* base
* lightwood
* darkwood
* plastic

### "Art" parts

The Art document describes how the part is textured. The cabinet developer must provide images based on the requirements of each part.
Example:
```
    art: 
      file: left.png
      inverty: true
      invertx: true
```
* `art`: the art document.
* `file`: file name of the image used as a texture for the part. The file must be included in the cabinet asset.
* `invertx`: flip the image by the x axis (optional).
* `inverty`: flip the image by the y axis (optional).

### Marquee
There are exclusive keys for marquees:
Example:
```
  - name: marquee
    type: marquee
    art: 
      file: left.png
      inverty: true
      invertx: true
    marquee:
      illumination-type: two-lamps
    color:
      r: 238
      g: 232
      b: 176
      intensity: -2
```
The Marquee in CDL is made up of not only the glass where the `art` image is stuck, but also the illumination system inside the cabinet. The illumination is composed by one or two lamps or tubes, and it's possible to avoid the illumination too.

You should use the `color` configuration to change the color of the lamps inside the marquee. Prefer a color that is close to yellow because incandescent lamps in the 1980s produce a warm color in that tone. Instead, choose a white color for fluorescent tubes.

`illumination-type` options: `none`, `one-lamp`, `two-lamps`, `one-tube` and `two-tubes`. Any other value fallbacks to the default: `one-lamp`. 

## Configuring the monitor (CRT)
A cathode-ray tube (CRT) is a [vacuum tube](https://en.wikipedia.org/wiki/Vacuum_tube) containing one or more [electron guns](https://en.wikipedia.org/wiki/Electron_gun), which emit [electron](https://en.wikipedia.org/wiki/Electron) beams that are manipulated to display images on a [phosphorescent](https://en.wikipedia.org/wiki/Phosphorescence) screen ([Wikipedia](https://en.wikipedia.org/wiki/Cathode-ray_tube))

In short: is the screen.

The most used screen for cabinets was the 19i. AGE of Joy comes with that model included in the game, other models could be included in the future.

The crt document comes in two parts: the root for a tube element configuration (orientation, geometry, etc) and the screen to configure how 
the game and video looks when play.
```
crt:
  type: 19i
  orientation: horizontal
  screen:
    damage: low
    inverty: true
    invertx: true
    gamma: 0.5
    brightness: 1.0
  geometry:
    rotation: 
      x: -90
```
* `crt`: the crt model document (optional)
* `type`: 19i (optional) [^3]
* `orientation`: horizontal or vertical.
* `screen`: screen description sub-document.
* `geometry`: geometry description sub-document.
* `gamma`: adjust game color gamma palette. Accepted values are "0.2","0.3","0.4","0.5","0.6","0.7","0.8","0.9","1.0","1.1","1.2","1.3","1.4","1.5","1.6","1.7","1.8","1.9","2.0". Optional, defaults to 0.5
* `brightness`: adjust game bright, accepted values:  "0.2","0.3","0.4","0.5","0.6","0.7","0.8","0.9","1.0","1.1","1.2","1.3","1.4","1.5","1.6","1.7","1.8","1.9","2.0". Optional, defaults to 1.0.

### Screen sub-document
```
  screen:
    shader: damage
    damage: low
    inverty: true
    invertx: true
```
* `screen`: optional document.
* `damage`: those old CRTs in the arcade galleries works for long periods of time, some of them 24/7. They usually fail and it's not uncommon to see the defects during the game play. games uses _shaders_ to simulate effects like the CRT damage. 

* `invertx`: flip the game image by the x axis (optional).
* `inverty`: flip the game image by the y axis (optional).

#### Damage shader
```
  screen:
    shader: damage
    damage: low
```
This shader simulate a faulty TV. The grade of damage is regulated with the damage key and can be:

* `low`: some noise in the screen, it is the default (you can avoid the key)
* `medium`: noise and scanlines
* `high`: noise, scanlines and color slide. The game is hard to play with a screen with high damage.

The damage shader is the default.

In the v0.2 the only option is `low`.
In the v0.3 you can use `medium` and `high` too.

#### Clean shader
It's available starting in the 0.3 version.

The clean shader interferes with the screen less than the damage shader. Use this one if you want to use a TV like if the TV is brand new. 

If you want, you can add some damage to the clean shader too.

```
  screen:
    shader: clean
    damage: none
```
The grade of damage is regulated with the `damage` key and can be:

* `none`: without any interference, it is the default (you can avoid the key)
* `low`: some scanlines
* `medium`: more scanlines than low
* `high`: more scanlines than medium and some bright in the center and obscurity in the borders.

This shader is recommended for Vector Games.

### CRT geometry
If necessary, adjust the size and rotation of the CRT.
```
  geometry:
    rotation: 
      x: -90
      y: 0
      z: 0
    scalepercentage: 100
```
* `geometry`: optional geometry CRT sub-document.
* `rotation`: to configure the rotation optional sub-document. Its possible to configure a rotation for each axis. The value is in degrees, the example rotates the screen -90 degrees in `x` axis. Optional, all axis optional too, defaults to 0.
* `scalepercentage`: increase or decrease the size of the element by a percentage. Optional, default to 100%. Integer, can be negative.

## Coin slot configuration
The place where to drop coins to start games.
The coin slot position is configured in the model.
```
coinslot: coin-slot-double
coinslotgeometry:
  rotation:
    x: -90
```
* `coinslot`: coin slot model to apply: `coin-slot-double` or `coin-slot-small`
* `coinslotgeometry`: the same `geometry` sub-document than in CRT.

## References

[^1]: only for information, don't affect the game.
[^2]: ignored in v0.2
[^3]: the only available option.
 
