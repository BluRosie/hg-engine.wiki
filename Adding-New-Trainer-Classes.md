## Adding New Trainer Classes
HeartGold and SoulSilver divorce from the previous entries in the series and couple the trainer class directly with a sprite for said class.

In this sense, adding new characters to battle was an inconvenience.  You would have to add a brand new class or decide which one you would not want in your hack to add a new one.

hg-engine now has exposed everything needed to add brand new trainer classes so that you do not need to compromise with the vanilla engine and you can put in an additional 120 or so trainer classes, allowing for as many individual trainer sprites.

There is a very handy commit that handles all of this as a sort of tutorial to follow.  While not part of the main repository for obvious reasons, [it can be accessed here](https://github.com/BluRosie/hg-engine/commit/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249).

Trainer sprites can be animated with a few frames, but that will not be covered here for the time being.

In alphabetical order, the relevant files are...
- [`armips/data/trainers/trainers.s`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/armips/data/trainers/trainers.s) - just trainer data, nothing needs to be done except you can add your trainer class constant here
- [`armips/include/constants.s`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/armips/include/constants.s) - add `TRAINERCLASS_*` constant define here
- [`bytereplacement`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/bytereplacement) - adjust bytes written to allow for more table entries in the music tables
- [`data/graphics/trainer_gfx`](https://github.com/BluRosie/hg-engine/tree/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/data/graphics/trainer_gfx)
- [`data/text/730.txt`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/data/text/730.txt) - trainer class names
- [`data/text/731.txt`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/data/text/731.txt) - trainer class names with their articles
- [`include/constants/sndseq.h`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/include/constants/sndseq.h) - `ANIM_MUSIC_COMBO_*` constant defines
- [`include/constants/trainerclass.h`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/include/constants/trainerclass.h) - `TRAINERCLASS_*` constant define here
- [`src/music_tables.c`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/src/music_tables.c) - special animations/music for either certain wild Pokémon or trainer classes that the player faces
- [`src/pokemon.c`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/src/pokemon.c) - the gender assigned to each trainer class is covered in this file
- [`src/trainermoney.c`](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/src/trainermoney.c) - trainer base prize money table

Now we cover the files that aren't self-explanatory beyond their blurbs above.

### `bytereplacement`
`bytereplacement` has a series of bytes that are written at addresses in overlays.  For an overview of what this does, check out the [Code Injection Guide on the DS Pokémon Hacking Wiki](https://ds-pokemon-hacking.github.io/docs/generation-iv/guides/hgss-code_injection/#bytereplacement).

For adding a trainer class, you just need to add 1 (in hexadecimal) for the tables that you want to expand, between `MainMusicComboTable`, `TrainerClassToMusicCombo`, `PokemonBattleMusic`, and `sTrainerEncounterMusicParam`.  What these tables exactly do is covered later.

### `data/graphics/trainer_gfx`
Each trainer class has its own set of images and JSON files.  There is...
- ###.png
- ###_anim.json
- ###_cell.json
- ###_enc.png
- ###_enc.png.key

First, we start with ###_enc.png.

\###_enc.png is the first 2 frames of your sprite.  It should be a 4bpp 160x80 image (may be 8bpp, i.e. the direct output of Aseprite's indexed sprite when you save it).  It pairs with a .key file that can be copied from any other sprite.

For an example:

![Sprite of Brendan by hyo-oppa!  See https://www.deviantart.com/hyo-oppa/art/WIP-Emerald-Brendan-DPPt-HGSS-Gen-4-Sprite-Sheet-864378236 ](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/data/graphics/trainer_gfx/129_enc.png?raw=true)

\###.png is a garbled version of all of the frames of your sprite.  It is garbled such that the NCER can pull directly from consecutive tiles, or 8x8 squares, for each of its individual OAM's.

For an example:

![Sprite of Brendan by hyo-oppa!  See https://www.deviantart.com/hyo-oppa/art/WIP-Emerald-Brendan-DPPt-HGSS-Gen-4-Sprite-Sheet-864378236 ](https://github.com/BluRosie/hg-engine/blob/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/data/graphics/trainer_gfx/129.png?raw=true)

A somewhat better way to visualize this would be to dump the image with width 64, although this cuts a little bit of the last bit of the image off as 100 is not divisible by 8:

![](https://raw.githubusercontent.com/BluRosie/hg-engine/70c6ea4f8019ed8cbfe3e1fca7c10d88b1a91249/data/graphics/trainer_gfx/128.png)

It is recommended for the time being to stick with the 80x80 image.

The garbled image can be generated with Tinke relatively easy.  Follow the [NCER (cell) editing tutorial from the DS Pokémon Hacking Wiki](https://ds-pokemon-hacking.github.io/docs/generation-iv/guides/ncer_sprite_editing/).

When you have imported your image over the existing one and managed to get it to not be transparent or whatever issues end up arising, export the individual NCGR and NCLR files (RGCN and RLCN in Tinke due to little endian), saving them as their names.

For this tutorial, we export the Dawn sprite from Platinum from the ROM.  So we export 8_640.RGCN and 8_641.RLCN, saving them as 8_640.NCGR and 8_641.NCLR.  In your terminal, you can then extract the image using `nitrogfx` from the hg-engine repository.  Navigating to the hg-engine folder...

```bash
./tools/nitrogfx 8_640.NCGR 129.png -palette 8_641.NCLR -width 10
```

This will output an image to `129.png` and will work if you exported your NCGR and NCLR files to the hg-engine folder directly.  You can replace the filenames with whatever.

The output image in question:

![Garbled Dawn image set for insertion](resources/Adding-New-Trainer-Classes/129.png)

\###_anim.json and ###_cell.json can be easily copied from another sprite that you want to emulate the animation/tile mapping from.  These correspond to NANR and NCER files directly, which can once again be edited in Tinke and visualized accordingly.  Converting the NANR to JSON can also be done using `nitrogfx`:

```bash
./tools/nitrogfx 8_642.NCER 129_cell.json
./tools/nitrogfx 8_643.NANR 129_anim.json
```

Note that the NCER JSON must end with `_cell.json` after the number, while the NANR JSON must end with `_anim.json` after the number.  This will allow the build system to detect everything properly and output the files in order.

### `src/music_tables.c`


### `src/pokemon.c`


### `src/trainermoney.c`

