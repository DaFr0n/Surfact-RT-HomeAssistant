# Home Assistant photo panel

## ⬇ [Download the Surface RT panel image](https://github.com/DaFr0n/Surfact-RT-HomeAssistant/releases/latest/download/nura-surface-rt-ha-panel.img.xz)

**New here?** Download it, then follow
[Fresh install](#fresh-install-the-panel-image).
([Checksum](https://github.com/DaFr0n/Surfact-RT-HomeAssistant/releases/latest/download/nura-surface-rt-ha-panel.img.xz.sha256) ·
[latest release](https://github.com/DaFr0n/Surfact-RT-HomeAssistant/releases/latest))

**Already have the panel on a Surface RT with Nura?** Update with
`sudo surface-rt-update`.

**Adding it to another system?** Download `surface-rt-panel-<version>.apk` (not
the `-image` one) from the [latest release](https://github.com/DaFr0n/Surfact-RT-HomeAssistant/releases/latest), then follow
[Install on an existing system](#install-on-an-existing-system).

---

Turns an old tablet or laptop into a Home Assistant wall panel. When nobody
has touched it for a while, it shows a slideshow of an Immich album; one touch
goes straight back to Home Assistant.

Made for a Microsoft Surface RT running [Nura](https://nura.eco) (see
[Surface-RT-Nura](https://github.com/DaFr0n/Surface-RT-Nura)), but it runs on
any Alpine-based system with an X11 desktop.

## What it does

- **Home Assistant full screen, drawn by your server.** A browser container on
  your server (Unraid, NAS, mini PC) runs the dashboard; the panel shows its
  screen over VNC and sends your taps back. Fast on old hardware, custom cards
  included. (Tablet mode, drawing Home Assistant on the device itself, is
  still there for devices without a server: `sudo apk add webkit2gtk-6.0`.)
- **Photo screensaver.** After 15 minutes untouched (you can change this), it
  shows photos from one Immich album, shuffled, with a clock.
- **One touch back.** Home Assistant stays loaded while the photos show, so it
  comes back instantly. The wake-up touch is never passed to the dashboard,
  so it can't switch something on by accident.
- **Screen off overnight**, 23:00 to 07:00 by default. A touch wakes it,
  and it turns off again a minute after the last touch.
- **Light on old hardware.** Photos are downloaded once as screen-sized
  previews and kept on the device. The slideshow costs very little and keeps
  working if Immich is briefly offline. New photos in the album are picked up
  every 6 hours.
- **Starts at boot, as fast as possible** (optional): the tablet logs in
  straight to a lean session that runs only the panel, with no desktop,
  taskbar, applets or window manager. All of the CPU and memory go to Home
  Assistant. **Switch to the desktop** in the menu opens the normal desktop.

## Fastest: let a server draw Home Assistant

Home Assistant's interface is heavy for an old tablet's CPU. If you have an
always-on server with Docker (Unraid, a NAS, a mini PC), let it run the
browser and have the panel show its screen over VNC. Taps go back the same
way. It feels as fast as the server, custom cards included, and the panel's
photo screensaver, night screen-off and menu work as before.

1. **On the server**, run [jlesage/firefox](https://github.com/jlesage/docker-firefox)
   (Unraid: Apps → "Firefox" by Djoss) with:
   - `DISPLAY_WIDTH` / `DISPLAY_HEIGHT`: the tablet's screen, e.g. `1366` / `768`
   - `FF_OPEN_URL`: your panel dashboard, e.g. `http://192.168.1.20:8123/my-panel/0`
   - `FF_KIOSK`: `1` (after you've logged in once), to hide the browser bars
   - `VNC_PASSWORD`: a password (add it as a variable if the template lacks it)
   - `FF_PREF_SMOOTHSCROLL` = `general.smoothScroll=false` and
     `FF_PREF_REDUCEDMOTION` = `ui.prefersReducedMotion=1`: no animations, so
     changes arrive as one clean update instead of a jaggy stream over VNC
     (Home Assistant skips its transitions when asked to reduce motion)
   - note the host port mapped to the container's VNC port 5900 (e.g. `7914`)
2. Open the container's web page (its 5800 port, e.g. `http://server:7814`) once
   and log in to Home Assistant there, ticking *Keep me logged in*.
3. **On the panel**, in Settings or on the settings page: *Home Assistant is
   drawn by* → **a server (VNC)**, the server's VNC address (e.g.
   `192.168.1.10:7914`) and the VNC password.

The panel reconnects by itself if the server or Wi-Fi goes away. In this mode
the tablet doesn't load a web engine at all. Dragging to scroll may select
text instead (VNC sends a mouse); a dashboard that fits the screen, or uses
tabs, avoids that.

## Fresh install: the panel image

The panel image is a complete system for the Surface RT: Nura with the fixes
from [Surface-RT-Nura](https://github.com/DaFr0n/Surface-RT-Nura), and this
panel. The Surface needs Secure Boot turned off first: see that repo's
[INSTALL.md](https://github.com/DaFr0n/Surface-RT-Nura/blob/main/INSTALL.md).

[Download the image](https://github.com/DaFr0n/Surfact-RT-HomeAssistant/releases/latest/download/nura-surface-rt-ha-panel.img.xz)
and write the `.img.xz` to a USB stick with
[balenaEtcher](https://etcher.balena.io). The stick's boot partition (readable
from any PC) then holds `panel-setup.example.txt`. If Windows offers to format
the other partition, click **Cancel**.

To build it yourself, fork this repo, enable workflows under **Actions**, and
run **Build package and image**.

1. Copy it to `panel-setup.txt` on the same partition and fill it in: Wi-Fi
   name and password, timezone, a new login password, the server's VNC address
   and password, Immich address, API key and album name.
2. Boot the Surface from the stick. At first start the panel sets everything
   up, deletes `panel-setup.txt` (it holds passwords) and writes
   `panel-setup.done.txt` saying what it did.
3. To install to the internal storage, SSH in and run `sudo surface-rt-install-emmc`;
   the setup is copied with it.

## Install on an existing system

Download `surface-rt-panel-<version>.apk` from the
[latest release](../../releases/latest), then:

    sudo apk add --allow-untrusted ./surface-rt-panel-[0-9]*.apk

Leave out `surface-rt-panel-image-<version>.apk`: it is the minimal system for
the panel image, and changes how the device starts.

Restart once, so the start-at-boot switch can set itself up. Then open
**Home Assistant Panel** from the application menu.

## Set up

The first start opens the settings:

| Setting | What to enter |
|---|---|
| Home Assistant address | e.g. `http://192.168.1.20:8123`. Use the IP address if `homeassistant.local` doesn't load. |
| Immich address | e.g. `http://192.168.1.10:2283` |
| Immich API key | In Immich: your profile picture → **Account Settings** → **API Keys** → **New API Key**. Read-only is enough: deselect everything, then tick `album.read`, `asset.read` and `asset.view`. |
| Screensaver album | Press **Load albums** and pick one. Albums shared with you are listed too. |
| Start at boot | Logs in automatically and opens the panel when the device starts. |

Do this first part from the normal desktop: log in to Home Assistant once on
the panel there, where the on-screen keyboard appears in the login fields.
The lean session has no on-screen keyboard, but it remembers the login.

Tip: a dedicated Home Assistant user for the panel, or a dashboard made for
the screen size (1366×768 on the Surface RT), works best.

## Photo display

Most photos are 3:2 or 4:3 even when taken horizontally, and the Surface's
screen is 16:9, so a whole photo leaves bars at the sides. **Photo display**
(Settings, settings page) chooses how to handle it:

- **Auto** (default): photos already close to the screen's shape fill it
  (only a sliver is cropped); the rest are shown whole over a blurred,
  darkened copy of themselves, instead of black bars.
- **Blurred background**: always the whole photo, never black bars.
- **Fill the screen**: always edge to edge, cropping the top and bottom
  (or most of a portrait photo).
- **Fit**: the whole photo with black bars.

## Pointer and terminal

- **Show mouse pointer** (Settings, settings page): off by default, so no
  pointer shows anywhere on a touch panel. Turn it on if you plug in a mouse.
  Takes effect at once.
- **Terminal in the menu**: off by default. When on, the menu gets a
  **Terminal** item that opens a full-screen terminal, logged in as the
  panel's user; `exit` closes it. It needs a keyboard (Type Cover, USB or
  Bluetooth). Anyone at the panel could use it; `sudo` still asks for the
  password.

## Terminal in the browser

**Terminal on this page** (settings page, off by default) runs a real
terminal in your browser ([ttyd](https://github.com/tsl0922/ttyd)), logged in
as the panel's user. When on, the settings page shows its link (port 8781)
and its own password: random and long, because a 6-digit PIN is too easy to
guess for a shell. It's plain HTTP, so use it on your home network only;
`sudo` still asks for the login password. The settings page locks for a
minute after 5 wrong PINs.

## No passwords from your home network

**No passwords from my home network** (settings page, off by default) opens
the settings page and the browser terminal without the PIN or terminal
password for devices with a private (home network) address: 192.168.x.x,
10.x.x.x, 172.16-31.x.x, and their IPv6 equivalents. Those can't arrive from
the internet, and the firewall admits the terminal's port only from them. But
it means every device on your network, guests' phones and smart gadgets
included, can open a shell on the panel (`sudo` still needs the login
password).

## CPU speed (Surface RT)

On a Surface RT with Surface-RT-Nura's packages, Settings and the settings
page also offer **CPU speed**: 1.4 GHz (normal), 1.5 GHz (boost, tested
stable, kept after a restart) or 1.6 GHz (experimental, only until the next
restart, so a bad setting can never stop the tablet booting). It uses the
`surface-rt-boost` switch, so no password is needed.

## Settings from your phone or PC

The panel also serves its settings as a web page on your network. The
address and PIN are shown in the panel's menu and Settings screen, for
example `http://192.168.1.50:8780`. Log in as user `panel` with the PIN as
the password. The page can change every setting, and has buttons to reload
Home Assistant, show the photos and refresh them. The Immich API key is never
shown; leave its field empty to keep the current one.

The settings are also a plain file, `~/.config/surface-rt-panel/config.ini`,
which you can edit over SSH (`nano`), then restart the panel with
`pkill -f /usr/bin/surface-rt-panel`.

## A dedicated panel: strip the desktop

Once the panel starts at boot by itself, the desktop is only taking memory
and storage. This removes it and the apps a panel doesn't use (and, as the
server draws Home Assistant, the web engine, sound and 3D drivers), and keeps
Wi-Fi, Bluetooth, SSH and the panel:

    sudo surface-rt-panel-strip           # dry run: lists what would go
    sudo surface-rt-panel-strip --apply   # does it

Without a desktop, the menu's last item becomes **Restart the panel**. To get
the desktop back: `sudo apk add postmarketos-ui-xfce4`.

## Using it

- **Hold a finger still on the dashboard for 3 seconds** (or on the slideshow
  for 2) to open the menu: back to Home Assistant, reload Home Assistant,
  refresh photos now, settings, switch to the desktop. Scrolling and swiping
  never open it.
- Over SSH, to get the desktop: `pkill -USR1 -f /usr/bin/surface-rt-panel`
- To return to the panel from the desktop, restart the tablet (or log out and
  choose **Home Assistant Panel** at the login screen).
- With a keyboard: **Ctrl+R** reloads Home Assistant, **Ctrl+P** starts the
  photos, **Ctrl+,** opens settings, **Ctrl+Q** exits to the desktop.

## Measuring (tablet mode)

`tools/surface-rt-panel-bench` measures the dashboard in tablet mode (load
time, idle CPU, redraw speed, which entities update most, script and card
errors with a screenshot). It needs `webkit2gtk-6.0`.

## How it works

One Python program (GTK 4 and WebKitGTK) shows Home Assistant and the
slideshow in the same window. Settings, including the Immich API key, are kept
in `~/.config/surface-rt-panel/config.ini`, readable only by you. Cached photos
are kept in `~/.cache/surface-rt-panel/photos`.

"Start at boot" asks a small system service,
`surface-rt-panel-autologin.path`, to set LightDM's automatic login for your
account, into the **Home Assistant Panel** session
(`surface-rt-panel-session`). That session restarts the panel if it ever
crashes. The service only accepts requests from administrators (the
`wheel` group) and only ever turns automatic login on or off for the user who
asked.

## AI assistance

This project is by [DaFr0n](https://github.com/DaFr0n). Claude, an AI assistant
made by Anthropic, was used to help write its code and documentation.

## Licence

MIT. See [LICENSE](LICENSE).
