
## Installation

**Updated on December 8, 2025**

Use Flatpak to install the client (only amd64 for now):
```
flatpak install --user https://wiredforwar.github.io/flatpak/wiredforwar-machines.flatpakref
```
or just open the linked file https://wiredforwar.github.io/flatpak/wiredforwar-machines.flatpakref with default Flatpak frontend.
Flatpak (the manager) installation howto: https://flatpak.org/setup

After the installation but *before* the first run, download the assets from https://lordovervolt.com/machines (e.g. http://markol.usermd.net/machines/machines-assets.7z) and extract them to `~/.var/app/io.github.wiredforwar.machines/data/`, so there are `sounds` and other assets inside the `~/.var/app/io.github.wiredforwar.machines/data/machines/data/machines` directory.

:warning: The directory does not exist before the first run. Don't worry and just create it manually (like in the first line of the script below).

Here is a short script doing that for you:
```sh
mkdir -p ~/.var/app/io.github.wiredforwar.machines/downloads
cd ~/.var/app/io.github.wiredforwar.machines/downloads
wget http://markol.usermd.net/machines/machines-assets.7z
7z x machines-assets.7z -o../data
```
Then you can run the game normally (e.g. via desktop menu). Flatpak command to run the game is:
```
flatpak run io.github.wiredforwar.machines
```
On an update released you can use your preferred Flatpak frontend or install the update via console:
```
flatpak update io.github.wiredforwar.machines
```

## Mods installation

The mods should be extracted to `~/.var/app/io.github.wiredforwar.machines/data/machines/mods/`.

1. Download the mod .7z to a directory.
2. Use command line to extract the files. Open the directory with the file and run `7z x mod-name.7z -o~/.var/app/io.github.wiredforwar.machines/data/machines/mods/`

For example:
```sh
mkdir -p ~/.var/app/io.github.wiredforwar.machines/downloads
cd ~/.var/app/io.github.wiredforwar.machines/downloads
wget https://wiredforwar.github.io/mods/the-bird-001.7z
7z x the-bird-001.7z -o../data/machines/mods
```

## Enlarged textures

There is a set of AI-enhanced (enlarged) textures (http://markol.usermd.net/machines/machines-models.7z). Those should be extracted to the `machines` directory so the `models/planet` from the archive overwrite the files at `~/.var/app/io.github.wiredforwar.machines/data/machines/models/`.

Do the follow commands if you want to install the textures:
```sh
cd ~/.var/app/io.github.wiredforwar.machines/downloads
wget http://markol.usermd.net/machines/machines-models.7z
7z x -aoa machines-models.7z -o../data/machines
```


## Troubleshooting

### Updating from old installation

If you already had the game installed via Flatpak then you probably have to re-add the repository (now the repository is signed with different GPG key because the previous key expired in August 2025).

The typical error is `error: No such ref 'app/io.github.wiredforwar.machines/x86_64/stable' in remote wiredforwar` but your mileage may vary.

Use `flatpak remote-delete wiredforwar` to remove the repo and `flatpak uninstall io.github.wiredforwar.machines` to uninstall the game. Then follow the installation process from the first step.

Note: normally the the application files are kept intact on uninstall, so you don't have to re-download assets.


### Logs

The logs are in `~/.var/app/io.github.wiredforwar.machines/logs`, and the save files are in `~/.var/app/io.github.wiredforwar.machines/savegame`.
