
# Modding support

As of v1.7.3 the game supports files override (substitution) and also supports merge of files content for some special files.

## Mods priority

There is no way to set mod priority just yet. For now the mods are sorted
alphabetically. That is, if you have mods `a-mod`, `b-mod` then `a-mod` files
'll get the highest priority.

## Simple override

The game will use exactly one file from the highest priority mod only.

- `data/factory.bld`
- `data/global.cst`
- `data/global.rst`
- `data/zenith.dat`

Also:
- Scenario files (e.g. `data/m_desert.scn`)
- Planet map files (e.g. `models/planet/desert/desert.psf`)
  - Other files such as `.csp` are always looked up next to the `.psf` file.
- Scenario `RESEARCH_ITEMS` files.

## Smart override

For those files the game will accumulate data from the vanilla file and then from each mod file. 

- `data/parmdata.dat`
- `machstrg.xml`

The file of the mod with the highest priority will be parsed last, so it can override changes made by the previous files.

# Known mods

## Localizations
### German localization

## Others
### The Dragon

https://wiredforwar.github.io/mods/the-dragon-001.7z

### The Bird

Adjusts max zoom for Zenith camera

https://wiredforwar.github.io/mods/the-bird-001.7z
