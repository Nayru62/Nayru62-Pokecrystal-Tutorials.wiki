Credit Rangi and Polished Crystal
Credit Idain for helping too

The code for this feature was adapted from [Polished Crystal by Rangi](https://github.com/Rangi42/polishedcrystal).

This will change all instances of menus using Pokemon's Types or Pokemon's Statuses (Burn, Poison, Toxic, Sleep, Paralyze, Freeze, Faint) and change the text to custom tiles made by Rangi. If you format the graphic's files the same way as this version, you can edit the tiles however you like.

This code should be compatible with any other features.
Small edits will need to be made for using Physical/Special Split, or using the Fairy Type (or any other custom Types).

## 1. Add GFX Files
- [gfx\battle\types.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/cc2ef5a1-820c-4d9d-8bcf-9548eea1cc89)
- [gfx\stats\types_dark.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/b384c952-0c71-4211-843d-054989bdd09a)
- [gfx\stats\types_light.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/60fe4053-d82c-4b27-b633-f587a5412357)
- [gfx\battle\categories.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/f65ce911-ad0f-4f9f-887f-fda26983c82a)
- [gfx\battle\status.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/be3a54dd-84b2-40e2-a33c-39741ff36fed)
- [gfx\battle\status-enemy.png](https://github.com/Nayru62/Nayru62-Pokecrystal-Tutorials/assets/110363717/4eae2b97-a689-43dd-9354-9f51587a8d66)

- Create gfx\rangi_gfx.asm:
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