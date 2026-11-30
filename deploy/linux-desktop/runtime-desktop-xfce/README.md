# Xfce / Plank desktop

Files that `../assemble-runtime.py` installs into the application layer.

- `cindy-linux-desktop`: PID 1 wrapper, started by `cindy-seccomp`. It requires
  unprivileged user namespaces, starts the session bus, the keyring (managed instances),
  a 1600×1000 Xvfb and `xfce-session`, then Cindy. On stop Cindy gets up to 45 s before its
  dependencies are stopped. The label `io.cindy.entrypoint-sha256` records its SHA-256.
  It exports `GTK_A11Y=atspi` (and clears `NO_AT_BRIDGE`): the session bus starts the AT-SPI
  bus from `at-spi2-core` on demand, so GTK and Chromium interfaces are readable by assistive
  and computer-use tools.
- `xfce-session`: starts xfsettingsd, xfwm4, xfdesktop and Plank, and signals readiness
  once the window manager and Dock reserve their space. Plank is restarted at most three
  times a minute; any other exit ends the session. Once ready it runs `run-user-autostart.py`
  in the background.
- `run-user-autostart.py`: starts the user's own autostart entries (`~/.config/autostart`,
  in the persistent home) with `gio launch`, honoring `Hidden`, `X-GNOME-Autostart-enabled`,
  `OnlyShowIn`/`NotShowIn` and `TryExec`. System entries in `/etc/xdg/autostart` are not run,
  and Cindy's own login item is skipped because this wrapper starts Cindy.
- `apply-appearance.py`, `apply-dock.py`, `apply-dock-apps.py`: theme, wallpaper, Dock
  settings and pinned Terminal and Chrome. Each runs once per home (markers in
  `~/.config/cindy-desktop/`) and keeps unrelated settings. `~/.local/share` is not used.
  After them the session writes the [agent Skills](../runtime-skills/README.md); a
  failure of that step does not stop the session.
- `cindy-dock-terminal` starts bash explicitly, because the account has no login shell.
- `cindy-user-tools.sh`: installed as `/etc/profile.d/cindy-user-tools.sh`. `/etc/profile`
  resets `PATH` for login shells, which agents use to run commands; this puts the home's
  `~/.local/bin` and mise's shims first again, as the image's `PATH` does elsewhere.
  `cindy-dock-chrome` uses a personal Chrome profile with its sandbox and the keyring.
- `helpers.rc`, `cindy-cloud-chrome.helper.desktop`: links opened by Cindy use the same
  Chrome unless the user's own `helpers.rc` says otherwise.
- `seccomp.json`: the syscall allowlist. `cindy-seccomp` answers `clone3` and
  `faccessat2` with ENOSYS, so libc uses the allowed older calls. Do not replace the
  profile with Unconfined.
- [`plank/`](plank/README.md): `libplank` without the Preferences panel.

The desktop packages come from [the dependency base](../runtime-base/README.md).
