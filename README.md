# EFIBoots

**Fork notice:** this repository is a reference copy of upstream and is not
maintained here. See [FORK.md](FORK.md) for the fork record.

Manage EFI boot loader entries with this simple GUI.

This is how it looks on my machine:  
![This is EFI Boots in action](screenshot.png)

You can:

- reorder, add, delete, edit, enable or disable boot entries
- choose what to boot into at the next reboot (NextBoot)
- set the time to wait before the first entry (or the NextBoot one) is selected
- save your changes and reboot

Beware that efibootmgr acts on EFI variables and that could be dangerous on
non-standard compliant implementations.

## Dependencies

This project requires these libraries to be installed on your system:
- python 3 (>= 3.10)
- efibootmgr (= 17 | 18)
- gtk 4 (>= 4.8)
- python gobject

### Debian GNU/Linux, Ubuntu and other derivatives

Requires at least Ubuntu 22.10 or Debian 12.

```
sudo apt install efibootmgr python3 python3-gi libgtk-4-1 gir1.2-gtk-4.0
```

### Arch, Manajaro and other derivatives

```
sudo pacman -S --needed efibootmgr python3 python-gobject gtk4
```

### Fedora

Requires at least Fedora 37.

```
sudo dnf install efibootmgr python3 python3-gobject gtk4
```

### nix

```
nix-build
nix-env -i $(realpath result)
```

### nix flakes

```
nix run github:elinvention/efiboots
```

## Usage

```
$ efiboots
```

If the program is unable to correctly auto-detect the ESP (EFI System Partition)
you can manually pass --disk and --part like this (assuming ESP is on /dev/sda1):

```
$ efiboots --disk /dev/sda --part 1
```

You can also [report the issue](https://github.com/Elinvention/efibootmgr-gui/issues/new),
so that I can improve the auto-detection algorithm.

## Build from source

Meson and Ninja build and install the application; the Nix shell provides both
with the runtime libraries. These commands are the documented build procedure.
They were not run while this documentation was consolidated.

```
meson setup build
meson compile -C build
./build/src/efiboots          # run from the build tree
meson install -C build        # install
```

With Nix:

```
nix-shell                     # or: nix develop
nix run .
```

`meson setup` needs `python3`, `gtk4`, `python3-gobject`, `meson >= 1.0` and
`ninja`; the post-install steps need `glib-compile-schemas`,
`desktop-file-validate`, `appstreamcli` and the icon cache tools.

## Test

The suites are plain `unittest` tests in `test/`:

```
python3 -m unittest discover test
```

The tests import `efiboots` as a top-level module while the package lives in
`src/efiboots`, so run them with `src` on the path:

```
PYTHONPATH=src python3 -m unittest discover test
```

This command was not run while this documentation was consolidated.

The build also registers three validation tests, run with `meson test -C build`:
the desktop file, the AppStream metadata and the GSettings schema. They need
`desktop-file-validate`, `appstreamcli` and `glib-compile-schemas`; each test is
skipped when its tool is absent.

## Layout

```
src/efiboots.in              launcher template: registers the GResource, starts the app
src/efiboots/main.py         Gtk.Application, --disk/--part options, menubar, window
src/efiboots/window.py       main window, list model, dialogs, root script, reboot
src/efiboots/efibootmgr.py   efibootmgr output parsing, one parser per version
src/efiboots/utils.py        subprocess wrapper, Flatpak detection, ESP detection
src/efiboots/ctype.py        unused prototype that read EFI variables through ctypes
src/efiboots/gtk/            Gtk.Template UI files, bundled as a GResource
data/                        desktop entry, D-Bus service, GSettings schema, metainfo, icons
po/                          gettext translations
test/                        unittest suite; the *.test files hold sample efibootmgr output and no test reads them
meson.build                  top-level build definitions; src/, data/ and po/ add their own
nix/                         Nix derivation and development shell
flake.nix, default.nix, shell.nix  Nix entry points
ovh.elinvention.Efiboots.json  Flatpak manifest
efiboots.spec                RPM spec file
docs/                        fork documentation: architecture and decisions
FORK.md                      fork record: upstream, fork point, purpose
```

## Documentation

- [docs/architecture.md](docs/architecture.md): product tree, architecture tree,
  external dependencies and failure modes.
- [docs/decisions.md](docs/decisions.md): binding decisions with date and commit.
- [FORK.md](FORK.md): upstream, fork point, purpose and local change.
- [AGENTS.md](AGENTS.md): project overview with the build and test commands.

## Contributing

Contributions are welcome. Development happens on the ["main" branch](https://github.com/Elinvention/efibootmgr-gui/tree/main).

## License

GNU General Public License version 3 or later (GPL-3.0-or-later); the full text
is in [LICENSE](LICENSE). Source files carry the SPDX identifier
`GPL-3.0-or-later`.
