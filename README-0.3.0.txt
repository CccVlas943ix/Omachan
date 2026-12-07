Omachan 0.3.0 — browse 4chan on Omarchy, laid out like Clover, sandboxed.

New in 0.3.0
  - Download full album: saves every picture, GIF and video in a thread into
    its own folder, ~/Pictures/Clover/<thread title> (<board> <number>)/.
    From the thread toolbar or menu, the image viewer, the album grid, or
    Shift+A. Shows progress with a Cancel button; running it again skips files
    already downloaded.
  - Settings → Behaviour: turn off history tracking, and clear the history.
  - Settings → Behaviour: see the image cache's size, clear it, or have it
    cleared every time Omachan closes.

Still from 0.2.0: runs in a bubblewrap sandbox, opens links only through a
helper that accepts http and https, and sends an ordinary Chrome user agent.

Install (for you only, into ~/.local; replaces an installed older version and
keeps your settings, bookmarks and history):
    ./omachan-0.3.0-installer.sh

For every user (into /usr/local, asks for sudo):
    ./omachan-0.3.0-installer.sh --system

Remove:
    ./omachan-0.3.0-installer.sh --uninstall

It builds from the source packed inside. If cmake, Qt 6, bubblewrap or
xdg-utils are missing it lists them and asks before installing them with
pacman, then checks that the sandbox can start on this computer.

The older installers beside it (0.1.0 and 0.2.0) are unchanged.
