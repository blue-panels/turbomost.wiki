# Installing

## Packages

Every [release](https://github.com/blue-panels/turbomost/releases) carries
packages built and installed in a clean system by CI:

| System | Package |
| --- | --- |
| Debian 13 | `turbomost_<version>-1.debian13.1_amd64.deb`, `_arm64.deb` |
| Ubuntu 26.04 | `turbomost_<version>-1.ubuntu26.04.1_amd64.deb`, `_arm64.deb` |
| Fedora | `turbomost-<version>-1.fc45.x86_64.rpm`, `.aarch64.rpm` |
| Arch Linux | `turbomost-<version>-1-x86_64.pkg.tar.zst` |

Install a downloaded package with the package manager, so that it pulls in the
dependencies:

```sh
sudo apt install ./turbomost_*.deb
sudo dnf install ./turbomost-*.rpm
sudo pacman -U turbomost-*.pkg.tar.zst
```

With Nix, `nix run github:blue-panels/turbomost` runs the current code of the
repository. Recipes for Alpine and Gentoo are in
[`packaging/`](https://github.com/blue-panels/turbomost/tree/main/packaging).

## Programs it uses when they are there

| Program | For |
| --- | --- |
| `xdg-open` | links, and files to open in a program |
| `xclip` or `wl-paste` | images and files from the clipboard |
| `chafa` | images in a terminal with sixel |
| `canberra-gtk-play` | the sounds of notifications |
| `kitty` | `turbomost-kitty`, and images with kitty graphics |

libcurl is loaded at run time: the packages depend on it.

## Building from source

turbomost is built with meson 0.61 or newer and ninja. It needs a C compiler,
pkg-config, GLib and GIO 2.58 or newer, json-glib, S-Lang or ncurses, and
libcurl 7.68 or newer at run time. gettext, gpm and the X11 headers are
optional, and so is Lua 5.4 or 5.5, which draws Markdown with lua-markdown of
mcommander; Python 3 with pyte runs the tests that drive the program in a
terminal.

```sh
git clone https://github.com/blue-panels/turbomost.git
cd turbomost
meson setup build --prefix=/usr
meson compile -C build
meson test -C build
sudo meson install -C build
```

`sudo ninja -C build uninstall` removes the files of the last install.
`-Dscreen=ncurses` builds with ncurses instead of S-Lang.

## Its own window

`turbomost-kitty`, and the turbomost entry in the menu of applications, run it
in a window of kitty with a class and an icon of its own: the dock and the
window list show turbomost, not kitty, and a click on a notification brings
that window to the front. Your `kitty.conf` still applies.
