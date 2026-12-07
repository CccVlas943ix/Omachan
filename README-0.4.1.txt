Omachan 0.4.1 — browse 4chan on Omarchy, laid out like Clover, sandboxed.

New in 0.4.1
  - Fixed: mouse-wheel zoom now works with a real mouse wheel or touchpad
    (0.4.0 only zoomed by clicking).

From 0.4.0
  - Zoom in the image viewer: the mouse wheel zooms pictures and videos in
    and out toward the pointer. Drag to move around a zoomed picture.
    Keys: + (or =) zoom in, - zoom out, 0 fit again, Z actual size.
    Zoom resets when you go to the next or previous file.

Still from 0.3.0: Download full album (Shift+A), history and image cache
options in Settings → Behaviour. From 0.2.0: runs in a bubblewrap sandbox,
opens links only through a helper that accepts http and https, and sends an
ordinary Chrome user agent.

Install (for you only, into ~/.local; replaces an installed older version and
keeps your settings, bookmarks and history):
    ./omachan-0.4.1-installer.sh

For every user (into /usr/local, asks for sudo):
    ./omachan-0.4.1-installer.sh --system

Remove:
    ./omachan-0.4.1-installer.sh --uninstall

It builds from the source packed inside. If cmake, Qt 6, bubblewrap or
xdg-utils are missing it lists them and asks before installing them with
pacman, then checks that the sandbox can start on this computer.

The older installers beside it (0.1.0 to 0.4.0) are unchanged.
