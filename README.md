*Please be aware, this library is still experimental and may change in the future.*

# GNOME (Skink)

Native GNOME application bindings for Skink — GTK 4 + libadwaita +
GtkSourceView 5, in pure Skink with no C shim. Build real desktop apps
with the standard modern GNOME stack: AdwApplicationWindow, header bars,
toasts, preferences rows, alert dialogs, menus, actions, dark-mode
support, and IDE-grade source editing with syntax highlighting.

## Modules

| module       | contents                                                     |
|--------------|--------------------------------------------------------------|
| `gnome`      | GTK4 core: `GtkApplication`, signals, windows, header bars, boxes, grids, stacks, entries, switches, lists, dropdowns, text views, menus/`GAction`s, GLib main loop, clipboard |
| `adwaita`    | libadwaita: `AdwApplication(Window)`, `ToolbarView`, toasts, banners, status pages, preference rows (action/switch/spin/combo/entry/password/expander), alert dialogs, about dialog, style manager |
| `sourceview` | GtkSourceView 5: syntax highlighting, language/style managers, source buffers/views, undo, search/replace, completion, snippets, gutters/marks, whitespace display, minimap, encodings, async file load/save |

Every object is an opaque handle. All `gnome.*` functions work on
adwaita and sourceview objects too — an `AdwApplicationWindow` accepts
`gnome.WindowSetTitle`, a `GtkSourceView` accepts `gnome.TextView*` and
`gnome.Widget*` functions, and a `GtkSourceBuffer` accepts
`gnome.TextBuffer*` functions.

## Requirements

- Linux with GTK 4, libadwaita ≥ 1.5, and GtkSourceView ≥ 5.12 runtime
  libraries (`libgtk-4.so.1`, `libadwaita-1.so.0`,
  `libgtksourceview-5.so.0`) — present on a typical GNOME development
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

The package's `[link]` section adds the GTK/libadwaita/GtkSourceView
sonames plus explicit GObject/GIO/GLib sonames to the link automatically
when you import the modules.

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
switch row, and a destructive alert dialog — is in `hello.skink`.
`sourceview_demo.skink` is an IDE-like editor demo with Python syntax
highlighting, completion, search highlighting, diagnostic gutter marks,
whitespace display, and a minimap:

```bash
SKINK_HOME=/path/to/skink skink -o hello hello.skink
./hello
SKINK_HOME=/path/to/skink skink -o sourceview_demo sourceview_demo.skink
./sourceview_demo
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
| `Signal`          | `fn(emitter)`                       | application `activate`, `startup`, `shutdown`, `clicked`, `toggled`, `changed`, `search-changed`, `map`, `unmap` |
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

### Source editors and IDE features

Import `mod/markoxley/skink-gnome/sourceview` and call
`sourceview.Init()` during startup/activate. A minimal editor with
syntax highlighting, line numbers, current-line highlight, indentation
configuration, whitespace display, and word completion:

```skink
sourceview.Init()

buf := sourceview.BufferNewForLanguageID("python")
sourceview.BufferSetStyleSchemeID(buf, "Adwaita-dark")
gnome.TextBufferSetText(buf, "print('hello')\n")

editor := sourceview.ViewNewWithBuffer(buf)
gnome.Unref(buf)                         // the view now owns a reference
gnome.TextViewSetMonospace(editor, true)
sourceview.ViewSetShowLineNumbers(editor, true)
sourceview.ViewSetHighlightCurrentLine(editor, true)
sourceview.ViewSetAutoIndent(editor, true)
sourceview.ViewSetIndentOnTab(editor, true)
sourceview.ViewSetInsertSpacesInsteadOfTabs(editor, true)
sourceview.ViewSetTabWidth(editor, 4)

drawer := sourceview.ViewSpaceDrawer(editor)
sourceview.SpaceDrawerSetTypesForLocations(
    drawer, sourceview.SpaceLocationAll, sourceview.SpaceTypeAll)
sourceview.SpaceDrawerSetEnableMatrix(drawer, true)

words := sourceview.CompletionWordsNew("")
sourceview.CompletionWordsRegister(words, sourceview.ViewGetBuffer(editor))
sourceview.CompletionAddProvider(sourceview.ViewCompletion(editor), words)

scroll := gnome.ScrolledWindowNew()
gnome.ScrolledWindowSetChild(scroll, editor)
// use scroll as the window/page content
```

Because `GtkSourceView` subclasses `GtkTextView`, all normal widget and
text-view helpers apply. `sourceview` adds language/style management,
undo/redo, source marks, gutter renderers, snippets, synchronous and
asynchronous search/replace, minimap creation, and asynchronous file
loading/saving.

Search positions are character offsets:

```skink
settings := sourceview.SearchSettingsNew()
sourceview.SearchSettingsSetText(settings, "needle")
search := sourceview.SearchContextNew(buffer, settings)
searchResult := sourceview.SearchForward(search, 0)
if searchResult.Found {
    err := sourceview.SearchReplace(search, searchResult.Start, searchResult.End, "replacement")
}
```

File load/save callbacks use the same non-capturing top-level-fn rules
as signals. Their shape is `fn(result: string, operation: string)`;
finish inside the callback:

```skink
fn loaded(result: string, loader: string) {
    err := sourceview.FileLoaderLoadFinishError(loader, result)
    // inspect the buffer, then release/quit as appropriate
}

loader := sourceview.FileLoaderNew(buffer, file)
sourceview.FileLoaderLoadAsync(loader, 0, loaded)
```

Keep the loader/saver, file, buffer, and application alive until the
callback runs. `gnome.ApplicationHold` is useful when an application has
no open window during a background file operation.

### Ownership

Widgets parented into a container are owned by it; destroying the
window frees the tree. Two ownership rules to know:

- **GTK refs it** → safe to `gnome.Unref` your own reference:
  `GMenu`s after `MenuButtonSetModel`, `GSimpleAction`s after
  `ActionAdd`, `GApplication`s, models after `adwaita.ComboRowSetModel`,
  and action groups after `WidgetInsertActionGroup`.
- **GTK consumes ownership** → do NOT `Unref`: the model reference passed
  to `DropDownNew` (that constructor is unusually transfer-full).

String getters return Skink-owned copies — nothing to free. Object
getters return NULL as a zero-valued pointer, not the `""` string value;
test them with `int64(handle) == 0`. When an API accepts a nullable
object, pass `gnome.NullHandle()` (or `sourceview.NullHandle()`), never
`""`.

## API overview

```skink
// app lifecycle
gnome.ApplicationNew(id) / gnome.GApplicationNew(id) / adwaita.ApplicationNew(id)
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

// source editing (GtkSourceView 5)
sourceview.Init / NullHandle / Version / CheckVersion
sourceview.BufferNew / BufferNewForLanguageID / ViewNew / ViewNewWithBuffer / ViewGetBuffer
sourceview.BufferSetLanguageID / BufferLanguageID / BufferSetStyleSchemeID / BufferStyleSchemeID
sourceview.BufferSetHighlightSyntax / BufferSetHighlightMatchingBrackets / BufferEnsureHighlight
sourceview.BufferUndo / Redo / CanUndo / CanRedo / BufferSetUndoEnabled / BufferModified
sourceview.BufferInsertAtOffset / DeleteRange / GetTextRange / PlaceCursor / SelectionOffsets / SelectRange
sourceview.ViewSetShowLineNumbers / ShowLineMarks / HighlightCurrentLine / ShowRightMargin
sourceview.ViewSetAutoIndent / IndentOnTab / InsertSpacesInsteadOfTabs / TabWidth / IndentWidth
sourceview.ViewSetSmartBackspace / SmartHomeEnd / BackgroundPattern / EnableSnippets
sourceview.LanguageManagerDefault / GetLanguage / GuessLanguage / LanguageIds / SearchPath
sourceview.StyleSchemeManagerDefault / GetScheme / SchemeIds / SearchPath / ForceRescan
sourceview.SearchSettingsNew / SearchContextNew / SearchForward / SearchBackward / Search*Async / SearchReplace*
sourceview.BufferCreateMarkAtOffset / BufferForwardMarkOffset / BufferMarksAtOffset / BufferRemoveMarks / MarkAttributes*
sourceview.ViewGutter / GutterInsert / GutterRendererTextNew / GutterRendererPixbufNew
sourceview.ViewSpaceDrawer / SpaceDrawerSetTypesForLocations / SpaceDrawerSetEnableMatrix
sourceview.ViewCompletion / CompletionWordsNew / CompletionSnippetsNew / CompletionAddProvider
sourceview.SnippetNew / SnippetNewParsed / SnippetChunkNew / SnippetManagerDefault
sourceview.MapNew / MapSetView (minimap)
sourceview.EncodingUTF8 / EncodingDefaultCandidates / FileNewForPath / FileLoader* / FileSaver*

// misc
gnome.NullHandle / DisplayAvailable / TimeoutAdd / IdleAdd / SourceRemove / ClipboardSetText / Unref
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
- **GtkSourceView is broad but not exhaustive**: editor-core objects,
  built-in completion providers, snippets, searching, files, gutters,
  marks, whitespace, and minimap are bound. Printing, annotations, and
  custom completion/hover/indenter provider implementations are not yet
  exposed because they require additional varargs/property or GObject
  interface machinery. Configurable custom text/source tags are likewise
  not exposed yet because GTK configures tags almost entirely through
  GObject properties.
- **File operations are asynchronous-only**, matching GtkSourceView.
  Cancellation is available through `CancellableNew` and the
  `*AsyncCancellable` variants; byte-progress callbacks are not currently
  exposed. Use the finish functions inside `fn(result, operation)`
  callbacks.
- **Runtime version differences** matter for a few GtkSourceView APIs
  (noted in function comments, such as search-path append/prepend and
  visible-only search). Use `sourceview.CheckVersion` when targeting
  older GtkSourceView 5 installations.
- **ABI layout**: iterator/list/color shims target normal 64-bit GLib
  Linux platforms (x86_64 and aarch64). They are not currently portable
  to 32-bit GTK builds.
- **Headless behavior**: `gnome.InitCheck`/`gnome.DisplayAvailable`
  require an actual default `GdkDisplay`, because GTK 4 can report init
  success even when the requested backend failed. `sourceview.Init`
  returns false in that case and skips upstream initialization; buffers,
  languages, styles, searching, snippets, and encodings still have
  display-free test coverage, while widgets and completion providers must
  not be constructed without a display.
- **Package-wide linking**: Skink manifests are package-scoped rather
  than per-module, so importing even only `gnome` currently requires the
  GtkSourceView runtime to be present at link time. Splitting core GTK
  and source-editor packages would be needed to avoid that dependency.
- **Windows-only?** No — GTK4/GtkSourceView are cross-platform, but the
  manifest currently targets Linux (`os = "linux"`).
- Widget and completion-provider tests require a display
  (`gnome.InitCheck` gate). Asynchronous search/file tests use a plain
  `GApplication` main loop and also run headless.

## Running the tests

```bash
SKINK=/path/to/skink SKINK_HOME=/path/to/skink-home \
    sh $SKINK_HOME/skink_test.sh gnome_test.skink
SKINK=/path/to/skink SKINK_HOME=/path/to/skink-home \
    sh $SKINK_HOME/skink_test.sh adwaita_test.skink
SKINK=/path/to/skink SKINK_HOME=/path/to/skink-home \
    sh $SKINK_HOME/skink_test.sh sourceview_test.skink
```

Widget tests skip gracefully on headless systems.

## License

Apache-2.0

## Author

Mark Oxley
