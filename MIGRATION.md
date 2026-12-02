# Moving to another distribution

This repository moves the live configs. Two watchers live outside it under
`~/Projects`. They have different portability.

## Watchers

### upstream-watch

`~/Projects/upstream-watch` checks the local `umbriel` and `luciole`
checkouts against their upstream branches. It needs `bash`, `git`,
`notify-send`, and a systemd user timer. These are portable to any systemd
distribution.

After the switch, run:

```sh
~/Projects/upstream-watch/install.sh
```

If the new system has no notification daemon, the script still writes its log
and state. Copy `~/.local/state/upstream-watch` to keep notification
de-duplication. Keep the checkouts under `~/Projects`, or set `UMBRIEL_DIR`
and `LUCIOLE_DIR` in the service unit.

### aerynOS update checker

`~/Projects/aerynos/automation` prepares recipe updates for the aerynOS
packages. It runs `boulder recipe update`, builds with `boulder`, and
install-tests with `moss`. That is an aerynOS toolchain, not a generic Linux
toolchain.

The easiest option is to keep this automation on an aerynOS VM or container.
The automation README already documents the Proxmox path. On a headless host:

```sh
# config.env
NOTIFY_SEND=0
NOTIFY_EXTRA_CMD='...'   # webhook, ntfy, or email relay

loginctl enable-linger "$USER"
```

Then run `./install.sh --enable` inside the VM.

A non-aerynOS host can run the checker only after building `boulder` and
`moss` from `aerynOS/os-tools`. That needs a Rust toolchain, `just`, and
subuid/subgid ranges. The recipes checkout also needs a boulder profile and
`BOULDER_ARGS` pointing at the local data, config, and moss root. This path
works, but it adds maintenance. Prefer the VM unless the new distribution is
aerynOS.

## Current state

As of 2026-12-03:

- `~/Projects/aerynos/packages` is empty.
- There is no local `auto-update/*` branch.
- The recipes checkout is clean.
- The `fcitx5-unikee` update branch for PR #3413 is already on the fork.
- Nothing is waiting to be pushed.

## Noctalia config

Noctalia has two config layers. Files in `~/.config/noctalia/` are the base
config. Changes made in the Noctalia settings window go to
`~/.local/state/noctalia/settings.toml`. The dotfiles manifest copies only the
config directory, so a plain `./dotfiles export` can carry an old base file
while the current GUI settings stay behind.

Export the merged config before saving the package:

```sh
noctalia config export --credentials omit > /tmp/noctalia-config.toml
noctalia config validate /tmp/noctalia-config.toml
cp ~/.config/noctalia/noctalia-config.toml \
   ~/.config/noctalia/noctalia-config.toml.pre-export
cp /tmp/noctalia-config.toml ~/.config/noctalia/noctalia-config.toml
```

If `~/.config/noctalia` is owned by root, fix it first:

```sh
sudo chown -R "$USER:$USER" ~/.config/noctalia
```

Then run `./dotfiles export` again. On the new machine, run
`noctalia config validate` after the restore. A message that names
`surface_container` or `error_container` is about a theme color role, not about
Docker or another container runtime.

## Before wiping the old install

1. Export the configs with `./dotfiles export` or **Create package**.
2. Copy `~/Projects/aerynos` and `~/Projects/upstream-watch`.
3. Copy `~/Projects/umbriel` and `~/Projects/luciole` if they are still
   needed.
4. Optionally copy `~/.local/state/upstream-watch` and
   `~/.local/state/aerynos-update-check` for history and reports.
5. If `~/Projects/aerynos/packages` contains a prepared update, keep it and
   run `git worktree repair` in the recipes checkout after the move.

## After installing the new distribution

1. Restore the configs with the exported package.
2. Keep the projects under `$HOME/Projects`.
3. Install `git`, `gh`, `python3`, `just`, and `notify-send` (usually the
   `libnotify` package).
4. Run `gh auth login`. The old keyring may not transfer.
5. Re-run both install scripts. They recreate the user-unit symlinks:

   ```sh
   ~/Projects/upstream-watch/install.sh
   ~/Projects/aerynos/automation/install.sh --enable   # only with the aerynOS toolchain
   ```

6. Reload and check the timers:

   ```sh
   systemctl --user daemon-reload
   systemctl --user list-timers
   ```

7. Enable lingering if the machine is headless or the user session does not
   start at boot:

   ```sh
   loginctl enable-linger "$USER"
   ```

If the new distribution does not use systemd, run both scripts from cron
instead. Neither script depends on systemd; only the timers do.

## Publishing

`publish-update.sh` needs an interactive terminal, the prepared worktree, and
an authenticated `gh`. If the checker runs on a VM, run the publish step over
SSH on that VM, or copy the worktree to the machine where you will publish.
