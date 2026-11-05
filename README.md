*Please be aware, this library is still experimental and may change in the future.*

# GNOME (Skink)

Native GNOME application bindings for Skink — GTK 4 + libadwaita, in
pure Skink with no C shim. Build real desktop apps with the standard
modern GNOME stack: AdwApplicationWindow, header bars, toasts,
preferences rows, alert dialogs, menus, actions, and dark-mode support.

## Modules

| module    | contents                                                        |
|-----------|-----------------------------------------------------------------|
| `gnome`   | GTK4 core: `GtkApplication`, signals, windows, header bars, boxes, grids, stacks, entries, switches, lists, dropdowns, text views, menus/`GAction`s, GLib main loop, clipboard |
| `adwaita` | libadwaita: `AdwApplication(Window)`, `ToolbarView`, toasts, banners, status pages, preference rows (action/switch/spin/combo/entry/password/expander), alert dialogs, about dialog, style manager |

Every object is an opaque handle. All `gnome.*` functions work on
adwaita objects too — an `AdwApplicationWindow` accepts
`gnome.WindowSetTitle`, `gnome.Signal`, `gnome.BoxAppend`, etc.

## Requirements

- Linux with GTK 4 and libadwaita ≥ 1.5 runtime libraries
  (`libgtk-4.so.1`, `libadwaita-1.so.0`) — present on every GNOME
  desktop. `-devel` packages are **not** required: the manifest links
  via `-l:` sonames.
- A display session (Wayland or X11) to actually run apps.

## Installation

Distributed through `scales`, the Skink package manager. Inside a
project directory (one containing a `skink.toml` — create one with
`scales init` if needed):

```bash
scales add mod/markoxley/skink-gnome            # latest, records it in skink.toml
scales add mod/markoxley/skink-gnome@v1.0.0     # pin a specific tag
```

The package's `[link]` section adds `-l:libgtk-4.so.1 -l:libadwaita-1.so.0`
to the link automatically when you import the modules.

## Quick start

```skink
module main

import "mod/markoxley/skink-gnome"
import "mod/markoxley/skink-gnome/adwaita"

fn onActivate(app: string) {
    win := adwaita.ApplicationWindowNew(app)
    gnome.WindowSetTitle(win, "Hello GNOME")
    gnome.WindowSetDefaultSize(win, 400, 200)

    view := adwaita.ToolbarViewNew()
    adwaita.ToolbarViewAddTopBar(view, gnome.HeaderBarNew())

    btn := gnome.ButtonNew("Click me")
    gnome.WidgetAddCssClass(btn, "suggested-action")
    gnome.Signal(btn, "clicked", onClick)
    gnome.WidgetSetMarginAll(btn, 24)
    adwaita.ToolbarViewSetContent(view, btn)

    adwaita.WindowSetContent(win, view)
    gnome.WindowPresent(win)
}

fn onClick(btn: string) {
    println("clicked")
}

fn main() -> int {
    app := adwaita.ApplicationNew("com.example.Hello")
    gnome.Signal(app, "activate", onActivate)
    return gnome.ApplicationRun(app)
}
```

A fuller example — menus, actions, shortcuts, toasts, a dark-mode
switch row, and a destructive alert dialog — is in `hello.skink`:

```bash
SKINK_HOME=/path/to/skink skink -o hello hello.skink
./hello
```

## Concepts

### Application lifecycle

Create an app, connect `activate` (build the UI there) and optionally
`startup` (register actions/shortcuts), then `ApplicationRun`:

```skink
app := adwaita.ApplicationNew("com.example.App")   // or gnome.ApplicationNew
gnome.Signal(app, "activate", onActivate)
gnome.Signal(app, "startup", onStartup)
return gnome.ApplicationRun(app)
```

`AdwApplication` initializes libadwaita and loads its stylesheet
automatically — always prefer it over `GtkApplication` for GNOME apps.

### Signals

`gnome.Signal` connects a handler `fn(emitter: string)` — covers
every void signal with no extra parameters:

| helper            | handler shape                       | signals |
|-------------------|-------------------------------------|---------|
| `Signal`          | `fn(emitter)`                       | `clicked`, `activate`, `startup`, `shutdown`, `toggled`, `changed`, `search-changed`, `map`, `unmap`, `destroy` |
| `SignalArg`       | `fn(param, emitter)`                | `notify::*` → `cb(pspec, obj)`; `row-activated` → `cb(row, listbox)`; `activate` (GSimpleAction) → `cb(param, action)` |
| `SignalBool`      | `fn(emitter) -> int`                | `close-request` → return non-zero to veto closing |
| `SignalBoolArg`   | `fn(param: int, emitter) -> int`    | `state-set` → param is the requested state; return non-zero to block |

Handlers must be top-level (non-capturing) `fn`s — Skink fn values
don't capture variables, so share state via globals (see
`hello.skink`). The return value from `Signal*` is a handler id
for `SignalDisconnect`.

### Actions & menus

The GNOME way to wire menu items and shortcuts:

```skink
quit := gnome.SimpleActionNew("quit")
gnome.SignalArg(quit, "activate", onQuit)
gnome.ActionAdd(app, quit)                              // "app.quit"
gnome.ApplicationSetAccels(app, "app.quit", []string{"<Control>q"})

menu := gnome.MenuNew()
gnome.MenuAppend(menu, "_Quit", "app.quit")
gnome.MenuButtonSetModel(menuBtn, menu)
gnome.Unref(menu)
```

`ActionAdd` works on a `GActionMap`: the application (`app.*` scope),
a `GtkApplicationWindow` (`win.*` scope), or a `GSimpleActionGroup`.
For a plain `GtkWindow` (or any other widget), create a group and
insert it under a scope name:

```skink
grp := gnome.ActionGroupNew()
gnome.ActionAdd(grp, closeAct)
gnome.WidgetInsertActionGroup(win, "win", grp)   // → "win.close"
gnome.WidgetActivateAction(win, "win.close")     // invoke it
gnome.Unref(grp)
```

### Layout

`WindowSetChild` takes exactly one widget — build layouts with
`BoxNew`/`BoxAppend`, `GridNew`/`GridAttach`, `StackNew`, `PanedNew`,
`ScrolledWindowNew`, `FrameNew`, `CenterBoxNew`. The adwaita
`ToolbarView` (`AddTopBar`/`SetContent`) is the standard window
skeleton.

### Ownership

Widgets parented into a container are owned by it; destroying the
window frees the tree. Two ownership rules to know:

- **GTK refs it** → safe to `gnome.Unref` your own reference:
  `GMenu`s after `MenuButtonSetModel`, `GSimpleAction`s after
  `ActionAdd`, `GApplication`s.
- **GTK consumes ownership** → do NOT `Unref`: models passed to
  `DropDownNew`/`adwaita.ComboRowSetModel`, action groups after
  `WidgetInsertActionGroup`.

String getters return Skink-owned copies — nothing to free.

## API overview

```skink
// app lifecycle
gnome.ApplicationNew(id) / adwaita.ApplicationNew(id)
gnome.ApplicationRun(app) / ApplicationQuit(app) / ApplicationGetDefault()
gnome.AppIdIsValid(id)

// windows
gnome.ApplicationWindowNew(app) / adwaita.ApplicationWindowNew(app)
gnome.WindowSetTitle / SetDefaultSize / SetChild / SetTitlebar / Present / Close / Destroy
gnome.WindowSetTransientFor / SetModal / SetResizable / Maximize / Fullscreen

// widgets (all return handles)
gnome.BoxNew / GridNew / StackNew / ScrolledWindowNew / PanedNew / FrameNew / CenterBoxNew / SeparatorNew
gnome.ButtonNew / ButtonNewIcon / LabelNew / EntryNew / SearchEntryNew
gnome.SwitchNew / CheckButtonNew / SpinButtonNew / ScaleNew / ProgressBarNew / SpinnerNew
gnome.ListBoxNew / ListBoxRowNew / DropDownNew / DropDownFromStrings / StringListNew
gnome.TextViewNew / PictureNew / ImageNew / MenuButtonNew
adwaita.ToolbarViewNew / WindowTitleNew / ToastNew / ToastOverlayNew / BannerNew / StatusPageNew
adwaita.PreferencesGroupNew / ActionRowNew / SwitchRowNew / ExpanderRowNew / SpinRowNew / ComboRowNew / EntryRowNew / PasswordEntryRowNew

// signals, actions, menus
gnome.Signal / SignalArg / SignalBool / SignalBoolArg / SignalDisconnect
gnome.SimpleActionNew / ActionAdd / ApplicationSetAccels
gnome.MenuNew / MenuAppend / MenuAppendSection / MenuAppendSubmenu

// styling & state
gnome.WidgetAddCssClass / SetHexpand / SetVexpand / SetMarginAll / SetSensitive / SetTooltipText
adwaita.StyleManager / StyleSetColorScheme (dark mode)

// dialogs
adwaita.AlertDialogNew / AlertDialogChoose / DialogPresent
adwaita.AboutDialogNew / AboutSet*

// misc
gnome.TimeoutAdd / IdleAdd / SourceRemove / ClipboardSetText / Unref
```

## Notes and limitations

- **Handler signatures are fixed** at three shapes. Signals with other
  signatures (e.g. multi-argument) aren't directly connectable yet.
- **Callback safety**: handlers run on the GTK main thread — safe for
  any Skink code, but don't call GTK from `spawn`ed threads; marshal
  work back with `gnome.IdleAdd`.
- **`row-activated`-style signals** use `SignalArg` — cb is `fn(param, emitter)`.
- **`state-set` semantics**: returning non-zero from a `SignalBool`
  handler stops the default state change.
- **Varargs GTK APIs** (`g_object_set`, `gtk_alert_dialog_new`) are
  not bound — use the typed setters wrapped here.
- **Windows-only?** No — GTK4 is cross-platform, but the manifest
  currently targets Linux (`os = "linux"`).
- Widget tests require a display (`gnome.InitCheck` gate).

## Running the tests

```bash
SKINK=/path/to/skink SKINK_HOME=/path/to/skink-home \
    sh $SKINK_HOME/skink_test.sh gnome_test.skink
SKINK=/path/to/skink SKINK_HOME=/path/to/skink-home \
    sh $SKINK_HOME/skink_test.sh adwaita_test.skink
```

Widget tests skip gracefully on headless systems.

## License

Apache-2.0

## Author

Mark Oxley
