
# Installation

**Updated on December 8, 2025**

## Flatpak (the package manager)

Ensure that you have Flatpak installed and flathub remote enabled. Follow the Flatpak installation howto: https://flatpak.org/setup

You can run the following command to add flathub if it is missing:
```
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

## Installing the game

The game is not published on flathub (maybe it is possible as the game is GPLv3 but we also bundle some game assets with unclear license).
We host own Flatpak repository instead.

Use Flatpak to add the remote and install the game:
```
flatpak install --user https://wiredforwar.github.io/flatpak/wiredforwar-machines.flatpakref
```
or just open the linked file https://wiredforwar.github.io/flatpak/wiredforwar-machines.flatpakref with default Flatpak frontend.

:warning: Only x86_64 aka amd64 platform is supported for now.

## Providing the assets

After the installation but *before* the first run (you can try to run but the game won't start), download the assets from https://lordovervolt.com/machines (e.g. http://markol.usermd.net/machines/machines-assets.7z or https://download.wiredforwar.org/Game/Community-Build-1.5/machines-assets.7z) and extract them to `~/.var/app/io.github.wiredforwar.machines/data/`, so there are `sounds` and other assets inside the `~/.var/app/io.github.wiredforwar.machines/data/machines/data/machines` directory.

:warning: The directory does not exist before the first run. Don't worry and just create it manually (like in the first line of the script below).

Here is a short script doing that for you:
```sh
mkdir -p ~/.var/app/io.github.wiredforwar.machines/downloads
cd ~/.var/app/io.github.wiredforwar.machines/downloads
wget https://download.wiredforwar.org/Game/Community-Build-1.5/machines-assets.7z
7z x machines-assets.7z -o../data
```
Then you can run the game normally (e.g. via desktop menu). Flatpak command to run the game is:
```
flatpak run io.github.wiredforwar.machines
```

# Update

On an update released you can use your preferred Flatpak frontend or install the update via console:
```
flatpak update io.github.wiredforwar.machines
```

# Mods installation

See [wiki/Mods#known-mods](https://github.com/WiredForWar/machines/wiki/Mods#known-mods) for the list of the mods and compatibility notes.

The mods should be extracted to `~/.var/app/io.github.wiredforwar.machines/data/machines/mods/`.

1. Download the mod .7z to a directory.
2. Use command line to extract the files. Open the directory with the file and run `7z x mod-name.7z -o~/.var/app/io.github.wiredforwar.machines/data/machines/mods/`

For example:
```sh
mkdir -p ~/.var/app/io.github.wiredforwar.machines/downloads
cd ~/.var/app/io.github.wiredforwar.machines/downloads
wget https://download.wiredforwar.org/Mods/the-bird-001.7z
7z x the-bird-001.7z -o../data/machines/mods
```

## Enlarged textures

There is a set of AI-enhanced (enlarged) textures (http://markol.usermd.net/machines/machines-models.7z). Those should be extracted to the `machines` directory so the `models/planet` from the archive overwrite the files at `~/.var/app/io.github.wiredforwar.machines/data/machines/models/`.

Do the follow commands if you want to install the textures:
```sh
cd ~/.var/app/io.github.wiredforwar.machines/downloads
wget https://download.wiredforwar.org/Mods/machines-models.7z
7z x -aoa machines-models.7z -o../data/machines
```

# Troubleshooting

## Updating from old Flatpak installation (before 2025)

If you already had the game installed via Flatpak then you probably have to re-add the repository (now the repository is signed with different GPG key because the previous key expired in August 2025).

The typical error is `error: No such ref 'app/io.github.wiredforwar.machines/x86_64/stable' in remote wiredforwar` but your mileage may vary.

Use the following commands to remove the (old) repository and uninstall the game:
```
flatpak remote-delete wiredforwar
flatpak uninstall io.github.wiredforwar.machines
```
Then follow the [installation guide](#Installing-the-game) from the first step.

> Note: normally the the application files are kept intact on uninstall, so you don't have to re-download assets.

## Platform package is not installed

In case if you get a error such as
> `error: The application io.github.wiredforwar.machines/x86_64/stable requires the runtime org.freedesktop.Platform/x86_64/25.08 which was not found`

please try to install the platform manually:
```
flatpak install flathub org.freedesktop.Platform/x86_64/25.08
```

## Logs

The logs are in `~/.var/app/io.github.wiredforwar.machines/logs`, and the save files are in `~/.var/app/io.github.wiredforwar.machines/savegame`.
