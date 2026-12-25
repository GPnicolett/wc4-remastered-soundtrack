# Wing Commander IV — Remastered Soundtrack

[**Download the Windows installer (315 MiB)**](https://github.com/GPnicolett/wc4-remastered-soundtrack/releases/download/v1.0-rc1/WC4-Score-1.0-RC1.exe) · [Release notes and SHA-256 checksum](https://github.com/GPnicolett/wc4-remastered-soundtrack/releases/tag/v1.0-rc1)

An unofficial music replacement for the **Steam 30th Anniversary Edition, Windows Enhanced mode**. Includes 18 stereo recordings at 48 kHz, 24-bit PCM. The game keeps its existing music triggers and uses its original music for unmapped cues. No graphical remaster is required.

Original score and live orchestral recordings by George Oldziey. Recreations and edits by Greg Nicolett.

## Install

1. Close the game. Restore any previous soundtrack mod first. Allow about 315 MiB of free space in the game folder in addition to the download.
2. Run **WC4-Score-1.0-RC1.exe** and confirm the Steam folder. If prompted, use Steam’s Manage → Browse local files and select **WC4_Enhanced**.
3. Confirm installation and launch Enhanced mode through Steam. Keep the installer for removal.

The installer uses the game's alternate music feature. It requires ENABLE_MUSIC_ENHANCEMENTS=1 in wc4w_en.ini. It adds NicolettMusic, backs up wc4w_en_alt_music.ini as wc4w_en_alt_music.ini.score1-backup and updates 18 paths. It leaves volume settings, game archives, DLLs and executables alone.

## Restore

Close the game and run the same installer again. Confirm the folder and choose restore. Keep the backup in place. If the music settings or audio files have changed, the installer stops to protect your edits.

## Release candidate

The installer is unsigned. Installation and exact configuration restoration were tested on copied Steam settings. A complete in-game playthrough remains unverified. Please [report playback issues](https://github.com/GPnicolett/wc4-remastered-soundtrack/issues) with the mission, event and approximate time.

The installer is under Releases. GitHub’s source archives contain documentation only.