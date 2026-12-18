# The native app

How the app in `native/` is built: Rust with eframe/egui, no webview ([ADR-012](../decisions/ADR-012-the-native-app-replaces-electron.md)). It reads and writes the same files the Electron app did, so an upgrade keeps every setting and account. The notes on [usage](04-usage.md) and [alerts](05-alerts.md) say where the numbers come from and when it notifies; this note covers how the app is built.

## Overview

One window, drawn immediately by egui, and one background thread that reads everything. The window repaints only when something changes: a new reading, the pet's next frame, an animation, the pointer.

```mermaid
flowchart LR
    logs["~/.claude, ~/.codex, ~/.cursor"] --> poller
    api["Claude, Cursor APIs<br/>codex app-server"] --> poller
    poller["poller thread<br/>(poller.rs)"] -- "Snapshot" --> app["App<br/>(app.rs)"]
    app -- "Frame" --> screens["screens/"]
    screens -- "Action" --> app
    app -- "Command" --> poller
    poller --> notes["notifications"]
```

- **The poller** (`poller.rs`) reads the Claude logs (`usage.rs`), the account's % (`auth.rs`), Codex (`codex.rs`) and Cursor (`cursor.rs`), checks the alerts (`alerts.rs`) and the reset reminders (`reminders.rs`), and publishes a `Snapshot`. Commands from the window (switch account, log in, save settings, arm a reminder) reach it over a channel and are answered at once, followed by a fresh poll.
- **The app** (`app.rs`) holds what is on screen: the size, the open tab, the settings draft, the speech bubble. Each frame it builds a `Frame` from the latest snapshot and hands it to the screen.
- **The screens** (`screens/`) draw only from the `Frame` and return `Action`s for the app to apply. They never read the poller, the disk or the clock on their own, which is what lets the snapshot gallery render every state from fixtures.

## Code layout

| Where | What |
|---|---|
| `src/ui/` | Generic pieces that know nothing about Clauddy: the theme tokens, icons, controls, surfaces, bars, tags, text |
| `src/components/` | Clauddy's own pieces: the pet, logos, account chip, service rows, meters, status line, breakdowns, heat map, the glance and speech bubbles, the reminder button |
| `src/screens/` | Compact, expanded, pet-only and Settings, and the snapshot gallery |
| `src/platform/` | What the OS has to answer: the cursor watcher, where other apps' windows are (`desk.rs`), the tray, login items, activation, the Windows frame, the Linux display server |
| `src/voice.rs`, `src/talk.rs` | The pet's remarks and blips, and when it says them |
| `src/play.rs`, `src/stage.rs` | Just the pet at play: the weather, the hops and the throw (in screen points, stepped by the app), and when they start and the window they're drawn on |
| `src/updates.rs` | The release check and the installer |

The theme (`ui/theme.rs`) keeps the raw palette private; everything else uses semantic names, and a test fails on a raw colour anywhere else.

## The window on macOS

Floating, the window is a fixed transparent canvas and the card lives inside it: the window never resizes, because a resize shows one empty frame that reads as a blink. Changing size morphs the card within the canvas instead. Clicks off the card fall through to what is behind: a light thread (`platform/cursor.rs`) reads the cursor's screen position every 40 ms and turns click-through on only while the cursor is outside the card (or, in pet-only, outside the pet and its glance).

In the menu bar the window is an ordinary one the card's size, shown under the icon as a popover that closes when it loses focus. It is shown from a timer once the bar's menu has closed: shown from the menu's own handler, macOS hands the next click to the app that was in front. On Windows the menu's handler shows the window itself (`platform::frame::show_window`) so the next frame answers the pick, and a focus lost in the first moments after opening, while the tray menu closes, asks for it back once instead of closing the panel. muda keeps the first menu handler of the run (a `OnceLock`), and the icon is rebuilt each time Clauddy goes back to the tray, so the one handler routes picks through `ROUTE` to the live icon's items.

A hidden window gets no frames, so anything that must happen while it is hidden (the menu's picks) puts it back on screen first.

## The window on Windows

The window fits the card and is transparent around it (DWM blur-behind, with wgpu presenting over it). Underneath, the window keeps its GDI redirection surface, which Windows fills white when the window first shows; that white showed through the margin around the card and stayed, at the window's first size, after any resize. `platform/frame.rs` paints that surface black every frame (GDI's black is transparent under blur-behind), and before the first frame turns off DWM's non-client rendering, so the frame, border, shadow and Windows 11 rounding that winit's caption style and egui-winit's undecorated shadow asked for don't outline the transparent rectangle. That shadow also left the window's top pixel row outside its client area, where it showed as a light line, so the window is subclassed to answer `WM_NCCALCSIZE` with the whole window as client.

## The window on Linux

On Wayland a client can neither keep its window above the others nor place it: winit drops both requests, so the always-on-top widget sank under other windows. In a Wayland session with XWayland running (`WAYLAND_DISPLAY` and `DISPLAY` both set), `platform/display.rs` hands eframe an event loop on X11, where KWin and Mutter honour them; `CLAUDDY_WAYLAND=1` keeps it on Wayland ([ADR-017](../decisions/ADR-017-linux-opens-on-xwayland.md)). Even there, winit asks to stay on top as it maps the window, before the window manager has taken it in, and KWin drops it: the app asks again half a second and three seconds after the window shows, each time it shows.

## The stage

Just the pet plays on a second window ([ADR-019](../decisions/ADR-019-the-pet-plays-on-a-window-over-the-screen.md)): an egui immediate viewport, borderless, transparent, always on top and click-through, the size of the screen the pet is on. It is shown only on frames where something plays and goes away when nothing does, and the pet's own window draws nothing while the pet is out.

- `play.rs` holds the state in screen points (each pet's number: scripted beats for the peekaboo, the spell and the haunt, a beat able to hide the pet below a window's edge, the drive, the sleigh and its presents, the dare, the float, the gallop, the hops; the snow and its piles by column; a throw) and moves it by the time that passed; it never reads the clock or the OS, so its tests drive it in steps.
- `stage.rs` decides when something starts, reads the screen (`NSScreen` on macOS, for the floor above the Dock), the other windows (`platform/desk.rs`) about twice a second and the cursor every frame while something plays, and draws the play on the viewport. macOS keeps the overlay inside the usable area and may place it lower than asked, so the play is drawn from where the window really is.
- `CLAUDDY_PLAY=act|drive|sleigh|dare|peek|spell|float|haunt|gallop|snow|visit` starts a number 3 seconds after launch, and `CLAUDDY_PET=<id>` shows a pet whatever is saved (dev aids).
- The surfaces the pet and the snow land on are the visible stretches of each window's top edge: the parts no window in front covers (`desk::ledges`), plus the floor.
- On macOS a drag on the pet is the app's own, not the OS's: it moves the window after the cursor and keeps the last 120 ms of it, so a fast release can be thrown. The thrown pet's window moves once, to where it lands.

## Pets

A pet is a pair of sprite sheets listed in `src/components/skins.rs`; the catalog, the holiday rule and how to add one are in [pets](06-pets.md).

## Notifications, login and updates

- **Notifications** go through `UNUserNotificationCenter`, from a signed bundle only; at launch the app comes to the front and asks for permission. The loose binary can't notify.
- **Open at login**: the released app registers itself (macOS `SMAppService`, the Windows Run key, a Linux autostart entry); development builds never do.
- **Updates**: see [releases](07-releases.md).

## Files

The same as the Electron app's, in `~/.claude-usage-monitor/`: `config.json` (only the keys the native app edits are rewritten), `accounts.json`, `auth.json` and `alerts.json` per account, `reset-reminders.json`. Its own: `native-ui.json` (size, open sections, the service shown), `native-voice.json` (once-a-day remarks), and `limits-cache.json` per account (the last reading and the polling schedule).

What only the Electron app used goes at launch (`platform/leftovers.rs`): its Chromium profile under the OS's app-data folder (`clauddy`, and the earlier `claude-usage-monitor` and `claude-usage-pet`; a folder by those names that isn't a Chromium profile stays), and `window.json`, `debug.json`, `icon.png` and `electron/` in the data dir. The released app does it; a development build leaves them, so the upgrade from Electron can still be tried.

## Tests

`cargo test --release` in `native/` runs the unit tests (each reader is a port of its JS module and of its tests) and the snapshot gallery: `src/screens/snapshots.rs` renders every screen state into `native/tests/snapshots/*.png` and fails when a render drifts. After an intended change, `UPDATE_SNAPSHOTS=1 cargo test --release` rewrites them; review the PNGs before committing. The gallery renders through wgpu, which only the macOS runner has, so a contributor without a Mac can't refresh it. When a pull request's checks fail in the macOS job's tests, `.github/workflows/snapshots.yml` renders the gallery from the pull request's code, with read access only and no secrets. By default it then comments on the pull request (one comment, rewritten on each push) with how many snapshots changed and the renders to download. If the pull request asked for it, by ticking **Commit the snapshot gallery's renders to this branch** in its description (the template has the box) or with the `update-snapshots` label, a job that never runs the pull request's code checks the files are PNGs with a snapshot's name and commits them to the branch with the `SNAPSHOTS_TOKEN` secret (the owner's token, which can push to a fork that allows edits by maintainers and makes the checks run again). Ticking the box or adding the label after the checks ran takes effect the next time they run (a push, or a maintainer re-running them): the workflow runs from `workflow_run`, as GitHub blocks `pull_request_target` on public repositories ([ADR-020](../decisions/ADR-020-pull-request-bots-run-from-workflow-run.md)). It follows the checks, so a first-time contributor's pull request waits for the same approval ([ADR-016](../decisions/ADR-016-a-failing-gallery-offers-its-renders.md)).
