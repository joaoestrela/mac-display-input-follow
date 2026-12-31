# mac-display-input-follow

When an external monitor with several inputs is switched away from your Mac, macOS can't tell: the cable is still connected, so your windows stay on a screen you can no longer see.

`display-follow` watches each external monitor's **active input over DDC/CI** and, by default:

- **Monitor switched to another input:** mirrors the external display onto the laptop screen, so every window gathers there. The Mac keeps sending a signal, so the monitor can still find it.
- **Monitor switched back to the Mac:** stops mirroring, and the monitor is a separate display again.

Each monitor can instead be turned off in software, or left alone, and can run your own commands on each switch.

It runs as a `launchd` login item and checks the monitors once a second. Each external monitor is followed on its own.

## Requirements

- Apple Silicon Mac. DDC goes through `IOAVService`, which is Apple Silicon only.
- Monitor with DDC/CI enabled in its on-screen menu.
- Xcode Command Line Tools (`swiftc`). The build uses plain `swiftc`, not SwiftPM.

## Install

Run this while the monitors are showing the Mac:

```bash
make install     # builds display-follow, installs to ~/.local/bin, runs setup if there is no config yet, loads the login item
```

Other targets: `make check` (offline checks), `make stop`, `make start`, `make restart`, `make logs`, `make uninstall` (stops the watcher, which turns displays back on, and removes the binary, login item and state; your config is kept).

Only one watcher runs at a time: a second one (say, from `brew services` next to `make install`) logs that another is running and exits. The log is moved to `display-follow.log.1` when it passes 5 MB.

### With Homebrew

The formula lives in this repository, so tap it directly:

```bash
brew tap joaoestrela/display-follow https://github.com/joaoestrela/mac-display-input-follow
brew install --HEAD display-follow
display-follow setup                   # while each monitor shows the Mac
brew services start display-follow     # logs to $(brew --prefix)/var/log/display-follow.log
```

`brew upgrade --fetch-HEAD display-follow` picks up new commits. Use either Homebrew or `make install`, not both: only one of them would run.

### From a release

Each `v*` tag builds an arm64 binary and attaches `display-follow-<tag>-macos-arm64.tar.gz` (with a `.sha256`) to a GitHub release. Unpack it and run `./install.sh` while each monitor shows the Mac: it installs the binary to `~/.local/bin`, runs setup if there is no config yet and loads the login item, like `make install`. The binary is ad-hoc signed, not notarized; `install.sh` clears the quarantine flag.

To cut a release, set the version in `Sources/DisplayFollowCore/Version.swift`, commit, then push a matching tag (`v0.2.0` for `0.2.0`); the workflow fails if they differ.

## Configure

`display-follow setup` records each external monitor and the input it is showing right now, so run it while the Mac is on screen. Monitors that don't answer over DDC are skipped. It writes `~/.config/display-follow/config.json` (or `$XDG_CONFIG_HOME/display-follow/config.json`):

```json
{
  "confirmReads" : 2,
  "ddcLossTimeout" : 30,
  "interval" : 1,
  "monitors" : [
    {
      "name" : "MSI MAG322UPF", "vendor" : 13929, "model" : 19911, "serial" : 16843009,
      "macInput" : 17,
      "action" : "mirror",
      "onAway" : "osascript -e 'set volume output muted true'",
      "onBack" : "osascript -e 'set volume output muted false'"
    }
  ],
  "wakeGrace" : 5
}
```

- `interval`: seconds between DDC reads.
- `confirmReads`: how many reads in a row must agree before acting, so one bad reading can't turn a monitor off. With the defaults, a switch takes effect in about 2 seconds.
- `wakeGrace`: seconds to wait after the Mac or its displays wake before acting. Polling pauses while the Mac or its displays sleep, so DDC traffic can't keep a monitor awake. Dark wakes (the short maintenance wakes macOS does with the screens off) count as asleep. Displays turned off are turned back on once `wakeGrace` is over, and turned off again if the monitor still shows another input once the 15-second settle window after turning on has passed (see Caveats).
- `ddcLossTimeout`: seconds without a DDC reply after which a monitor that was turned off is turned back on (for example, when it was powered off). `0` disables this.
- `macInput`: the input value the monitor reports while showing this Mac. Run `setup` again if you move the Mac to another port; it keeps the monitor's `action` and hooks.
- `action`: what to do while the monitor shows another input.
  - `mirror` (default): mirror it onto the built-in display (or another active one); windows gather there. The Mac's signal stays on, so if the other source goes away, a monitor with auto input-select comes back to the Mac by itself. Window positions on the external display are not restored afterwards.
  - `disable`: turn the display off in software, as if it were unplugged; windows move to the remaining displays, and macOS moves them back afterwards. This also cuts the Mac's signal: if the other source goes away, the monitor has nothing to switch to and the display stays off until you select the Mac's input on the monitor, or the Mac or its displays next wake.
  - `none`: leave the display alone and only run the hooks. Works with the laptop lid closed.
- `onAway` / `onBack` (optional): shell commands run with `/bin/sh -c` after the monitor switches away from or back to the Mac. They get `DISPLAY_FOLLOW_EVENT` (`away`/`back`), `DISPLAY_FOLLOW_MONITOR`, `DISPLAY_FOLLOW_PORT` and `DISPLAY_FOLLOW_INPUT`. The watcher doesn't wait for them; non-zero exits are logged.

The watcher reloads the file when it changes; no restart needed. `display-follow status` shows the config next to what the monitor reports now.

## Safety

A display turned off in software isn't listed by macOS any more, so `display-follow` records each display it turns off or mirrors, and the last display ID seen on each port, in `~/.local/state/display-follow/state.json` (or `$XDG_STATE_HOME`). The record is written before a display is turned off.

Every second the watcher compares what it sees with what should be. A display that is off is turned back on when:

- its monitor shows the Mac's input;
- the Mac or its displays wake (once `wakeGrace` is over), in case the other source went away during sleep: a display turned off sends no signal, so a monitor left on an empty input would never find its way back;
- the monitor stops answering over DDC for `ddcLossTimeout` seconds;
- nothing else is on screen (for example, the lid is closed);
- its monitor is removed from the config, or disappears (unplugged, or its link dropping out in standby).

This doesn't depend on how the display got there: a display found off on a port the watcher knows is followed the same way, even after a crash or when macOS reported a change as failed that happened anyway. If macOS refuses to turn a display on, the watcher retries, quickly at first and then once a minute, until it works; it never gives up.

When the watcher stops (`make stop`, `make uninstall`, logout, Ctrl-C) or you run `display-follow restore`, it turns back on every display it turned off. Displays that can't be turned on stay in the state file for the next run.

## Commands

| Command | What it does |
|---|---|
| `display-follow setup` | Save each external monitor and the Mac's current input to the config |
| `display-follow status` | Show each external monitor, its config and its current input |
| `display-follow run [--dry-run]` | Watch the monitors. `--dry-run` logs decisions without changing displays |
| `display-follow list` | List online displays with ID, vendor, model, serial and port |
| `display-follow input` | Read each external monitor's input source (VCP `0x60`). Works while a display is disabled |
| `display-follow restore` | Undo every display `display-follow` turned off or mirrored |
| `display-follow off <id>` | Turn a display off in software |
| `display-follow on <id>` | Turn it back on |
| `display-follow version` | Print the version |

## Caveats

- A display is never turned off or mirrored away if it is the only active one (for example, with the laptop lid closed). Hooks still run.
- Uses private Apple APIs: `CGSConfigureDisplayEnabled` to turn the display on and off, `IOAVServiceReadI2C`/`IOAVServiceWriteI2C` for DDC, and `CoreDisplay_DisplayCreateInfoDictionary` to match monitors to displays. Mirroring uses the public `CGConfigureDisplayMirrorOfDisplay`. A macOS update could break them. They are looked up at runtime: if one is gone, the watcher logs which and exits (without being restarted), and displays stay as they are.
- Monitors are told apart by their EDID vendor, model and serial number. Identical monitors that report the same serial (many use a placeholder) share one config entry, so they must be connected to the same input number.
- Each monitor's DDC service is matched to its display through the Apple Silicon port name (`dispextN`) in the IORegistry, which appears in both the DDC service's path and the display's `IODisplayLocation`.
- If the monitor auto-scans inputs when it sees no signal, it may jump to another input in the seconds before the Mac's signal appears after the display is turned back on. For 15 seconds after turning a display on, `display-follow` ignores the monitor reporting another input, so switching away again right after coming back takes up to 15 seconds to take effect. If the monitor still jumps away, turn off auto input-select on the monitor.
- If a display ever stays off, run `display-follow restore`, or unplug and replug the cable. Display changes only last for the login session, so logging out and back in turns it on too.

## Development

```bash
make build check                  # build and run the offline logic checks (Sources/selfcheck)
.build/display-follow run --dry-run
```

The build calls `swiftc` directly instead of using SwiftPM, so it only needs the compiler from the Command Line Tools: `swift test` needs a full Xcode install, and SwiftPM's manifest library can be out of step with the compiler in some Command Line Tools installs. CI (`.github/workflows/ci.yml`) runs `make build check` on an Apple Silicon runner for pushes to `main` and pull requests that touch the code.

## License

[MIT](LICENSE)
