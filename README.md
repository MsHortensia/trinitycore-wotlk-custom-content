# WoW WotLK TrinityCore Local Server + Custom Content

This is a World of Warcraft: Wrath of the Lich King modification made by me.

This README is divided into 3 sections: finished and unfinished content (the reason it is unfinished is described in the 3rd section), an installation guide, and the author's words.

## 1. Finished and unfinished content

### What is finished:

- Modified character creation/selection screens for worgens, goblins, trolls, and gnomes. The Lost Isles background is changed to the Barrens for goblins, Gilneas is changed to Shadowfang Keep for worgens, and trolls and gnomes now have their Cataclysm-era backgrounds!

  ![Goblin Screen](images/goblinscreen.gif) ![Worgen Screen](images/worgenscreen.gif) ![Troll Screen](images/trollscreen.gif) ![Gnome Screen](images/gnomescreen.gif)

- Upright male orcs for WotLK! They are not hunched anymore! Every animation is fixed except those where they are supposed to lean a little bit, like in battle stance.

  ![Orc Custom](images/omcustom.gif) ![Orc Posture 1](images/omposture1.gif) ![Orc Posture 2](images/omposture2.gif)

- 3 beard variations for male trolls (I can add a small beard as a 4th variant because it is present in many media regarding them).

  ![Troll Male Custom](images/tmcustom.gif)

- Added troll druid! And with an updated moonkin model! (Tusks instead of horns!)

- Dwarven beauty: added a lot of beard and mustache styles for dwarf females, making them really interesting!

  ![Dwarf Female Custom](images/dfcustom.gif)

- Two new hair colors for night elves! Actually, they already existed in the game, but were never added. I've added them for variety and for one important reason described below.

  ![Night Elf Female Custom](images/nefcustom.gif)

- Glyph of Incubus: inscription trainers can teach players how to create a lesser symbol that changes the Summon Succubus spell to Summon Incubus.
  The model and textures were modified to match the aesthetics of an early WoW installment. Really liked that demon design!

  ![Incubus 1](images/incubus1.gif) ![Incubus 2](images/incubus2.gif)

- Goblins and worgens as player characters.

  **Attention:** starting cinematics contain only music. I want to record my voice narrating their stories.

#### Goblins:

Modified models and textures based on their classic look.

![Goblin Male Custom](images/gmcustom.gif) ![Goblin Female Custom](images/gfcustom.gif)

Mostly Blizzlike racial abilities.

Instead of one Hobgoblin Gobber spell, goblins can now buy 4 different hobgoblin pets that can open a bank for their Horde fellas and let their goblin owners ride on their backs!

Here are the new looks and colors:

![Hobgoblin Green](images/hggreen.gif) ![Hobgoblin Grey](images/hggrey.gif) ![Hobgoblin Purple](images/hgpurple.gif) ![Hobgoblin Red](images/hgred.gif)

And a running showcase:

![Hobgoblin Run](images/hgrun.gif)

Goblin players can now acquire a bunch of trikes of different colors! Go to Kall Worthaton and buy them!

Also, 3 Vicious Trikes and the Winter Veil Trike are obtainable with:

```text
.additem 62469
.additem 62470
.additem 62471
.additem 62472
```

commands. I planned to add them as seasonal items to obtain on Halloween and Christmas!

The textures are modified and polished. Every trike uses the Mekgineer's Chopper/Mechano-Hog sound engine.

![Blue Trike](images/trikeblue.gif) ![Green Trike](images/ttrikegreen.gif)

![Purple Vicious Trike](images/vtrikepurple.gif) ![Red Vicious Trike](images/vtrikered.gif) ![Teal Vicious Trike](images/vtriketeal.gif)

![Winter Veil Trike](images/xmastrike.gif)

#### Worgens:

Modified models and textures based on their classic look, and the female model (which did not exist before Cata) has a more beast-like appearance now! Check out those shoulders!

![Worgen Male Custom](images/wmcustom.gif) ![Worgen Female Custom](images/wfcustom.gif)

Different hair customization: new hair colors.

Now the hair color option is active! You can choose the hair color! If you already noticed, parts of their hair have different color highlights: it's a trick so the player can see what hair color their alternate form will have!

Mostly Blizzlike racial abilities.

At the start of the journey, a player can choose who their worgen character was in their previous life: a Gilnean or a night elf! (Explained by the lore, if you are familiar with it!)

The voicelines and animations are present, as well as the special transformation animations!

![Gilnean Worgen Form](images/wgform.gif) ![Night Elf Worgen Form](images/wneform.gif)

You can now fight in your alternate form without turning into the beast, but when you use Darkflight or Running Wild, you will turn back into it!

Fully functional Running Wild ability that scales the running speed with your riding skill! 75 - rank 1, 150 - rank 2! Zoom!

Mountain Horse and Swift Mountain Horse are their mounts!

**Note:** troll and worgen druids change their form colors based on their hair and skin colors, just like in Cataclysm!

Added two factions: Goblin Workers and Gilnean Refugees (note: Goblin Workers is a placeholder name. I already have the new name on my mind, and it is a part of some other stuff related to them, so I don't want to spoil everything!)

### What is not finished:

- Other European language locales, DBC files, and SQL tables.
- ruRU SQL locale.
- The small worgen starting zone camp in Silverpine Forest needs some polishing, but the main quest branch with the teleport to Teldrassil is fully done!
- Class quests, DK quests, faction cloth quartermaster quests, riding letters, and reputation locks on racial mounts for non-worgens and non-goblins are not added because:

I want to add a brand-new goblin starting zone (with lots of fun features), maybe somewhere in Durotar, add some worgen NPCs, and make a small Gilnean Refugees camp in Rut'theran Village.

## 2. Installation guide

Go to the Releases section of this repo and download every archive: TrinityCore or TrinityCore+Bots (one without NPCBot helpers, the other with them; you can download either one of those archives or both and switch between the two variants if you want), SQL, Client, and Locales. Every archive has a README.pdf file with installation guides in it (Locales.7z does not have one; Client.7z has READMEs for both archives).

Installation archives opening order:
- TrinityCore.7z or TrinityCore+Bots.7z (they both contain the same README).
- SQL.7z
- Client.7z and Locales.7z (read README.pdf in Client.7z).

## 3. Author's words

I'm so glad how this project turned out! All of the work (except for some files) was done by me, and I started to mod this fancy game with (almost) zero knowledge (6?) months ago. I wrote earlier that it is unfinished, and the reason is that I want to ask you all for help: I really want this project to grow. I'm not tired of modding and can make it an everyday routine if this gains attention. If you know where to share it, feel free to spread the word! And if you want to donate to me, visit my Boosty page: https://boosty.to/hortensia (it is a Patreon analogue, if you are not familiar with it). It is really appreciated! If it gains enough support, I will be able to make even more cool stuff for Azeroth!

### Special thanks to:

TrinityCore team for making a local server dream come true: https://github.com/TrinityCore/TrinityCore

Also, thanks to all the other core project teams, such as AzerothCore, CMaNGOS, etc.

Trickerer (and everyone who helped them) for creating the NPCBots patch: https://github.com/trickerer/Trinity-Bots

Hextv (and everyone who helped them): https://github.com/Hextv/Adding-a-New-Race-Step-by-Step-Tutorial-3.3.5

heyitsbench (and everyone who helped them): https://github.com/heyitsbench/mod-worgoblin

I modified some of their files and learned from their guides and work.

Scarn, for creating WoW Blender Studio: https://gitlab.com/skarnproject/blender-wow-studio

Very special thanks, because without it, I would never have been able to modify or create any models.

Creators of the programs I've had the pleasure of working with:

ImageMagick, Ghidra, xdelta, Krita, Blender, ChatGPT, FFmpeg, OBS Studio, Audacity, BLP Laboratory, CameraCinematic, HeidiSQL, M2Mod, MPQEditor, Noggit3, SpellEditor, Trinity Creator, WDBXEditor, WoWParser2_ADB_DB2_WDB_DBC_Reader, WoWParser2_CSV_to_DBC, WoWExport, WoW Model Viewer.

My mom!

**P.S.** I'm not affiliated with, endorsed by, or sponsored by Blizzard Entertainment in any way. World of Warcraft, Warcraft, and all related names, characters, models, textures, sounds, music, and other original assets belong entirely to Blizzard Entertainment. All rights to those assets remain with their respective owners.

This is an independent modding project made and maintained by one person (me), and I am just a simple modder making my way through the galaxy. Woosh! 🚀
