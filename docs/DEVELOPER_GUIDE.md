# Sonar Developer Guide

This guide is for people who want to work on Sonar: run it from source, change it, test it and package it. For what the app does, see `README.md` at the top of the project. For how to use it, see the [User Guide](USER_GUIDE.md). For the settings file key by key, see the [Configuration reference](CONFIG.md).

- [The central ideas](#the-central-ideas)
- [Getting started](#getting-started)
- [Project layout](#project-layout)
- [How the app fits together](#how-the-app-fits-together)
- [Running a content search](#running-a-content-search)
- [Searching names](#searching-names)
- [Include and exclude patterns](#include-and-exclude-patterns)
- [The preview](#the-preview)
- [Archives](#archives)
- [Open and the folder button](#open-and-the-folder-button)
- [Settings](#settings)
- [The help windows](#the-help-windows)
- [Look and window frames](#look-and-window-frames)
- [Tests](#tests)
- [Static checks](#static-checks)
- [Packaging](#packaging)
- [Rules for changes](#rules-for-changes)

## The central ideas

**ugrep does the searching.** Sonar builds a command line, runs [ugrep](https://github.com/Genivia/ugrep) as a child process, and shows what it prints. It has no index and no content matching of its own. That applies to the text preview too: the highlighted places are the ones ugrep reports for that file, not Sonar's guess at them.

**A search is pinned when it starts.** The query, the folder, the mode and the settings are read once and kept in one frozen `SearchSpec` for as long as its results are on screen. The rows and the settings can change in the meantime without changing what the results mean.

**The comments record why.** The modules are heavily commented, usually with something that was measured against the real ugrep or the real Qt. Many lines that look like needless complication are there because the simple version failed silently. Read the comments at a site before simplifying it.

`AGENTS.md`, at the top of the project, holds the complete list of rules in a compact form. It is written for AI agents, but it is a useful checklist for anyone.

Sonar began as an extension for the Nautilus file manager. That is gone deliberately, because PyQt6 can't live inside Nautilus's GTK process. Any future file-manager integration has to start Sonar as a separate process, with a folder as its argument.

## Getting started

### What you need

- Linux, with Python 3.11 or newer
- `ugrep`, which is required: `sudo apt install ugrep`
- [uv](https://docs.astral.sh/uv/), which runs the app from the checkout. If you don't have it: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- The `windowchrome` project, checked out beside this one (see below)
- Optionally `poppler-utils`, whose `pdftotext` lets ugrep search the text inside PDFs

`uv` pulls in PyQt6 and PyYAML on the first run. It creates and refreshes the virtualenv from `pyproject.toml` every time, so there is no install step and nothing to activate, and edits to the code take effect at the next start. `pyproject.toml` sets `package = false`: Sonar itself is never built as a Python package.

`.python-version` asks `uv` for Python 3.12. The code has to keep working on 3.11, which is what `requires-python`, `ruff.toml` and `pyrightconfig.json` name.

### The `windowchrome` sibling project

The title bar and window frame on every window and dialog, the wide scroll bars, the enlarged check boxes, the menu and button styling, and the help windows come from **[windowchrome](https://github.com/Clay-Ferguson/windowchrome)**. It is a small reusable PyQt6 library, kept in its own repository so that several apps can share the same look and show their documentation the same way.

It is not on PyPI. `pyproject.toml` finds it by path, in a folder that must sit beside this one. From the project folder:

```bash
cd ..
git clone https://github.com/Clay-Ferguson/windowchrome.git
```

That gives:

```
projects/
├── sonar/
└── windowchrome/          <- must be a sibling, and named this
```

If it is missing, `./start.sh` and `./tests/run.sh` fail immediately with an unresolved path dependency. It is installed as *editable*, so there is nothing to build, and a change made there shows up here at the next run. Other apps use it too, so be careful with changes to it, and read its `README.md` first.

### Running, testing and checking

```bash
./start.sh                      # search the current directory
./start.sh /path/to/folder      # start on a particular folder
./tests/run.sh                  # the tests
./lint.sh                       # ruff, pyright and a syntax check of the shell scripts
```

The folder is the only argument. It is optional, and only fills in the **Folder** row: nothing is searched until you type a query and press Enter. A path to a file starts Sonar on the folder that holds it, and a path that doesn't exist gives a warning and the current directory.

`start.sh` clears `VIRTUAL_ENV` before calling `uv`, because an activated virtualenv (VS Code's terminal activates `.venv` on its own) makes `uv` print a warning.

The checkout and the installed package read the same settings file, `~/.config/sonarex/sonarex-config.yaml`.

### Names

The program and its repository are called "Sonar". Everything else is `sonarex`: the Python package, the Debian package, the installed command, the settings folder, and the desktop entry.

## Project layout

| Path | What it is |
|---|---|
| `sonarex/` | The app. Its modules are described below. |
| `docs/` | The help documents, `CONFIG.md`, this guide, and the screenshots in `img/`. The app reads this folder while it runs, and the whole folder is shipped in the package. |
| `tests/` | The tests, with their own `README.md`. |
| `packaging/` | `build-deb.sh`, the desktop entry template `sonarex.desktop`, and `icons/`. |
| `start.sh` | Runs the app from the checkout. |
| `build.sh` | Runs `packaging/build-deb.sh`, then offers to install the result. |
| `lint.sh` | The static checks. |
| `pyproject.toml`, `uv.lock` | The runtime dependencies, and nothing else. |
| `ruff.toml`, `pyrightconfig.json`, `pytest.ini` | Settings for the development tools, kept out of `pyproject.toml` on purpose. |
| `dist/` | Where the package is built. Not in version control. |

### The modules without Qt

These are plain Python. They must stay free of Qt imports, so that they can be tested without an application, and `test_the_non_widget_modules_never_import_qt` checks that they are.

| Module | What it does |
|---|---|
| `config.py` | The settings file: the `Settings` record, `load_settings()` and `save_settings()`. |
| `patterns.py` | Translates the include and exclude patterns for ugrep and `find`, and refuses the ones that can't work. |
| `spec.py` | `SearchSpec`, the frozen record of one search. |
| `query.py` | The two places where Sonar has to read a query itself: name searches and PDFs. |
| `search.py` | Builds every ugrep and `find` command line for a search, and finds the match positions for the preview. |
| `archive.py` | `Hit`, which is a path plus an optional name inside an archive, and getting text out of archives. |
| `reader.py` | The text the preview shows for a file, or a notice saying why there is none. |
| `launch.py` | Starts the editor or the file manager, and owns the temporary copies of archive members. |

`archive`, `config`, `patterns` and `query` import nothing from the rest of the package.

### The modules with Qt

| Module | What it does |
|---|---|
| `__main__.py` | Entry point: the command line, the ugrep check, the starting folder, and reporting unexpected errors. |
| `window.py` | `MainWindow`: the menus, the query and folder rows, the results list, and running a search. |
| `runner.py` | `SearchRunner`: runs ugrep or `find` and delivers hits as they arrive. |
| `preview.py` | `PreviewPanel`: the right-hand pane, its control bar, and stepping through matches. |
| `highlight.py` | `MatchHighlighter`: paints the match positions it is given. |
| `pdfview.py` | `PdfPane`: shows a PDF and marks matches in it. |
| `statusbar.py` | `SearchStatusBar`: the message, the spinner and the green searching state. |
| `settings.py` | The Settings dialog. |
| `help.py` | Opens the two help documents. |
| `messages.py` | Message boxes in Sonar's own window frame. |
| `style.py` | The shared look: button colors and sizes, the palette, the fixed-width font. |

`style.py` sits at the bottom of the import graph, so that a dialog can match the main window without importing it. It takes only `UI_POINT_SIZE` from the package.

## How the app fits together

Sonar is a single process with one main window, written in Python with PyQt6 widgets. It has no server, no database and no index. The other programs it uses run as child processes:

| Program | Used for | If it is missing |
|---|---|---|
| `ugrep` | Content searches, match positions, reading files out of archives | Sonar says so and exits |
| `find` | Searching names | The search reports that it couldn't be run |
| `stdbuf` | Makes `find` deliver its results line by line | Hits arrive in bursts |
| `pdftotext` | Run by ugrep, to read PDFs | The text in PDFs isn't searched |
| `xdg-open` | Opening PDFs and folders | A dialog says so when the button is pressed |
| The user's Open command | Editing a file | A dialog says so when the button is pressed |

### Startup

`main()` in `__main__.py`:

1. Reads the command line. The folder has to stay optional: `argparse` reports a missing argument on stderr, which nobody sees when the app is started from a desktop icon.
2. Creates the `QApplication` and installs `_report_unhandled()` as the exception hook. Without a hook, PyQt6 ends the whole process when an exception leaves a slot. With it, the error is shown in a dialog and the window survives.
3. Sets the desktop file name to `sonarex`, which ties the window to its icon, then the font size and the palette.
4. Checks that ugrep is there. If it isn't, a dialog says how to install it, and the app exits.
5. Creates the settings file with its defaults if there is none.
6. Shows the window, and then any warning about the folder.

Problems at startup are shown in dialogs and not just printed, for the same reason the folder is optional.

### One search from start to finish

1. **`MainWindow.start_search()`** checks the query, and reads the settings with a single `load_settings()`. It refuses to go on if a pattern in force can't work, or if the folder isn't one.
2. **`SearchSpec.from_settings()`** freezes the search: query, folder, mode, archive depth, fuzziness, and the patterns already translated into arguments. The window keeps it as `self._search`.
3. **`SearchRunner.start()`** ends any search still running and starts ugrep or `find` as a `QProcess`. Its output comes through Qt's event loop, so hits arrive on the GUI thread, with no threads or locks.
4. **`_on_match()`** adds one row per hit. The row's text is only a label. The real `Hit` is stored with it, under `HIT_ROLE`, and everything that opens or previews a file reads that.
5. **`_on_search_finished()`** decides whether the search failed, sorts the rows with the newest file first, and writes the totals to the status bar.
6. **Selecting a row** calls `PreviewPanel.show_hit()` with the hit and the pinned search.

`SearchSpec` exists because reading any of these things again later is a bug. A file found three archive levels down can only be reached again at depth 3, and an approximate match is only highlighted if the fuzziness is the same. There are tests that use the wrong depth and the wrong fuzziness on purpose, to stop this from being simplified away.

### Closing the window

`closeEvent()` stops the search and the spinner, calls `panel.shutdown()`, deletes the temporary copies and closes the help windows. The `shutdown()` call isn't optional: closing while a PDF is still being searched ends the process with a segmentation fault. **File ▸ Exit** calls `close()` and not `quit()`, which would skip all of this.

## Running a content search

`build_argv()` in `search.py` builds the command. With the default settings and `pdftotext` installed it comes to this, written for a shell:

```bash
ugrep --line-buffered -r -i -l -% --files '--filter=pdf:pdftotext -q % -' \
      -g '!node_modules/' ... --stats -- 'QUERY' /absolute/folder
```

| Argument | Why |
|---|---|
| `--line-buffered` | Hits arrive as they are found, not in blocks. |
| `-r`, `-i`, `-l` | Recursive, case-insensitive, and only the names of matching files. |
| `-%` | ugrep's Boolean query language. The query is passed on untouched. |
| `--files` | The Boolean applies to the whole file, so `cat dog` matches with the words on different lines. |
| `--filter=…` | Reads PDFs through `pdftotext`. Left out if that isn't installed. |
| `-z`, `--zmax`, `--separator`, `--format` | Only when archives are searched. See [Archives](#archives). |
| `--fuzzy=N` | Only when near matches are on. |
| `-g …` | The include and exclude patterns. |
| `--stats` | Adds the number of files searched, for the status bar. |
| `--` | A query that begins with `-` is searched for, and not read as an option. |

With archives and near matches off, none of their arguments may appear. `--zmax=0` and `--fuzzy=0` are errors to ugrep and don't mean "off".

The facts about ugrep in this guide come from the code's comments, which were checked against version 7.5.0.

### Reading the output

- **The folder is always absolute**, so every hit begins with `/`. That is how `_take_line()` tells hits from the `--stats` text, which ugrep prints on stdout after the last hit. Once that text begins, nothing after it counts as a hit.
- **Lines are split on `"\n"` only.** `splitlines()` also splits on characters that are legal in a file name.
- **Names are decoded with `os.fsdecode()`**, which keeps names that aren't valid UTF-8 usable. Only the label on screen replaces the bad bytes.
- **`stop()` disconnects the signals before it kills the process**, so an abandoned search can't add rows to the next one.

### Deciding whether it failed

The exit status isn't enough. ugrep returns 0 for matches, 1 for none, and 2 both for a real error and for a file it had to skip. An encrypted archive gives 0 with some builds of ugrep and 2 with others.

So when the status is anything but 0 or 1, `search_error()` reads stderr and drops the lines that are only about a skipped file. Whatever is left is a failure, and is shown in a dialog. A bad status with nothing on stderr counts as a failure too. "No matches" is decided by counting the hits, never from the status.

### Sorting

ugrep can sort only within each folder, so `_sort_by_mtime()` sorts the whole list in Python, once the search is over. Files deleted since they were found lose their row. The sort uses the time alone and is stable, which keeps files from one archive together, because they all have the archive's time.

### Near matches

`--fuzzy` is a property of the whole search, so quoted phrases, regular expressions and negated terms all become approximate. A match always has to begin with the right first character. Both are how ugrep works, so don't work around either. The settings offer at most 3, because the results stop being useful at 4: over `/usr/share/doc`, `copyright` gave 2,285 files exactly, 2,426 at 3 and 4,826 at 4.

## Searching names

ugrep can't search names: it only reports files whose content matched, so never folders or empty files. In **Filenames** mode, `build_name_argv()` runs GNU `find`. For the query `report 2024`:

```bash
stdbuf -oL find /absolute/folder -mindepth 1 '(' -path '*/node_modules' -o ... ')' -prune -o \
      -iname '*report*' -iname '*2024*' -print
```

- `name_terms()` turns the query into patterns. Each word must appear somewhere in the name. A word with `*`, `?` or `[` is matched against the whole name, and quoted words stay together.
- `-mindepth 1` keeps the folder itself off the list, and stops it from being skipped if its own name matches an exclusion.
- `stdbuf -oL` is there because `find` otherwise holds its output back until a buffer fills.
- A query with a `/` is refused before the search, because `-iname` only looks at the last part of a path.
- The include list, archives and near matches don't apply. The exclude list does.
- `find` exits with 1 if it couldn't read some folder, so `name_search_error()` reads its stderr in the same way as for ugrep.

## Include and exclude patterns

The settings file spells exclusions the way `find -path` does. `patterns.py` translates them for each program:

| In the settings | For ugrep | For `find` |
|---|---|---|
| `*/node_modules/*` | `!node_modules/` | `-path */node_modules` |
| `*/a/b/*` | `!**/a/b/**` | `-path */a/b` |
| `*/docs/*.tmp` | `!**/docs/*.tmp` | `-path */docs/*.tmp` |
| `*.log` | `!*.log` | `-name *.log` |

ugrep's `*` never crosses a `/`, which is why a leading `*/` becomes `**/`. For `find`, the trailing `/*` is dropped so that the folder itself is skipped, and never opened.

**A `/` in the wrong place fails silently.** In an include pattern it can make ugrep list nothing at all, even for the other patterns. In an exclude pattern that doesn't start with `*/` it skips nothing. `pattern_problems()` refuses both. It runs when Settings are saved and again before every search, because the file can be edited by hand.

Each list has a switch, `use_included` and `use_excluded`. `Settings.active_included` and `Settings.active_excluded` are the only places where the switches are applied to a search.

## The preview

`PreviewPanel` owns everything about showing one result. The window calls only `show_hit()`, `clear()` and `shutdown()`, and connects the clicks of Open and the folder button. `clear()` is the only way to empty the pane, because it also resets Prev, Next and the counter.

### Reading the file

`read_for_preview()` always returns text and never raises, because it runs while the selection is changing. With the text it says whether that is the file's own or a notice of Sonar's. A file counts as binary if there is a NUL in its first 8 KiB, and files over 2 MiB are described instead of shown. Text is decoded as UTF-8, with bad bytes replaced.

### Finding the matches

`match_spans()` runs ugrep again on the one file and asks for the line, the character column and the matched text of every match. It uses the same query options as the search, so the two agree about what matched. Some details matter:

- **The columns are characters, not bytes**, which is what Qt's document needs.
- **`--tabs=1`** is required. ugrep otherwise expands a tab to the next multiple of 8 columns, and matches after one would be painted too far to the right.
- **The include and exclude patterns are left out.** `-g` also filters files named on the command line, so they could hide the very file that was found.
- **It never reports a problem.** If anything goes wrong, or it takes longer than 10 seconds, the file is shown without highlighting.

It runs on the GUI thread. At the 2 MiB limit the worst case was measured at about 16 ms.

### Painting them

`MatchHighlighter` is a `QSyntaxHighlighter`, which formats a line only when that line is laid out. The more obvious `setExtraSelections()` was about 14 times slower on a file with 88,000 matches. The positions have to be set *before* the text, because setting the text is what starts the painting. Moving to another match repaints only the lines that change.

### PDFs

`PdfPane` renders PDFs with QtPdf, which comes with the PyQt6 wheel. Debian packages it separately. If it is missing, `PDF_AVAILABLE` is false, and PDFs show the "binary file" notice.

- Qt's PDF search takes one literal string. `literal_query_term()` picks the first plain term of the query, skipping regular expressions and negated terms. If there is none, the PDF is shown without marks.
- Pages are searched lazily, so the counter climbs for a while after a long document opens.
- `setCurrentSearchResultIndex()` marks a match but doesn't scroll to it, so `go_to()` also jumps to it.
- The colors of the marks can't be changed.

After a name search nothing is marked, in PDFs or in text, because the query was about the name.

## Archives

With archives on, a result is a path plus a name inside it. `Hit(path, member)` keeps the two apart, and they are joined only for display.

- **Parsing.** ugrep prints `archive.zip{member}`, which is ambiguous on its own. Sonar asks for the member a second time after a tab, and `parse_result_line()` accepts only a split where the two agree.
- **Reading a member** goes back through ugrep, not through `unzip` or Python's `zipfile`, so every format that can be searched can also be read. It works line by line, so it is only good for text, and a file with no newline at its end gains one.
- **Finding a member again.** A pattern with a `/` never matches inside an archive, so `member_glob()` uses only the file's own name, with special characters replaced by `?`. That can match more than one member, so the output is always filtered by the exact name.
- **Nested archives.** ugrep joins the levels with a colon, which is also legal in a file name. `member_levels()` splits on it only when the search went deeper than one level.
- **The include list applies to the files inside an archive**, not to which archives are opened. So archive extensions don't belong in it, except for ones ugrep doesn't recognize, such as `.jar`.

ugrep skips encrypted and damaged archives, and Sonar doesn't report them.

## Open and the folder button

`open_hit()` in `launch.py` chooses the program: `xdg-open` for PDFs and folders, and the configured Open command for everything else. `open_folder()` shows the folder that holds the file, or that holds the archive.

- **No shell is involved.** `build_open_argv()` splits the command with `shlex` and puts the path in place of `%s`, or at the end.
- **The command is read at each click**, so a change in Settings applies at once.
- **The program is started in a session of its own**, with its streams discarded, so it outlives Sonar and can't block it.
- **Sonar's virtualenv is taken out of its environment.** Otherwise VS Code would offer Sonar's Python for whatever project it opens.
- **Errors are returned as text**, never raised, and the window shows them.

`TempCopies` holds the read-only copies that Open makes of files inside archives, in a temporary folder whose name starts with `sonar-`. Each copy keeps its file name, because that is what tells the editor the file type. No more than about 64 MiB of a file is extracted. PDFs and other files that aren't text are refused.

## Settings

The [Configuration reference](CONFIG.md) describes the file, its keys and what happens when it is damaged. This section is about the code.

- **Loading never raises.** A missing or damaged file means default values, with no patterns at all. A key with the wrong type falls back on its own and leaves the others alone.
- **The file is read when it is needed**: once per search, and at each click on Open. Nothing has to be told about a change.
- **Saving rewrites the whole file**, with Sonar's comments. Keys that Sonar doesn't know are kept. The new text goes to a temporary file, which then replaces the old one in a single step.
- **`KEYS` describes every key once**: its field, section, name, kind and comment. Loading and saving both work from that table.

### Adding a setting

1. Add a field with a default to `Settings` in `config.py`.
2. Add its row to `KEYS`, with the comment to write in the file. A check at import fails if a field has no row.
3. In `settings.py`, add the control with one of the `_add_…` methods, and pass its value on in `_save()`.
4. If it affects searches, carry it in `SearchSpec`, and don't read it from the settings later.
5. Describe it in `CONFIG.md` and in the User Guide.

## The help windows

**Options ▸ Query Syntax** shows `docs/HELP.md`, and **Options ▸ User Guide** shows `docs/USER_GUIDE.md`. `help.py` opens them with windowchrome's `show_markdown()`, passing `shared_look=True`, which adds the frame, scroll bars, buttons and black-on-white page our other apps' help windows have. There is no help text in the Python code. Links between the documents work in that window, so `CONFIG.md` and this guide can be reached from the User Guide.

That makes `docs/` part of the running program:

- **A heading is also a link target.** Renaming one breaks the links to it, including the User Guide's own Contents.
- **Links must stay inside `docs/`.** See [Checks before packing](#checks-before-packing) for why.
- **Run `./tests/run.sh tests/test_help.py` before and after editing anything there.** It checks every relative link and every link to a heading, in every document.
- **Don't change the rendered documents from code**, such as their link colors. Doing that once stopped Qt's layout part of the way through, and whole sections came out blank. `test_the_whole_document_is_laid_out` guards against it, and has to run on the real documents.

`docs/` has to stay beside the `sonarex` package, because `help.DOCS_DIR` finds it that way, both in the checkout and when installed.

## Look and window frames

Most of the look belongs to windowchrome, and is changed there. Its `README.md` explains each part.

- **Every window gets its frame from `apply_frame()`**: the main window, Settings, the help windows and every message box. The folder chooser is the exception. It is the desktop's own, runs in another process, and should stay that way.
- **Message boxes go through `messages.py`.** The static calls, such as `QMessageBox.warning()`, leave nothing to put a frame on, and would also hang the tests.
- **Buttons are made by `action_button()` or `icon_button()`** in `style.py`. One made directly would have the desktop's look. Choose a color by its role, such as `PRIMARY_BUTTON_BG`, and not by its value.
- **Scroll bars** get `apply_scrollbars(…, handle=SCROLLBAR_HANDLE)`.
- **Menus** get `apply_menus(bar)` with no other arguments, so that they follow the desktop's highlight color and the window's font.
- **The title bar is inside the window.** Its height is added to the main window's, and `setContentsMargins()` must not be called on a framed window, only on its layout.
- **Add nothing application-wide for the title bar.** An earlier version colored the system's own title bar, and was removed because it was too fragile.
- **The main window's title is only the app's name.** Search numbers belong in the status bar.
- **`tune_palette()`** lightens the window's background, but only where the theme gives it nearly the same color as the panes.

**No window may be part of a reference cycle.** Connect a window's own signals to methods, not to `lambda: f(self)`. A lambda that holds the window leaves it to Python's cycle collector, which can free it while another window is being painted, and that crashes the process. It has happened in the tests.

## Tests

```bash
./tests/run.sh                       # everything
./tests/run.sh tests/test_nested.py  # one file
./tests/run.sh -k archive -v         # by name
```

The script takes the same arguments as `pytest`. It fetches pytest and pytest-qt itself, through `uv run --with`, so they aren't listed in `pyproject.toml`. Qt runs with its `offscreen` platform, so no display is needed.

These are integration tests, deliberately. They run the real ugrep over real archives, because nearly every bug in this code has been in what ugrep actually does. So a passing run speaks for *this* ugrep on *this* file system. Where behavior can vary, such as file times and exit statuses, a test should set the value and not rely on what it finds.

Read `tests/README.md` before writing a test. It lists the fixtures and what is worth covering for each feature. The most important points:

- **The `dialogs` fixture is always on.** It catches message boxes, which would otherwise wait for ever for a click.
- **Use the `conf` fixture for settings.** It points Sonar at a file of the test's own, away from your real one.
- **`test_rules.py` reads the source code** and fails on buttons made by hand, shells and static message boxes.
- Tests that need `zip` or `pdftotext` are skipped if those aren't installed.

Run the tests before and after any change to `search.py`, `runner.py`, `archive.py`, `reader.py` or `launch.py`. If you touch how help is shown, also run the tests in `../windowchrome/tests/`.

## Static checks

`./lint.sh` runs three things, and should stay clean:

- **ruff**, set up in `ruff.toml`: pycodestyle, pyflakes, bugbear and import order, at 100 columns.
- **pyright** in basic mode over `sonarex/`, set up in `pyrightconfig.json`. `reportOptionalMemberAccess` is off, because PyQt6 declares nearly every getter as possibly returning nothing.
- **`bash -n`** over the shell scripts.

`uv` fetches ruff and pyright on demand. There is no code formatter, so follow the style of the surrounding code.

## Packaging

The Debian package is the only way to install Sonar. To run it from the checkout, use `./start.sh`.

### Building and installing

```bash
packaging/build-deb.sh
sudo apt install --reinstall ./dist/sonarex_0.1.0_all.deb
```

Or run `./build.sh`, which does both: it builds the package, then asks whether to install it (default no). It doesn't ask if its input isn't a terminal.

`--reinstall` matters when installing over an earlier build. A rebuild keeps the version from `pyproject.toml`, and apt skips a `.deb` whose version is already installed ("sonarex is already the newest version") without looking at its contents.

Building needs `dpkg-deb`, which every Debian system has, `/usr/bin/python3` for the checks below, and the `windowchrome` checkout, whose source is copied into the package. `uv` isn't needed.

The package's Maintainer field comes from your `git config user.name` and `user.email`. Without those, or to override them, set it yourself:

```bash
SONAREX_MAINTAINER="Name <email>" packaging/build-deb.sh
```

When installing from inside your home folder, `apt` may end with this notice:

```
N: Download is performed unsandboxed as root as file '.../sonarex_0.1.0_all.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)
```

It's harmless, and the package still installs normally. `apt` usually reads package files as its unprivileged `_apt` user, and Ubuntu home folders are private by default, so `apt` read the file as root instead. To avoid the notice, copy the `.deb` somewhere world-readable first, such as `/tmp`, and install it from there.

Remove the package with `sudo apt remove sonarex`. The settings in `~/.config/sonarex/` are untouched.

### What gets installed

| Path | What it is |
|---|---|
| `/usr/bin/sonarex` | The launcher. |
| `/usr/lib/sonarex/` | The `sonarex` package, a copy of `windowchrome`, and `docs/`. |
| `/usr/share/applications/sonarex.desktop` | The application-menu entry. |
| `/usr/share/icons/hicolor/*/apps/sonarex.png` | The icon, at every size. |
| `/usr/share/doc/sonarex/copyright` | The license. |

The script copies the three folders whole, so a new module or document is included without a change to the script. This guide is shipped too.

The launcher runs `/usr/bin/python3 -I`, so that neither `PYTHONPATH` nor packages a user installed with pip can replace the distribution's PyQt6. The desktop entry names no folder, because one entry serves every user on the machine. Started from there, Sonar opens on the current working directory.

### Dependencies

The package installs on any Debian-based distribution whose repositories carry the packages it requires. PyQt6 and PyYAML aren't bundled.

| Package | Kind | Why |
|---|---|---|
| `python3` (3.11 or newer), `python3-pyqt6`, `python3-yaml` | Required | Python and the libraries the app uses |
| `python3-pyqt6.qtpdf` | Required | The PDF preview. Without it every PDF would show as a binary file, with no error. |
| `ugrep` | Required | Sonar can't search without it |
| `poppler-utils` | Recommended | Searching inside PDFs |
| `xdg-utils` | Recommended | Opening PDFs and folders |
| `qt6-wayland` | Recommended | Qt on Wayland desktops |

### Checks before packing

A file that was left out would install cleanly and fail at the first start, so the script checks the copied files with the launcher's own Python before it packs them:

- every import between modules resolves to a file that was copied;
- every relative link and picture in `docs/` leads to a file in the package, and the two help documents are there;
- the modules import (only the ones without Qt if the build machine's `python3` has no PyQt6).

If a check fails, no package is made.

Because of the link check, **a markdown link in `docs/` must not point outside that folder.** `docs/` is copied into the package, but files such as `README.md`, `AGENTS.md` and `tests/README.md` are not, so a relative link to one would lead nowhere in the installed help, and stops the build. Name them in backticks as plain text, as this guide does. The tests don't catch this, because in the checkout those files exist.

### Icons

The icons are checked in at every size. If `packaging/icons/source.jpeg` changes, regenerate them:

```bash
uv run --with pillow packaging/icons/make-icons.py
```

`sonarex.desktop` and `setDesktopFileName("sonarex")` in `__main__.py` belong together. Renaming either one breaks the icon in the dock.

## Rules for changes

- **Add no dependency without agreement.** The Python set is PyQt6, PyYAML and windowchrome. A new one also needs a Debian package, and an entry in `Depends:` in `packaging/build-deb.sh`.
- **Never use a shell.** ugrep, `find` and the Open command all run as lists of arguments. The Open command comes from a text field, so a shell would make it an injection.
- **Read the settings only at the start of a search**, and take everything after that from the `SearchSpec`. The Open command is the one exception.
- **Keep Qt out of the modules that don't have it.**
- **Update the User Guide** when something changes for users, since the app shows it, and `CONFIG.md` when a setting changes.
- **Connect code to documentation** with comments that name the markdown file in parentheses, such as `# See: (docs/DEVELOPER_GUIDE.md#archives)`.
- **Run `./tests/run.sh` and `./lint.sh`** before calling a change finished.
