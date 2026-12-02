# Presets

Pre-exported config snapshots for quick switching. Each preset is a directory
that mirrors `~/.config`, and `scripts/preset` copies the selected one into
place.

You export the configs; the script only switches them.

## Layout

```text
presets/
├── rounded-maple/
│   ├── noctalia/
│   │   └── noctalia-config.toml
│   └── umbriel/
│       └── config.toml
└── square-jetbrains/
    ├── noctalia/
    │   └── noctalia-config.toml
    ├── umbriel/
    │   ├── config.toml
    │   └── appearance.toml       # optional: extra files are copied too
    ├── kitty/
    │   └── kitty.conf            # optional
    └── fastfetch/
        ├── config.jsonc          # optional
        └── logo.txt              # optional, referenced by config.jsonc
```

Only the files present in the preset are copied. A preset can contain any mix
of Noctalia, Umbriel, kitty, and fastfetch. Anything not in the preset is left
untouched.

If you do not want to create subdirectories, a flat preset also works. These
root-level names are mapped to their usual destinations:

| File in the preset | Installed at |
| --- | --- |
| `noctalia.toml` or `noctalia-config.toml` | `~/.config/noctalia/noctalia-config.toml` |
| `umbriel.toml` | `~/.config/umbriel/config.toml` |
| `appearance.toml`, `keybinds.toml`, `window-rules.toml`, `animation.toml`, `layer-rules.toml`, `workspaces.toml`, `workspace-rules.toml` | `~/.config/umbriel/<same name>` |
| `kitty.conf` | `~/.config/kitty/kitty.conf` |
| `fastfetch.jsonc` | `~/.config/fastfetch/config.jsonc` |
| `fastfetch-logo.txt` | `~/.config/fastfetch/logo.txt` |

```text
presets/square-jetbrains/
├── noctalia.toml
├── umbriel.toml
├── kitty.conf
├── fastfetch.jsonc
└── fastfetch-logo.txt
```

Mixing flat and mirrored files in one preset is allowed as long as two files do
not map to the same destination.

## Umbriel split includes

Umbriel's `config.toml` normally pulls in other files:

```toml
[include]
files = ["appearance.toml", "keybinds.toml", "window-rules.toml"]

[include.optional]
files = ["noctalia.toml"]
```

The switcher reads that include graph from the preset and reports which files
are part of the preset and which will stay live:

```text
Umbriel includes:
  bundled  appearance.toml
  shared   keybinds.toml (live file kept)
  optional noctalia.toml (live file kept)
```

- **bundled** files are in the preset and are copied with it.
- **shared** required includes are not in the preset. The current live file is
  kept, so it stays the same when you switch. This is fine for files every
  preset shares, but wrong if the include changes per preset.
- **optional** includes are treated the same way: kept live when absent.
- **external** includes are absolute paths or paths outside the preset; the
  switcher does not manage them.

If a required include changes between looks — typically `appearance.toml` for
corner radius — put it in the preset:

```sh
cp ~/.config/umbriel/appearance.toml \
   presets/square-jetbrains/umbriel/appearance.toml
```

Use `--strict` to make a missing required include an error instead of a warning:

```sh
scripts/preset --strict use square-jetbrains
```

Included files can use `~`, `$VAR`, relative paths, and nested includes; the
switcher resolves them the same way Umbriel does.

## Export a preset

```sh
mkdir -p presets/rounded-maple/{noctalia,umbriel,kitty,fastfetch}

# Noctalia: merged user config, including GUI overrides from settings.toml
noctalia config export > presets/rounded-maple/noctalia/noctalia-config.toml

# Umbriel: copy the entry config (included split files stay in ~/.config)
cp ~/.config/umbriel/config.toml presets/rounded-maple/umbriel/config.toml

# Optional: snapshot an included file, kitty, or fastfetch with the preset
cp ~/.config/umbriel/appearance.toml presets/rounded-maple/umbriel/appearance.toml
cp ~/.config/kitty/kitty.conf presets/rounded-maple/kitty/kitty.conf
cp ~/.config/fastfetch/config.jsonc ~/.config/fastfetch/logo.txt \
   presets/rounded-maple/fastfetch/
```

Noctalia's Fastfetch template merges theme colors into `config.jsonc` and
leaves a `logo.txt` alone. Export Fastfetch after the template has run so the
preset captures the current colors, and include `logo.txt` if the config
references it as a file logo.

Repeat with another name for the other look, for example
`presets/square-jetbrains/`.

Use `noctalia config export` rather than copying the config file directly: the
export merges both config layers into one file, so the snapshot is complete.

## Switch

```sh
scripts/preset list
scripts/preset current
scripts/preset diff square-jetbrains
scripts/preset use square-jetbrains
scripts/preset undo
```

`use`:

1. validates the resulting Umbriel/Noctalia config in a temporary copy,
2. backs up the files it is about to overwrite,
3. copies the preset into `$XDG_CONFIG_HOME` (usually `~/.config`),
4. stashes Noctalia's GUI overrides in `~/.local/state/noctalia/settings.toml`
   so the exported config actually wins,
5. asks Noctalia to reload and sends kitty `SIGUSR1`.

Fastfetch has no daemon to reload; it reads the installed config on its next
run.

If validation fails, nothing is touched. If a copy fails midway, the previous
files are restored automatically.

## Options

```sh
scripts/preset --dry-run use square-jetbrains   # show the file list only
scripts/preset use square-jetbrains --dry-run  # also works
scripts/preset use square-jetbrains --keep-state
scripts/preset use square-jetbrains --no-reload
scripts/preset --strict use square-jetbrains   # fail on a shared required include
scripts/preset --config-home DIR --state-home DIR use square-jetbrains
```

- `--keep-state` leaves Noctalia's `settings.toml` alone. Without it, the file
  is renamed to `settings.toml.preset-<name>` next to the original. Undo puts it
  back.
- `--no-reload` only copies files.
- Global options must come before the subcommand, except the flags also listed
  on `use` and `undo`.

## Backups and undo

Every switch writes a backup under:

```text
~/.local/state/dotfiles-presets/backups/<timestamp>-<preset>/
```

`undo` restores the most recent one, including the stashed Noctalia
`settings.toml`, and marks the backup `.undone`. Switch again to create a new
backup.

## Notes

- If a destination is a symlink, the script writes through it and keeps the
  link. This matters if `~/.config/...` points into the repo.
- If `~/.config/noctalia` is not writable, the script stops before changing
  anything and tells you to run it with sudo or fix ownership. Running it with
  sudo still uses your user's config/state paths.
- Umbriel reloads on file save. Kitty needs the signal the script sends. Noctalia
  is asked to reload through `noctalia msg config-reload`. Fastfetch picks up
  its config the next time it starts.
- Preset metadata is optional: put a `description` file (first line) or a
  `README.md` in the preset directory and `list` will show it.
