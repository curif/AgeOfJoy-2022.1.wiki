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
## YAML

CDL is written in YAML. YAML is a very simple way to document information in a way that a person can read/write it easily and a computer too; it's a good interface person-machine. Read more about YAML in [Wikipedia](https://es.wikipedia.org/wiki/YAML).

The special file ```description.yaml``` describes the parts of the cabinet.
