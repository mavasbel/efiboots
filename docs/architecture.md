# Architecture

Efiboots is a GTK 4 desktop application that reads EFI boot entries with
`efibootmgr`, lets the user edit them in a table, then writes the pending changes
as one root shell script through `pkexec`.

This document describes the code as forked at `7c90dc6`. The fork adds nothing to
it: no module, option, patch or packaging change of its own. What follows is the
product and architecture of the application this fork preserves.

## Product tree

The product offers one window with one capability per tree node.

- **Boot entry table** — one row per entry, with columns for the current entry,
  number, label, loader path, parameters, active switch and NextBoot choice.
- **Entry inspection** — reads the live state with `efibootmgr` and sorts rows by
  `BootOrder`.
- **Reorder** — moves the selected row up or down, which rewrites `BootOrder`.
- **Add entry** — creates a row with a generated `NEW` number, then a real entry
  on save.
- **Edit entry** — changes label, loader path and parameters of one entry.
- **Duplicate entry** — copies the selected row into a new `NEW` row.
- **Delete entry** — removes the row and queues a delete for a saved entry.
- **Enable or disable entry** — toggles the entry's active flag.
- **NextBoot selection** — sets or clears the entry used at the next reboot.
- **Boot timeout** — sets the seconds before the first entry is chosen.
- **Save as root** — writes every pending change as a script and runs it with
  `pkexec`.
- **Save and reboot** — the same script followed by `reboot`.
- **Discard** — reloads the table from `efibootmgr`.
- **ESP detection** — locates the EFI System Partition, with `--disk`/`--part`
  as manual override.

## Architecture tree

The application is one Python package plus data files, built and installed by
Meson. There is no internal layering beyond these modules.

- **`src/efiboots.in`** — launcher template, configured by Meson into an
  executable `efiboots`. It loads and registers the GResource bundle, then calls
  `efiboots.main.main(version)`.
- **`src/efiboots/__init__.py`** — re-exports `device_to_disk_part`,
  `EfibootmgrV17`, `try_decode_efibootmgr` and `parse_efibootmgr_line` for the
  tests.
- **`src/efiboots/main.py`** — `EfibootsApplication`, a `Gtk.Application` with the
  application id `ovh.elinvention.Efiboots`. Declares the `--disk`/`--part`
  options, builds the menubar from `gtk/menus.ui`, and creates and presents one
  main window.
- **`src/efiboots/window.py`** — the window and the edit model:
  - `EfibootsMainWindow` holds the `Gtk.Template` widgets, the dialogs, the
    toolbar callbacks, the save, save-and-reboot and discard actions, and the
    ESP query on activation.
  - `EfibootsListStore` holds the parsed entries and the pending change sets
    (`boot_add`, `boot_remove`, `boot_active`, `boot_inactive`, `edit_*`,
    `boot_order`, `boot_next`, `timeout`) next to their initial values.
  - `to_script` turns those sets into a sequence of `efibootmgr` commands, so the
    current state on disk is only ever written by root.
  - `execute_script_as_root` runs that script as
    `pkexec sh -c <script>`.
- **`src/efiboots/efibootmgr.py`** — the read side:
  - `Efibootmgr.get_version` runs `efibootmgr --version`.
  - `Efibootmgr.get_instance` returns `EfibootmgrV17` or `EfibootmgrV18` and
    raises `NotImplementedError` for any other version.
  - Each subclass runs the version's listing command (`-v` for 17,
    `--unicode` for 18) and parses one line into an entry or one of the
    `BootOrder`, `BootNext`, `BootCurrent` and `Timeout` values.
  - `EfibootmgrV17.decode_params` turns the dot-separated UTF-16 output of
    efibootmgr 17 back into text.
- **`src/efiboots/utils.py`** — the process and device helpers:
  - `subprocess_run_wrapper` runs a command with `check=True` and prepends
    `flatpak-spawn --host` when `FLATPAK_ID` is set.
  - `auto_detect_esp` tries `findmnt` on `/efi`, `/boot/efi` and `/boot`, then
    `lsblk` with the ESP partition type GUIDs and `vfat`.
  - `device_to_disk_part` splits a device path such as `/dev/nvme0n1p1` into disk
    and partition.
- **`src/efiboots/ctype.py`** — a prototype that reads EFI variables through
  `ctypes`. Nothing imports it and it is not installed.
- **`src/efiboots/gtk/`** — the `Gtk.Template` UI files, compiled into
  `efiboots.gresource` under the `/ovh/elinvention/Efiboots` prefix.
- **`data/`** — desktop entry, D-Bus service file, GSettings schema, AppStream
  metainfo and icons.
- **`po/`** — gettext translations; UI strings are marked with `_()`.
- **`test/`** — the `unittest` suite plus sample `efibootmgr` output files.

Data flow in one sentence: the window asks the list store, the store asks the
selected `Efibootmgr` subclass for parsed output, the user edits rows and change
sets, and save turns the change sets into one `pkexec` script.

## External dependencies

Runtime:

- `efibootmgr` version 17 or 18 — every read and write of EFI variables.
- `findmnt` and `lsblk` from util-linux — ESP detection.
- `pkexec` from polkit — privilege escalation for writes.
- Python 3.10 or newer with PyGObject — `match` statements and GTK bindings.
- GTK 4.8 or newer and GLib — the interface, the GResource and the settings
  schema.
- `flatpak-spawn` — only when running from the Flatpak sandbox.

Build and packaging:

- Meson 1.0 or newer, Ninja, gettext, `glib-compile-schemas`.
- `desktop-file-validate`, `appstreamcli` and the icon cache tools — optional
  build-time validators.
- Nix with flakes, or the Flatpak SDK `org.gnome.Sdk` 50, for the packaged
  variants.

## Failure modes

- **`efibootmgr` missing or failing** — the listing call raises
  `FileNotFoundError` or `CalledProcessError`; the window shows an error dialog
  and exits with status -1.
- **Undecodable output** — a `UnicodeDecodeError` while reading the listing
  shows an error dialog and exits with status -2.
- **Unsupported `efibootmgr` version** — `get_instance` raises
  `NotImplementedError`, which the window's error handling does not catch, so the
  window never fills and the exception surfaces from the GTK main loop.
- **Unparseable line** — the parser logs a warning and drops that line, so the
  entry or value it carried is missing from the table.
- **Entry list and `BootOrder` disagree** — `sort_by_boot_order` indexes
  `boot_order` by entry number and raises `ValueError` for an entry that is not
  listed there.
- **No ESP found** — the window shows a dialog naming the expected mount points
  and partition type, then exits with status -1.
- **Several ESPs and no `--disk`/`--part`** — the window lists the candidates,
  shows the same hint, and exits with status -1.
- **`pkexec` missing, denied or cancelled** — the save fails with an error
  dialog and no EFI variable is written.
- **Failure part-way through the save script** — the script is a plain sequence
  of `efibootmgr` calls under one `sh -c`, so calls before the failing one stay
  applied and the table no longer matches the firmware.
- **Quote in a label, path or parameter** — `to_script` wraps those values in
  single quotes, so a value that contains a single quote produces a broken
  command in the root script.
- **EFI variables on non-compliant firmware** — upstream warns in the README
  that writing EFI variables through `efibootmgr` can be dangerous on such
  implementations.
