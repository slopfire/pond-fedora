# Pond on Fedora

Fedora build tools, source pins, and patches for the Butterfly Pond desktop.
The public repository is [slopfire/pond-fedora](https://github.com/slopfire/pond-fedora).

## Get the sources

```sh
git clone https://github.com/slopfire/pond-fedora.git pond-fedora/fedora-tools
cd pond-fedora
./fedora-tools/pond setup
./pond status
```

`setup` clones the upstream repositories at the revisions in `sources.json`,
applies the published Fedora patches, and checks the resulting source trees.
Git must have a user name and email configured to apply patches with `git am`.
The command keeps existing checkouts and refuses other paths with the same names.
It does not install dependencies, modify desktop settings, or change system files.

The repository includes all local source changes as patches. Upstream source
repositories, build outputs, credentials, local settings, and usage snapshots
are not included. The source checkouts use their upstream repositories as `origin`.

## Workspace

This directory keeps the installed Pond components in separate repositories.
It is for this Fedora port. It does not configure a new desktop session or
install the niri configuration, fonts, cursor theme, or desktop dependencies.

- `pond-interface` tracks upstream on the `fedora` branch. Local commits
  add Codexbar. Fedora patches keep Qt 6.11 support and use the installed
  wallpaper controller. The upstream tray is used instead of the old custom tray.
- `vicinae` tracks the Butterfly fork of the launcher.
- `package-manager` tracks upstream on the `fedora` branch. It adds a DNF5
  backend to `libpm` and keeps the upstream launcher extension and Flatpak backend.
- `fedora-tools` has the build, update, and install commands below. Its `pm`
  command forwards to the built upstream CLI.

Run the commands below from the workspace directory that contains `fedora-tools`.

## Update

```sh
./pond status
./pond update --check
./pond update
./pond build
./pond install-shell
./pond install-system
```

`update --check` fetches all three repositories and shows incoming commits and
changed file counts. It does not change source branches or install files. It
also works with local edits, so you can inspect upstream before saving work.

`update` fetches all three repositories. It rebases the local Pond and package
manager commits onto upstream and fast-forwards the launcher. It stops for
uncommitted or untracked files, detached checkouts, and unfinished Git operations.
It checks the launcher for local commits before it changes any source branch.
If a rebase has a conflict, resolve it in `pond-interface` or `package-manager`,
then run `git rebase --continue`. Run `./pond update` again after the rebase.
The update does not install files until you run the install commands.

`update` changes the local source checkouts. The published `sources.json` and
patch files remain the tested snapshot until they are updated in this repository.
To reproduce a newer published Fedora snapshot, clone this repository into a new
workspace and run `setup`. Existing checkouts keep their local Fedora patches.

`install-shell` writes tracked shell files into
`$XDG_CONFIG_HOME/quickshell/pond-shell`, or `~/.config/quickshell/pond-shell`
when `XDG_CONFIG_HOME` is unset. It records their hashes under
`$XDG_STATE_HOME/pond-fedora`, or `~/.local/state/pond-fedora` when
`XDG_STATE_HOME` is unset. Each install target has a separate manifest.
The installer refuses to overwrite local changes. On its
first run it only adopts files that already match. It refuses symbolic links
at the target or within its directory tree. Move edits into the Git
checkout before installing. It leaves extra files and user settings in place.
It also leaves files that upstream removed in place and reports their names.
The shell reloads after changes. Check `qs log -c pond-shell -t 30` if it fails
to load. If an update adds QML types that the running shell cannot find,
restart the Pond shell with `qs kill -c pond-shell`, then `qs -d -c pond-shell`.
This repository does not contain the local Codexbar configuration or
real usage snapshots. The existing files stay on this machine.

The Codexbar patches include its local settings pages, account controls,
ring settings, and usage history. The installer keeps the existing native
helper in the installed shell directory. Generated helper binaries are not
part of the source patches.

The shell loads the bundled IBM Plex Serif font for titles. The font comes from
the Pond system archive and uses the SIL Open Font License 1.1. It is an open
substitute for Pond Gramercy. Onest and IBM Plex Mono remain the body and
monospace fonts. The lockscreen uses the same title font after `install-system`.
The font and its license are in `shell/assets/fonts` in the Pond checkout.

`build` builds the native shell modules and package manager. It needs CMake,
a C++ compiler, Qt 6.11 development files,
KF6 NetworkManagerQt development files, Wayland development files and
`patchelf`. The packages are already installed on this machine. `install-system`
uses `sudo` to install the built QML modules, Pond source files, and the
upstream `pm` CLI with Fedora support. It also installs the app installer in
the current user's Vicinae extensions. It does not delete shell or system files. Use
`POND_DRY_RUN=1 ./pond install-system` to see the proposed file changes.
The system files are not tracked by RPM. This is an update workflow for the
existing port, not a complete installer for a fresh Fedora system.

`install-system` also installs the launcher defaults under
`/usr/share/pond-fedora/vicinae.json` and a systemd user drop-in at
`/usr/lib/systemd/user/vicinae.service.d/30-pond.conf`. The drop-in sets
`VICINAE_OVERRIDES`, so these defaults take precedence over
`~/.config/vicinae/settings.json` and survive settings written by the Vicinae
UI. They place the launcher on the `overlay` layer, which is the only
layer-shell layer that niri draws above a fullscreen window. Re-running the
installer overwrites both files. Run `systemctl --user daemon-reload` and
restart `vicinae.service` after the install.

The wallpaper picker uses the installed controller and bundled images under
`/usr/share/pond-interface/wallpaper`. It needs PyQt6 and `zenity`. The Fedora
patch draws the gradient panel border with Qt 6.11 shape fills.

## Login and lock screens

The Pond lockscreen is available in Niri with `Super+L` when the Pond Niri
bindings are enabled. It uses the installed Pond system files and PAM.

To select the Pond login screen on a system with SDDM, KWin's Wayland greeter,
and the Pond system files installed, run:

```sh
POND_DRY_RUN=1 ./pond install-dm
sudo ./pond install-dm
```

The command installs a root-owned SDDM theme and selects SDDM for the next boot.
It leaves the running display manager and session alone. It keeps other SDDM
settings and refuses conflicting theme configuration or unexpected files. It
requires Fedora's installed Pond QML modules and SELinux tools. Test the
login after a reboot. The preview uses a mock backend and does not test PAM.
To select Plasma Login Manager again, run:

```sh
sudo systemctl enable --force plasmalogin.service
```

If login fails after reboot, switch to a text console with `Ctrl+Alt+F3`,
sign in, run that command, and reboot.

Remove `/etc/sddm.conf.d/zz-pond-fedora.conf` to restore
the previous SDDM theme selection. Do not restart a display manager in a
running desktop session.

## App installer and updates

```sh
./pond build-package-manager
POND_DRY_RUN=1 ./pond install-package-manager
./pond install-package-manager
```

These commands work with the existing launcher. They do not rebuild or restart
Vicinae. Open `Install apps` in the launcher after installation. If Vicinae does
not detect the new bundle, restart `vicinae.service` when convenient.

The build uses Cargo with the upstream lockfile and the extension's existing
`npm ci` and build script. It needs Rust, Node.js, npm, `pkg-config`, and
`flatpak-devel`. It uses the same Cargo target directory for the CLI and
extension bridge under `fedora-tools/.build/package-manager`.

The installer places the CLI at `/usr/libexec/pond/pm` and a forwarding command
at `/usr/local/bin/pm`. It copies upstream catalog icons to
`/usr/share/pond-pm/icons`. It installs the upstream bundle at
`$XDG_DATA_HOME/vicinae/extensions/pond-pm-extension`, or under
`~/.local/share` when `XDG_DATA_HOME` is unset. It checks the previous bundle's
hashes before replacement and refuses local edits. Bundle replacement removes
obsolete generated files and causes Vicinae to scan the new bundle.

On Fedora, `libpm` searches native packages in the configured DNF repositories
and reuses upstream catalog details where package names match. It maps known
renamed packages and hides upstream native entries without an available Fedora
package. Native search uses cached metadata. Run `dnf5 makecache` if DNF reports
that its cache is missing. Flatpak entries keep the upstream Flathub source and
need a system Flathub remote. The shell shows DNF download progress when DNF
reports an aggregate percentage.

`pm -a` checks DNF and Flatpak updates. It prints `true` or `false` only after a
successful check and returns a nonzero status on errors. `pm -u` updates native
packages through `pkexec /usr/bin/dnf5` and keeps the upstream Flatpak update
path. The desktop's Polkit agent handles authentication. No authorization rule
is added. The CLI returns 0 after success, 2 when DNF recommends a reboot, and
1 on failure. A failed reboot check is an error, not a reboot recommendation.

## Launcher

```sh
./pond build-launcher
./pond install-launcher
systemctl --user restart vicinae.service
```

The launcher commands also build and install the package manager and extension.
The launcher build requires the development dependencies used by the upstream
Vicinae CMake project. CMake reports any missing dependencies. The install
uses `sudo`, installs the launcher under `/usr`, and restores the input
server's existing `cap_dac_override` capability. Restarting the user service
is separate so it does not interrupt the launcher during the install.

Use `JOBS=8 ./pond build` or `JOBS=8 ./pond build-launcher` to set parallelism.
The default is four jobs. Build files are in `fedora-tools/.build`.

## Workflow tests

```sh
cd fedora-tools
python3 -m unittest discover -s tests -v
```

The tests use temporary homes and local Git repositories. They do not contact
upstream, install system files, or restart the shell.

## Upstream and licenses

The source pins refer to [Pond](https://github.com/bflycomputer/pond-interface),
[the package manager](https://github.com/bflycomputer/package-manager), and
[the Butterfly Vicinae fork](https://github.com/bflycomputer/vicinae).
Their license texts are preserved under `licenses/`. The Codexbar patch keeps
its provider icon license. Other bundled notices remain in the source checkouts.
