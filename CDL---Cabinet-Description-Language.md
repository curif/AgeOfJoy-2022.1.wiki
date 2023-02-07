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

style: xevious
```
* `name`: name of the cabinet, usually the same name of the ROM. if the ROM is `dkong.zip`, then the cabinet asset file name is `dkong.zip` too and the name of the cabinet is `dkong`. Please don't confuse files, that happens because usually cabinet assets and ROMs have the same file name, but it's easy to know witch cabinet asset is made for each ROM using this way, just store those files in different folders. 
> Remember: We are unable to distribute ROMs; you must be the owner of the ROM in order to use it.
* `year`: game distribution year (*)
* ROM: file name of the rom file.
* `timetoload`: Time to load is the time that the engine wait after load the game. It instruct MAME to load the game, wait N timetoload secs, and instruct to insert coin. There isn't any way to know when MAME finished the boot phase, then the only way is to wait. Obviously not all games take the same, and for that we need to configure `timetoload`.
* md5sum: MD5 can be used as a [checksum](https://en.wikipedia.org/wiki/Checksum) to verify [data integrity](https://en.wikipedia.org/wiki/Data_integrity) against unintentional corruption. [Wikipedia](https://en.wikipedia.org/wiki/MD5) We register here the MD5 of each ROM that we knows works well in AGE of Joy. To verify if your ROM is the same that we tested, go to [this page](https://curif.github.io/AgeOfJoy-ROMCRC/index.html) and get the MD5 of your ROM, compare it with the registered.

> (*) only for information, don't affect the game.
 
