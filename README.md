# jensend-dotfiles
a centralize place for me to save dotfiles of my favorite linux apps config

See [MIGRATION.md](MIGRATION.md) for moving the live configs and the two
watcher automations to another distribution.

## GUI

```sh
./dotfiles          # GUI when a display is available, terminal menu otherwise
./dotfiles gui
./dotfiles menu
```

The window lists every top-level entry in `~/.config`. In an extracted
package, it lists the package contents instead. Each row shows its size; sizes
above 100 MiB are red, above 20 MiB amber.

Checked rows move to the top. When a preset is selected, its configs are
checked, and an amber `~` marks rows whose live files differ from the preset
version.

Buttons:

- **Create package** — snapshot checked live configs into one `.tar.gz`.
- **Load package** — open an archive, then check which configs to restore.
- **Restore checked** — in an extracted package, copy checked configs into
  `~/.config`. Existing files are backed up first.

### Workflow

Old machine:

1. Check the configs to move.
2. Click **Create package**.
3. Copy the `.tar.gz` file to the new machine.

No git commit, push, or network is needed.

New machine:

1. Extract the package:
   `mkdir ~/dotfiles-restore && tar -xzf dotfiles-*.tar.gz -C ~/dotfiles-restore`
2. Run `~/dotfiles-restore/dotfiles`.
3. Check the configs, then **Restore checked**.

The package contains the checked configs, the CLI, the GUI script, and the
`presets/` directory. It works without this git repo.

If the app is already open on the new machine, **Load package** opens the
archive and shows the same checklist. Uncheck what should stay untouched, then
click **Restore checked**.

The preset row provides **Save preset**, **Switch**, **Diff**, and **Undo**.
The dropdown remembers your choice. Choosing a preset checks its configs in the
list, so you can see exactly which dotfiles it covers. `active:` shows the
preset recorded by the switcher, or a preset whose files match the live config.

**Save preset** copies the checked configs' files into `presets/<name>/`.
Switching that preset later replaces only the files it contains; every other
config stays untouched. Presets are included in every exported package, and
**Load package** adds the package's presets to the preset row.

The GUI needs GTK4 and PyGObject (`python3-gi`; distro packages usually named
`python3-gobject` and `gtk4`). Without them, `./dotfiles` falls back to the
terminal menu.

## Terminal

`./dotfiles menu` opens the all-in-one menu:

```text
1  Save configs       ~ -> repo
2  Install configs    repo -> ~
3  Export package     selected configs to .tar.gz
4  Import package     .tar.gz -> ~
5  Switch preset
6  List presets
7  Diff preset
8  Undo preset switch
9  Add apps           ~/.config entries
0  Quit
```

Save, install, and export show a checklist first. Numbers toggle a config,
Enter confirms, `a` selects all, `n` selects none, `q` quits. The Add action
lists directories in `~/.config` that are not included yet.

Every action also works directly:

```sh
./dotfiles save
./dotfiles install --dry-run
./dotfiles export dotfiles.tar.gz
./dotfiles import dotfiles.tar.gz
./dotfiles add
./dotfiles preset list
./dotfiles preset use rounded-maple
./dotfiles preset diff rounded-maple
./dotfiles preset undo
```

`--all` skips the checklist. When stdin is not a terminal, the tool selects
every row, so scripts keep working.

Existing files are backed up under
`~/.local/state/dotfiles/backups/<timestamp>`.

Presets stay in `presets/` and are handled by `scripts/preset`; the GUI and
menu only wrap that tool.

`scripts/test-dotfiles` runs the round-trip check.

The package contains every selected file. Keep secrets out, or encrypt the
archive. Import executes the packaged script, so only import archives you
made.
