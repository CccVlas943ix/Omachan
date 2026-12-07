Omachan — browse 4chan on Omarchy, laid out like Clover.

Install (for you only, into ~/.local):
    ./omachan-installer.sh

Install for every user on this computer (into /usr/local, asks for sudo):
    ./omachan-installer.sh --system

Remove:
    ./omachan-installer.sh --uninstall

It builds from the source packed inside the installer, so it needs cmake and
Qt 6; if any of them are missing it lists them and asks before installing
them with pacman. Then open Omachan from the app launcher (Super + Space).

Settings: ~/.config/omachan   Bookmarks and history: ~/.local/share/omachan
Saved files: ~/Pictures/Clover/Images, MP4 and WebM
