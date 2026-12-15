# Scud Race for Wii

Scud Race (Sega, 1996, Arcade), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code.

## Download

Get `scud.zip` from [Releases](../../releases/latest).

## Bring your own ROMs

WiiRevs doesn't include or link to any game ROMs. You need the game's ROM files, as MAME's `scud` set (40 files), dumped from a board you own. [ROMS.md](ROMS.md) lists them with their checksums.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `scud.zip` to the root of the SD card. That gives you `apps/scud/`.
3. Copy your ROM files into `sd:/wiirevs/scud/`.
4. Start Scud Race from the Homebrew Channel. The first start takes about 45 seconds while it prepares the game's files (as `scud.rpk`, 61 MB, in the game's folder), so leave room for that on the card. After that it starts straight away.

No room on the card? The game's folder can go on a USB drive instead, as `usb1:/wiirevs/scud/` (the app stays on the SD card). When both have it, the SD card's is used.

The game checks its files when it starts and lists any that are missing or wrong.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Scud Race is a trademark of Sega. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by either.
