Omachan 0.2.0 — browse 4chan on Omarchy, laid out like Clover, sandboxed.

New in 0.2.0
  - Runs inside a bubblewrap sandbox: it sees only its own folders,
    ~/Pictures/Clover, read-only system files, and the Omarchy theme, language
    and fonts. The rest of your home folder, other programs, the session bus,
    Hyprland's control socket and your SSH agent are out of its reach.
  - Links open through a small helper outside the sandbox, which accepts only
    http and https addresses.
  - Requests look like an ordinary Chrome browser instead of naming Omachan.
  - A red banner shows if the sandbox ever can't start. It can be turned off in
    Settings → Behaviour, or for one run with: omachan --no-sandbox

Install (for you only, into ~/.local; replaces an installed 0.1.0):
    ./omachan-0.2.0-installer.sh

For every user (into /usr/local, asks for sudo):
    ./omachan-0.2.0-installer.sh --system

Remove:
    ./omachan-0.2.0-installer.sh --uninstall

It builds from the source packed inside. If cmake, Qt 6, bubblewrap or
xdg-utils are missing it lists them and asks before installing them with
pacman, then checks that the sandbox can start on this computer.

The 0.1.0 installer beside it (omachan-installer.sh) is unchanged.
