Credit Rangi and Polished Crystal
Credit Idain for helping too

The code for this feature was adapted from [Polished Crystal by Rangi](https://github.com/Rangi42/polishedcrystal).

This will change all instances of menus using Pokemon's Types or Pokemon's Statuses (Burn, Poison, Toxic, Sleep, Paralyze, Freeze, Faint) and change the text to custom gfx tiles made by Rangi. If you format the graphic's files the same way as this version, you can edit the tiles however you like.

This code should be compatible with any other features.
Small edits will need to be made for using Physical/Special Split, or using the Fairy Type (or any other custom Types).

## Baseline Information

You'll see where I describe some gfx tiles as "light" or "dark".

Normal Text tiles use 2 colors, White and Black. Their file type is translated from .png to .1bpp because the color coding only takes 1 Bit, Per Pixel (1BPP). 0 is white, 1 is black, etc. 1 bit of color.

Other Graphics tiles, can have 4 colors, and therefore are translated from .png to .2bpp (2 Bits Per Pixel, 0 is white, 1 is Light Grey, 2 is Dark Grey, 3 is Black = 2 bits of Color) Two of colors are always White and Black, the other two are denoted by two shades of gray, the "Light" shade and "Dark" shade. Each shade corresponds to a color defined in .pal (color palette files) or .asm files where we define color palettes. You can use any color for either shade of gray, the light/dark shade itself doesn't affect the actual color you choose, it's just a way to differentiate 4 different colors via White, Black, LightGray, DarkGray.

So why do we have a few .pngs of the Types and Stauses that are using Black where we will have a color?
Because we can change the default color palettes to use other colors instead of White or Black. But this will affect everything on the screen unless we properly denote the areas of the screen where we want to affect the color palettes.

This is done through the CGB Layouts. I highly recommend using and becoming familiar with the emulator/debugger [BGB](https://bgb.bircd.org/) as it has a robust VRAM viewer that helps you properly visualize each tile, where it's coming from, and what the address of the space of the screen its on, and which palette that screen area is currently using, as well as the palettes themselves and the RBG color values for when you want to match colors but dont know the values.

When we load the GFX files, we must load the tiles into VRAM, represented visually by the Tiles Grid, which you can see below in the middle image. Each Tile has a Value, from $00 to $7F. And, each Tile has a Memory Address. For example, the very bottom Tile on the very left, is Tile $70, and its address is $9700. The tile next to it on the right, is Tile $71, its address is $9710, Tile $72 is to the right of Tile $71, its Tile address is $9720, etc.

After the Tile is loaded into VRAM, we decide where it goes on the screen, and when. This is usually done in ```\engine\``` code via .asm files. These files are also where we apply or change the CGB Layout when we transition between screens or menus.

The Screen is broken down into a Grid, and each square has its own (Hardware? or VRAM?) Map Address, but it's much easier for us to refer to an individual space on the screen by specifying Grid coordinates (X,Y). We often use the function ```hlcoord X, Y``` to convert the X,Y coordinates to the Map Address, and by loading a Tile Value into the Map Address, we put that tile on the screen exactly where we want it.

The Screen is actually much larger than we are normally able to see, that's why there is so much empty/placeholder spaces in the first image below. We generally don't need to worry about this unused space, but it's important to remember it's there when calculating the Map Addresses.

The Colors are determined by the CGB Layout, which also essentially uses Grid coordinates to select areas of the Screen to apply a designated Palette to. For each square on the Screen, the Square has Attributes in addition to the Map Address, and the Tile Value. The Attributes is where the Palette chosen is stored in Memory, and this Attribute Table is stored in WRAM. 

## Advanced Information

By changing the Attributes for a square or a designated rectangle/area of the Screen (via the CGB Layout), we can also flip or rotate the Tile's orientation, but this is honestly really underused, even though by using it you can save a lot of space by using the same tile in different orientations instead of loading a different copy of each tile. 

By editing a Square's Attribute (via the CGB Layout), we can also tell it to use the 2nd VRAM bank of Tiles (VRAM1), instead of the default VRAM Bank (VRAM0). This can allow us to do some fancy tile layouts when space is tight. But it's easy to get confused until you get the hang of using this whole other VRAM bank. You can see how each Bank is equal in size, in the middle image below, there are roughly two seperate columns. The left column of Tiles is VRAM0, the default VRAM bank. The column to the right is VRAM1. That's why in the box that says Tile Address, you see 0:9000. The 0 in front of the colon denotes the Tile is in VRAM0 and not VRAM1. If the Tile was in VRAM1, the address would be 1:9000 and the Tile would appear in the column on the right. 

In the example images below, I am used a more advanced layout in my Pokedex, with many more custom tiles than just the Pokemon Type. So, I ended up loading the Type GFX Tiles (which in the example, Crobat, Poison & Flying) into VRAM1 instead of VRAM0. That's why the Type GFX Tiles appear in the right-side column of Tiles.

These are advanced concepts, but you should be aware, as we do eventually touch on and use these concepts, as they are both very powerful.

![bgb_VRAM_View_example1](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/6ab68e5b-3824-45a2-8f02-73e6e9385b49)
![bgb_VRAM_View_example2](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/4e1d9914-9cac-4ded-a5e7-52e458addd70)
![bgb_VRAM_View_example3](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/2182ef59-ffaf-45ee-b297-69b1627adba4)

## **This is a lot of information, so DON'T BE ALARMED IF IT DOESN'T IMMEDIATLEY MAKE SENSE!!!!!!!!**

**If you follow this tutorial to the Tee, using BGB and learning exactly how GFX works in detail isn't necessary.** But I highly recommend it, especially if you want to eventually edit the layouts of menus, the battle screen, the pokedex, stats screen, etc. If you understand how the GFX tiles are implemented and how the CGB layout controls and applies the palettes, you can change the current layout to your personal preference.

## 1. Add GFX Files

- [gfx\battle\types.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/cc2ef5a1-820c-4d9d-8bcf-9548eea1cc89)
- [gfx\stats\types_dark.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/b384c952-0c71-4211-843d-054989bdd09a)
- [gfx\stats\types_light.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/60fe4053-d82c-4b27-b633-f587a5412357)
- [gfx\battle\categories.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/f65ce911-ad0f-4f9f-887f-fda26983c82a)
- [gfx\battle\status.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/be3a54dd-84b2-40e2-a33c-39741ff36fed)
- [gfx\battle\status-enemy.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/4eae2b97-a689-43dd-9354-9f51587a8d66)

- Create ```gfx\rangi_gfx.asm```:
```
TypeIconGFX::
INCBIN "gfx/battle/types.1bpp"

CategoryIconGFX::
INCBIN "gfx/battle/categories.2bpp"

StatusIconGFX:
INCBIN "gfx/battle/status.2bpp"

EnemyStatusIconGFX:
INCBIN "gfx/battle/status-enemy.2bpp"

TypeLightIconGFX::
INCBIN "gfx/stats/types_light.2bpp"

TypeDarkIconGFX::
INCBIN "gfx/stats/types_dark.2bpp"
```
- Create ```gfx\types_cats_status_pals.asm```:

NOTE: Remove the Palette for FAIRY if you're not using Fairy Type.
```
+StatusIconPals:
; OK
	RGB 31, 31, 31
; PSN
	RGB 27, 11, 27
; PAR
	RGB 30, 20, 00
; SLP
	RGB 17, 17, 17
; BRN
	RGB 31, 08, 02
; FRZ
	RGB 09, 18, 31
; FNT
	RGB 31, 31, 31
; TOX
	RGB 27, 06, 28

CategoryIconPals:
; PHYSICAL
	RGB 31, 28, 00
	RGB 27, 04, 02
; SPECIAL
	RGB 27, 31, 31
	RGB 00, 14, 29
; STATUS
	RGB 31, 31, 31
	RGB 21, 21, 14

TypeIconPals:
; NORMAL
	RGB 21, 21, 14
; FIGHTING
	RGB 27, 04, 02
; FLYING
	RGB 22, 17, 30
; POISON
	RGB 22, 07, 19
; GROUND
	RGB 29, 24, 12
; ROCK
	RGB 24, 20, 07
; BUG
	RGB 21, 23, 06
; GHOST
	RGB 15, 11, 18
; STEEL
	RGB 23, 23, 25
; FIRE
	RGB 31, 15, 04
; WATER
	RGB 11, 18, 30
; GRASS
	RGB 11, 25, 11
; ELECTRIC
	RGB 31, 24, 06
; PSYCHIC
	RGB 31, 09, 15
; ICE
	RGB 16, 27, 27
; DRAGON
	RGB 15, 07, 31
; DARK
	RGB 15, 11, 09
; FAIRY
	RGB 31, 20, 29
; UNKNOWN T
	RGB 13, 19, 19
```

## 2. Load Custom Tiles

This is what we are using ```gfx\rangi_gfx.asm``` for, we need to edit ```main.asm``` so everything is loaded when we compile. I loaded in a Bank with enough space to load all of them in the same bank, GFX files can be bulky.

- Edit ```main.asm```:
```
SECTION "Print Party", ROMX

INCLUDE "engine/printer/print_party.asm"
+INCLUDE "gfx/rangi_gfx.asm"
```

## 3. Set-Up Utility Fuctions

- Edit ```home\copy```:

(This function we are adding is from Polished Crystal, it just works and is used a lot.)
```
	pop af
	rst Bankswitch
	ret
	
+FarCopyColorWRAM::
+	ld a, BANK("GBC Video")
FarCopyWRAM::
	ldh [hTempBank], a
	ldh a, [rSVBK]
```

- Edit ```data\predef_pointers.asm```:

This allows us to be able to use certain locally defined functions elsewhere (FIX!!!!! with/without using FarCall? find out) and adds usability and convenience when we do not want to use extra WRAM to pass variables????
```
	add_predef TradeAnimation
	add_predef CopyMonToTempMon
	add_predef ListMoves
-	add_predef PlaceNonFaintStatus
	add_predef Unused_PlaceEnemyHPLevel
	add_predef ListMovePP
	add_predef GetGender
...
	add_predef ConvertMon_1to2
	add_predef NewPokedexEntry
	add_predef Unused_AnimateMon_Slow_Normal
-	add_predef PlaceStatusString
	add_predef LoadMonAnimation
	add_predef AnimateFrontpic
	add_predef Unused_HOF_AnimateAlignedFrontpic
	add_predef HOF_AnimateFrontpic
+	add_predef GetStatusConditionIndex
+	add_predef Player_PlaceNonFaintStatus
+	add_predef Enemy_PlaceNonFaintStatus
	dbw -1, DummyEndPredef ; pointless
```


## 4. Edit ```engine\gfx\color.asm```:

**WARNING:** This is going to seem complicated, but for now just trust the process, and we will learn what each Function does as it comes up.

- Add these Utility Functions in ```engine\gfx\color.asm```:

Add them together as I have them here, somewhere in the middle of the file. I added this entire block right above function ```LoadStatsScreenPals```


```
LoadCPaletteBytesFromHLIntoDE:
	ldh a, [rSVBK]
	push af
	ld a, BANK("GBC Video")
	ldh [rSVBK], a
.loop
	ld a, [hli]
	ld [de], a
	inc de
	dec c
	jr nz, .loop
	pop af
	ldh [rSVBK], a
	ret

LoadStatsScreenStatusIconPalette:
	ld de, wTempMonStatus
	jr LoadPlayerStatusIconPalette.statusindex
LoadPlayerStatusIconPalette:
	ld a, [wPlayerSubStatus2]
	ld de, wBattleMonStatus
.statusindex	
	farcall GetStatusConditionIndex
	ld hl, StatusIconPals
	ld c, d
	ld b, 0
	add hl, bc
	add hl, bc
	;ld de, wBGPals1 palette PAL_BATTLE_BG_STATUS + 2
	ld de, wBGPals1 palette 6 + 2
	ld bc, 2
	jp FarCopyColorWRAM

LoadEnemyStatusIconPalette:
	ld a, [wEnemySubStatus2]
	ld de, wEnemyMonStatus
	farcall GetStatusConditionIndex
	ld hl, StatusIconPals
	ld c, d
	ld b, 0
	add hl, bc
	add hl, bc
	;ld de, wBGPals1 palette PAL_BATTLE_BG_STATUS + 4
	ld de, wBGPals1 palette 6 + 4
	ld bc, 2
	jp FarCopyColorWRAM

LoadBattleCategoryAndTypePals:
	ld a, [wPlayerMoveStruct + MOVE_TYPE]
	and CATG_MASK
	swap a
	srl a
	srl a
	dec a
	ld b, a
	ld a, [wPlayerMoveStruct + MOVE_TYPE]
	and TYPE_MASK
	; Skip Bird
	cp BIRD
	jr c, .type_adjust_done
 	cp UNUSED_TYPES
	dec a
	jr c, .type_adjust_done
	sub UNUSED_TYPES
.type_adjust_done
	ld c, a
	;ld de, wBGPals1 palette PAL_BATTLE_BG_TYPE_CAT + 2 ; if I was properly using Constants lol
	ld de, wBGPals1 palette 5

LoadCategoryAndTypePals:
; we need the white palette lol kill me
; im too dumb to do this any other way
	ldh a, [rSVBK]
	push af
	ld a, BANK(wBGPals1)
	ldh [rSVBK], a
	ld a, LOW(PALRGB_WHITE)
	ld [de], a
	inc de
	ld a, HIGH(PALRGB_WHITE)
	ld [de], a
	inc de
	pop af
	ldh [rSVBK], a
	;

	ld hl, CategoryIconPals
	ld a, b
	add a
	add a
	push bc
	ld c, a
	ld b, 0
	add hl, bc
	ld bc, 4
	push de
	call FarCopyColorWRAM
	pop de

	ld hl, TypeIconPals
	pop bc
	ld a, c
	add a
	ld c, a
	ld b, 0
	add hl, bc
	inc de
	inc de
	inc de
	inc de
	ld bc, 2
	jp FarCopyColorWRAM

LoadMonBaseTypePal:
	ld hl, TypeIconPals
	ld a, c ; c is the type ID
	add a
	ld c, a
	ld b, 0
	add hl, bc
	ld bc, 2
	jp FarCopyColorWRAM

LoadSingleBlackPal:
	ldh a, [rSVBK]
	push af
	ld a, BANK(wBGPals1)
	ldh [rSVBK], a
	xor a
	ld [de], a
	inc de
	ld [de], a
	inc de

	pop af
	ldh [rSVBK], a
	ret

InitPartyMenuStatusPals:
	ld hl, StatusIconPals
	ld c, $1 ; PSN
	ld b, 0
	add hl, bc
	add hl, bc
	ld de, wBGPals1 palette 4 + 2
	ld bc, 2
	call FarCopyColorWRAM

	ld hl, StatusIconPals
	ld c, $2 ; PAR
	ld b, 0
	add hl, bc
	add hl, bc
	ld de, wBGPals1 palette 5 + 2
	ld bc, 2
	call FarCopyColorWRAM

	ld hl, StatusIconPals
	ld c, $3 ; SLP
	ld b, 0
	add hl, bc
	add hl, bc
	ld de, wBGPals1 palette 6 + 2
	ld bc, 2
	call FarCopyColorWRAM

	ld hl, StatusIconPals
	ld c, $4 ; BRN
	ld b, 0
	add hl, bc
	add hl, bc
	ld de, wBGPals1 palette 4 + 4
	ld bc, 2
	call FarCopyColorWRAM

	ld hl, StatusIconPals
	ld c, $5 ; FRZ
	ld b, 0
	add hl, bc
	add hl, bc
	ld de, wBGPals1 palette 5 + 4
	ld bc, 2
	call FarCopyColorWRAM
	ret

; Input: E must contain the offset of the selected palette from PartyMenuOBPals.
SetFirstOBJPalette::
	ld hl, PartyMenuOBPals
	ld d, 0
	add hl, de
 	ld de, wOBPals1
	ld bc, 1 palettes
	ld a, BANK(wOBPals1)
	call FarCopyWRAM
	ld a, TRUE
 	ldh [hCGBPalUpdate], a
 	call ApplyPals
 	ret
```

- Edit function ```LoadStatsScreenPals``` in ```engine\gfx\color.asm```:
```
	ld a, [hli]
	ld [wBGPals1 palette 0], a
	ld [wBGPals1 palette 2], a
+	ld [wBGPals1 palette 6], a
+	ld [wBGPals1 palette 7], a
	ld a, [hl]
	ld [wBGPals1 palette 0 + 1], a
	ld [wBGPals1 palette 2 + 1], a
+ 	ld [wBGPals1 palette 6 + 1], a
+	ld [wBGPals1 palette 7 + 1], a
	pop af
	ldh [rSVBK], a
	call ApplyPals
```

- Finally, edit ```engine\gfx\color.asm``` and Load our new palettes we defined in ```gfx/types_cats_status_pals.asm```:
```
INCLUDE "data/maps/environment_colors.asm"

+ INCLUDE "gfx/types_cats_status_pals.asm"

PartyMenuBGMobilePalette:
INCLUDE "gfx/stats/party_menu_bg_mobile.pal"
```