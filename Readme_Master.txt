Omachan — Master README
Browse 4chan on Omarchy, in two panes, sandboxed.
Covers every release, 0.1.0 to 0.7.3 (latest). Compiled from README.txt and
README-0.2.0.txt to README-0.7.3.txt, which are kept beside it.


==============================================================================
INSTALL
==============================================================================

Latest version (for you only, into ~/.local; replaces an installed older
version and keeps your settings, bookmarks and history):
    ./omachan-0.7.3-installer.sh

For every user on this computer (into /usr/local, asks for sudo):
    ./omachan-0.7.3-installer.sh --system

Remove:
    ./omachan-0.7.3-installer.sh --uninstall

Each installer builds from the source packed inside it. If cmake, Qt 6 (with
WebEngine), bubblewrap or xdg-utils are missing, it lists them and asks
before installing them with pacman, then checks that the sandbox can start
on this computer. Then open Omachan from the app launcher (Super + Space).

Older installers are kept in this folder and work the same way:
    omachan-installer.sh          (0.1.0)
    omachan-0.2.0-installer.sh ... omachan-0.7.2-installer.sh


==============================================================================
WHERE THINGS ARE KEPT
==============================================================================

Settings ............................ ~/.config/omachan
Bookmarks and history ............... ~/.local/share/omachan
Saved files ......................... ~/Pictures/Omachan/Images, MP4 and WebM
Downloaded albums ................... ~/Pictures/Omachan/<thread title> (<board> <number>)/
Posting window's cookies ............ ~/.local/share/omachan/QtWebEngine/posting
A file being attached to a reply .... ~/.cache/omachan/uploads
                                      (one at a time; removed once posted
                                      or taken off)


==============================================================================
SECURITY AND PRIVACY
==============================================================================

  - Sandbox (since 0.2.0): Omachan runs inside bubblewrap. It sees only its
    own folders, ~/Pictures/Omachan, read-only system files, and the Omarchy
    theme, language and fonts. The rest of your home folder, other programs,
    the session bus, Hyprland's control socket and your SSH agent are out of
    its reach.
  - Links open through a small helper outside the sandbox, which accepts
    only http and https addresses.
  - Requests look like an ordinary Chrome browser instead of naming Omachan.
  - A red banner shows if the sandbox ever can't start. It can be turned off
    in Settings → Behaviour, or for one run with: omachan --no-sandbox
  - Posting (since 0.6.0): the captcha window keeps its own cookies and may
    only load 4chan, its file host, Cloudflare's check, hCaptcha, and Spur's
    VPN check (spur.us, mcl.io), which 4chan requires before it accepts
    posts. Those see your IP address and browser details. 4chan's ads and
    analytics are blocked. It all still runs inside the sandbox.
  - Attachments (since 0.7.0): the file picker runs outside the sandbox, and
    only the file you choose is copied in. Omachan still can't see the rest
    of your files.


==============================================================================
KEYS AND FEATURES AT A GLANCE
==============================================================================

  ?            every shortcut
  C            reply to the open thread (or right-click a post → Quote)
  Shift+A      download the thread's full album
  Arrow keys   move around the catalog; Right opens/enters the thread,
               Left goes back
  Esc          back to the catalog; clears and hides the search field
  Image viewer: mouse wheel zooms toward the pointer, drag to move,
               + (or =) zoom in, - zoom out, 0 fit again, Z actual size


==============================================================================
CHANGES, NEWEST FIRST
==============================================================================

0.7.3
  - New icon: an original pixel-art four-leaf clover in the same Tokyo
    Night colors as Omarchy's own app icons (green to teal leaves, a dark
    outline and one hard shadow, no background tile).
  - The small logo at the top left of the app is now one quiet color that
    blends into the toolbar, so it no longer draws the eye from the
    toolbar's icons. Rest the pointer on it to see the version, as before.

0.7.2
  - New icon: an original four-leaf clover in classic imageboard greens
    with cream edges, on a dark rounded tile in Omarchy's style. It shows
    in the app launcher and, small, at the top left of the app (rest the
    pointer on it to see the version).
  - Saves now go to ~/Pictures/Omachan (Images, MP4, WebM and album
    folders).

0.7.1
  - Flags: on /pol/ (and other boards with flags) each post shows the
    poster's flag picture next to the country name, as on the website.
    /pol/'s own board flags ("memeflags") show too.
  - Color-coded post details, using your Omarchy theme's colors: country in
    yellow, time in cyan, No. in orange, and the file name in magenta (its
    type, size and dimensions stay muted). Subject, name, tripcode and
    poster ID keep their colors.

0.7.0
  - Attach a picture or video to a reply. In the reply window, press
    "Attach a file…" and pick a JPG, PNG, GIF, WebP, WebM or MP4 in your
    desktop's own file picker (Folio on Omarchy). The window shows its
    thumbnail, name and size, with Remove to take it off. A reply can be
    just the file, with no text.
  - Files over the board's limit (4 MB on /g/) show in red and Continue
    waits until you pick a smaller one, so you don't solve a captcha for
    nothing. Types 4chan doesn't take, and files over 8 MB, are refused.
  - The captcha and Post work as before; the file goes into 4chan's own
    form, as if you'd chosen it on the site.

0.6.3
  - Video viewer: the sound switch is just the speaker icon now (slashed
    when muted); the "Muted" / "Sound on" words are gone.
  - The track preview says "Loading…" while it fetches its copy of the
    video, then shows the frame under the pointer, instead of staying
    blank. If it can't load the video, it says why in the box.

0.6.2
  - Video viewer: a speaker icon, with a slash through it while the sound
    is off. It's the same size as the play button, and clicking it turns
    the sound on or off.

0.6.1
  - Video viewer: the bar under a video shows the current time and the
    length (for example 0:42 / 2:13).
  - Rest the pointer on the video's track to see a small preview of the
    frame at that point, with its time, above the track. It follows the
    pointer; click to jump there as before. The preview loads the video a
    second time the first time you hover the track.

0.6.0
  - Reply from inside the app. Press C, use a thread's Reply, or right-click
    a post and choose Quote. A reply window opens with name, options and
    comment (Quote adds >>number for you; the name is remembered).
  - Continue to captcha shows 4chan's own captcha inside the window. Tick
    Cloudflare's check if it shows, press Get Captcha (wait out its
    countdown if 4chan asks), answer every step (Next, or Verify), then
    press Post. The window closes, "Posted (No. ...)" shows, and the thread
    jumps to your post once 4chan's API has it. Errors from 4chan show in
    red in the window, and your comment is kept.
  - 4chan's own pages, like its "verify your email" link, open in the reply
    window too, with Back to the captcha to return.
  - Fixed: the quote preview (resting the pointer on a >>number) no longer
    blinks. It follows the pointer and never sits under it.
  - The search field hides itself when you leave it empty. With a search in
    it, it stays so you can see the filter; Esc clears and hides it.
  - Needs qt6-webengine; the installer offers to install it if missing.

0.5.1
  - Right from the catalog opens the highlighted thread as it moves over,
    so you don't have to press Enter first. If the highlighted thread is
    already open, Right just moves over without reloading it.

0.5.0
  - Arrow keys move between the catalog and the thread. With both side by
    side, Right goes from the catalog into the thread and Left goes back.
    If no thread is open yet, Right opens the highlighted one.
  - Catalog grid: Left and Right still go card to card. Right from the last
    card in a row goes into the thread. Up and Down now move a whole row
    (before, they moved one card).
  - Without the split, Right opens the highlighted thread and Left goes back
    to the catalog, the same as Esc.
  - Fixed: with a thread open, turning off the split could leave the keys
    driving the hidden catalog. They now always drive the pane on screen.
  - Press ? to see every shortcut.

0.4.2
  - Fixed: saving a picture or downloading the full album from the image
    viewer now shows its messages over the viewer: "Downloading to <file>…"
    when it starts and "Saved to <file>" when it's done, and for albums the
    folder, a progress card and a final count.

0.4.1
  - Fixed: mouse-wheel zoom now works with a real mouse wheel or touchpad
    (0.4.0 only zoomed by clicking).

0.4.0
  - Zoom in the image viewer: the mouse wheel zooms pictures and videos in
    and out toward the pointer. Drag to move around a zoomed picture.
    Keys: + (or =) zoom in, - zoom out, 0 fit again, Z actual size.
    Zoom resets when you go to the next or previous file.

0.3.0
  - Download full album: saves every picture, GIF and video in a thread
    into its own folder, ~/Pictures/Omachan/<thread title> (<board>
    <number>)/. From the thread toolbar or menu, the image viewer, the album
    grid, or Shift+A. Shows progress with a Cancel button; running it again
    skips files already downloaded.
  - Settings → Behaviour: turn off history tracking, and clear the history.
  - Settings → Behaviour: see the image cache's size, clear it, or have it
    cleared every time Omachan closes.

0.2.0
  - Runs inside a bubblewrap sandbox (see Security and privacy above).
  - Links open through a small helper outside the sandbox, which accepts
    only http and https addresses.
  - Requests look like an ordinary Chrome browser instead of naming Omachan.
  - A red banner shows if the sandbox ever can't start (Settings →
    Behaviour, or omachan --no-sandbox for one run).
  - The installer also checks for bubblewrap and xdg-utils.

0.1.0
  - First release: browse 4chan's boards, catalogs and threads on Omarchy,
    in two panes, following the Omarchy theme. Bookmarks, history,
    and saving pictures and videos to ~/Pictures/Omachan.
  - Installer: omachan-installer.sh (needs cmake and Qt 6; asks before
    installing them with pacman).
