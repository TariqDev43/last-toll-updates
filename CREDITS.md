# Credits and licences

**Last Toll** is built by Tariq. https://builtbytariq.com

## Made with Godot Engine (MIT)
This game uses Godot Engine, https://godotengine.org

Copyright (c) 2014-present Godot Engine contributors.
Copyright (c) 2007-2014 Juan Linietsky, Ariel Manzur.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Godot's own list of the third-party software inside the engine (licence texts and copyright notices) is in `LICENSES-GODOT.txt`, next to the game.

## Grave warden animations: KayKit (CC0 1.0)
Seven clips of the warden (a wide swing, a thrust, an overhead chop, idle, a heavy walk, a hit reaction and a fall), and the hero's one-handed thrust after a parry, come from KayKit Character Animations 1.1 by Kay Lousberg, retargeted by us onto our own skeleton (tools/retarget.gd). Public domain (CC0 1.0, https://creativecommons.org/publicdomain/zero/1.0/), no credit required; given here with thanks. https://www.kaylousberg.com
The warden's body is made of ready-made parts, recoloured and cut down by us (tools/build_warden.py): the Peasant body, arms and legs, the Ranger boots, one pauldron and the hooded head from Quaternius Modular Character Outfits (Fantasy, CC0 1.0, https://quaternius.com), and a Lantern_01 model from Poly Haven (CC0 1.0, https://polyhaven.com), cut to 700 triangles. Its torn coat skirt, short cape and its rusted blade are our own work (tools/build_warden.py).

## Hero and animations: Quaternius (CC0 1.0)
The hero model (Ranger outfit, recoloured and cut down by us), the weapon and its 14 animation clips come from the free packs by Quaternius (Universal Animation Library 1 and 2, Universal Base Characters, Modular Character Outfits). Public domain (CC0 1.0), no credit required; given here with thanks. https://quaternius.com

## Statue, castle door, fort walls and towers, chandelier, fallen log, stone textures: Poly Haven (CC0 1.0)
Models and 1k textures from https://polyhaven.com (CC0 1.0): `gothic_statue`, `large_castle_door`, `modular_fort_01`, `lantern_chandelier_01`, `dead_tree_trunk`, textures `cobblestone_floor_08` and `church_bricks_02`. We cut the models down (fewer triangles), shrank the textures to 512 px and made the colours cooler and darker.

## Made for this game
Pointed arches, pillars, gravestones, candle stands, bare trees, rose window (`tools/build_parts.py`), the painted night sky, fog and puddle sprites (`tools/build_textures.py`), the rules, animation blending, camera and everything else in `scripts/`: made by us.

## Animations: Mixamo (Adobe)
Animations: Mixamo (Adobe), used under the Mixamo terms. Converted by us onto our own skeleton (tools/mixamo_import.gd).

## Sound effects: ElevenLabs
Sound effects generated with ElevenLabs (our account).

## Fight screen (forged iron): made with the ElevenLabs image generator (our account)
- Menu pictures (title and weapons backdrops, weapon and shield pictures): made with the ElevenLabs image generator, not hand drawn.
The iron bars, the two arches, the flask, the bell shield and the weapon pictures on the fight screen (`assets/hud/atlas.png`) are
AI-generated images made with ElevenLabs through its connector, then cut out, brightened and packed by us (`tools/build_hud.py`).
They are not hand drawn. The mouse marks, key box, bar fills and soft shades are drawn by our code.

## Fight screen fonts: SIL Open Font License 1.1
Cormorant Garamond (Copyright 2015 the Cormorant Project Authors) and Crimson Pro (Copyright 2018 the Crimson Pro Project Authors).
Licence texts, shipped with the game: `assets/hud/OFL-CormorantGaramond.txt`, `assets/hud/OFL-CrimsonPro.txt`.

## The troll's body: "Horned Abyssal", Inferno Enemy Pack, CC BY 4.0, Sotudios
Changes by us: cut from 56k to 40k triangles, our skeleton fitted to the model in its own shape and proportions (evenly scaled), rigged and weighted by us, recoloured to ash stone with dull embers, our own tiling grain added. Licence: https://creativecommons.org/licenses/by/4.0/

## The hero's body: "Silfur – Dark Knight | Game-Ready Character" by skrom, CC BY 4.0
https://sketchfab.com/3d-models/silfur-dark-knight-game-ready-character-b2248f993dd142e6a62326a0cd4ace49 (author: https://sketchfab.com/skrom00). Licence, as written in the
model file itself: https://creativecommons.org/licenses/by/4.0/ . Changed by us (tools/silfur_hero.py, tools/silfur_dress.py): head, hair and eyes left out, cut from 78k to 25k
triangles, bent to our skeleton, colours taken out and dirtied, maps to 1K. The hood, scarf, torn skirt and belts, and how the cloth swings, are our own work.
The hero worn up to 0.7.0 (Quaternius, above) is still in the game for its skeleton and clips.

## The first enemy set (small enemies)
All CC BY 4.0, https://creativecommons.org/licenses/by/4.0/ . Changed: cut to 12k triangles, maps to 1K and retoned, bent to our skeleton.
- Heavy knight body: "Corrupted Enemy Pack by Sotudios" (Unholy Knight; emblem on the breast painted out).
- Hollow body: "Undead Enemy Pack by Sotudios" (Rotwalker).
- Shield soldier body: "Undead Enemy Pack by Sotudios" (Ossuary Legionary).

The first enemy set's sword, spear, greatsword and kite shield, and their textures, are our own work (tools/build_foe_props.py); nothing downloaded.
