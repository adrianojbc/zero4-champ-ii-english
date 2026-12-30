# zero4-champ-ii-english
English translation patch for Zero 4 Champ II (PC Engine Super CD-ROM²)


Zero 4 Champ II - English Translation v1.0
==========================================
English translation by adrianojbc / 2026

Platform : PC Engine Super CD-ROM2 (System Card 3.0 required)
Patch    : Zero4ChampII_EN_v1.0.bps (Track 02 only)


WHAT IS TRANSLATED
------------------
- Story, menus, shops, part-time jobs, driving school, garage, dealers,
  casinos and minigames
- Battle text, item, skill and enemy names
- Car, tire, tuning part and cup names
- Graphic text: opening screens, signs and labels
- Staff credits (names in western letters)
- Name entry uses western letters

The script is localized into natural English. Japanese honorifics were
dropped and some jokes were adapted.


GAME MODES
----------
After you pick a file and answer "Yes", the game asks for a mode. It asks
every time you start or load a file, so the same save works in both.

ORIGINAL - "1993 rules"
  Battle numbers are the same as in the Japanese game.

REMIX - "Enhanced balance"
  Fights are less punishing and leveling up matters more:
  - Attack (AP) gained from levels grows 1.5x as fast
  - Defense (AC) gained from levels grows 2x as fast
  - Battles give 2x EXP and 2x money
  - Enemy attack is 75% in the first dungeon and 90% in Denver.
    In the mafia building it is unchanged.
  - Enemy HP is unchanged
  - Final boss of the mafia building: lower defense, and a $5,000 prize
  - First dungeon: fixes a bug in the original game that paid the wrong
    amount of money for some enemies

  Only the battles change. Races, shops and story are the same.


HOW TO PATCH
------------
1. Dump your own copy of the disc in BIN/CUE format (one file per track).
2. Apply the .bps file to Track 02 with Floating IPS (Flips), beat or an
   online BPS patcher.
3. Give the patched file the same name as the original Track 02, so the
   .cue still finds it. Leave all other tracks as they are.
4. Start the game from power-on. Do not load emulator savestates made
   with the Japanese version or an older test build. In-game saves work.

Original: Zero 4 Champ II (Japan) (Track 02).bin
  CRC32  A3ECC4EB
  SHA-1  f64e3bb8c3634c99b00cf7316a6e1848688e72d6

Patched Track 02:
  CRC32  9020EB4F
  SHA-1  24c2f0ab3a91c9b8c32d44a6f39c4585ee3cbe86


SECRET NAMES (enter as the player name)
---------------------------------------
  LIST    List of secret names
  BGM     Music library
  ISEKI   Full power
  STAFF   Staff roll
  GHOST   Enables cheats (Select button)
  RICH    Start with $1,000,000
  SOUND   Sound test


MEMBERS-ONLY CASINO (spoiler)
-----------------------------
When asked who referred you, enter:
  MACK    Lets you in
  KAMI    Lets you in and returns the money you lose


NOTES
-----
- Some names were shortened to fit the original screen space.
- Long names in the credits use an initial.
- Tested on real PC Engine hardware, PC Engine mini and BizHawk
  (PCEHawk core).


CREDITS
-------
Translation, REMIX concept and testing : adrianojbc

This is an unofficial fan translation. All rights to the game belong to
their respective owners. Do not distribute it with the game files.
