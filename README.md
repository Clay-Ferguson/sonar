# Sonar

![Python](https://img.shields.io/badge/python-3.11+-blue.svg) ![Platform](https://img.shields.io/badge/platform-linux-lightgrey.svg) ![License](https://img.shields.io/badge/license-MIT-green.svg)

A desktop search app for Linux. Type a query, and Sonar lists every file under a folder whose *contents* match. Click a result to read the file right there in the window, with every match highlighted.

It can also search by *name*: set the dropdown to **Filenames**, and it lists every file and folder whose name matches.

Sonar is fast enough to search a whole source tree in seconds, and results appear as they are found. The searching itself is done by [ugrep](https://github.com/Genivia/ugrep), and Sonar is the window around it.

## Sonar App Window
![The Sonar window: matching files on the left, the selected file on the right with its matches highlighted](docs/img/application.png)

## Settings Dialog
![The Settings dialog](docs/img/settings-dialog.png)

## Features

- **Google-style queries:** `cat dog`, `cat OR dog`, `"exact phrase"`, `cat -dog`. Words can be anywhere in a file, and upper and lower case don't matter. Regular expressions work too.
- **Every match highlighted** in the preview, with Prev and Next buttons and a counter.
- **PDFs** are shown in the window and searched in place.
- **Search by name** for files and folders, including empty ones.
- **Search inside archives** (`.zip`, `.tar.gz`, `.7z`, `.gz` and more), up to three levels deep. Off by default.
- **Near matches,** so that `color` also finds `colour`. Off by default.
- **Choose what is searched,** with patterns for files to include and folders to skip. Folders such as `node_modules` and `.git` are skipped from the start.
- **Open in your editor:** the **Open** button hands the file to the program of your choice, and the button beside it shows the file's folder.
- **Newest first:** when a search finishes, the most recently changed files are at the top.
- **Built-in help,** under the **Options** menu.

Sonar never changes the files it searches.

## Installing

Sonar installs as a package on Ubuntu and other Debian-based distributions. If you have the `.deb` file, run this in the folder that holds it:

```bash
sudo apt install ./sonarex_0.1.0_all.deb
```

`apt` installs everything Sonar needs along with it, including `ugrep`. To search the text inside PDFs, Sonar also uses `poppler-utils`. `apt` normally adds that too, and if it is missing you can install it with `sudo apt install poppler-utils`.

To build the package from this project instead, first put a copy of [windowchrome](https://github.com/Clay-Ferguson/windowchrome) in a folder beside this one. From this project's folder:

```bash
git clone https://github.com/Clay-Ferguson/windowchrome.git ../windowchrome
```

Then run the following, which builds the package and offers to install it:

```bash
./build.sh
```

If `apt` ends with a notice that the download was "performed unsandboxed as root", you can ignore it. For other problems with the build, see [Packaging](docs/DEVELOPER_GUIDE.md#packaging) in the Developer Guide.

To remove Sonar, run `sudo apt remove sonarex`. Your settings are untouched.

## Using Sonar

Open "Sonar" from your application launcher, or start it from a terminal, where you can also name the folder to search:

```bash
sonarex /path/to/folder
```

1. Set the **Folder** to search. Everything under it is included.
2. Type a query and press **Enter**. Nothing is searched before that.
3. Click a result, or move through the list with the arrow keys, to see each file.
4. Press **Open** to open the file in your editor. That is VS Code unless you choose another program in **Options ▸ Settings**.

## Learning more

- **[User Guide](docs/USER_GUIDE.md):** everything in the window, the query language, PDFs, archives, the settings, keyboard shortcuts and troubleshooting. Start here.
- **[Configuration reference](docs/CONFIG.md):** the settings file behind the Settings dialog, key by key.
- **[Developer Guide](docs/DEVELOPER_GUIDE.md):** running from source, how the code works, testing and packaging.

The app shows the User Guide too, under **Options ▸ User Guide**, and a short summary of the query language under **Options ▸ Query Syntax**.

## License

MIT. See [LICENSE.md](LICENSE.md).

## Architecture

Sonar is a native Linux desktop application written in **Python**, with a user interface built from **PyQt6** (Qt 6) widgets. It isn't a web or Electron app, and it has no server, no database and no search index.

| Part | Technology |
|---|---|
| Language | Python 3.11 or newer |
| User interface | PyQt6 widgets, with [windowchrome](https://github.com/Clay-Ferguson/windowchrome), a small shared library for window frames, styling and help windows |
| Searching contents | The `ugrep` program |
| Searching names | The GNU `find` program |
| PDFs | Qt's own PDF viewer for display, and `pdftotext` for searching |
| Settings | One YAML file, read with PyYAML |
| Development tools | `uv` for the environment, `pytest` for tests, `ruff` and `pyright` for static checks |
| Packaging | A Debian package that uses the distribution's own Python and PyQt6 |

It runs as one process with one main window. Each search starts `ugrep` or `find` as a child process, and the window adds results to the list as they arrive. When you select a text file, `ugrep` runs once more on that file to find the exact places to highlight. The code that builds those commands, reads files and handles settings doesn't depend on Qt, so it is separate from the window and can be tested without a display.

The [Developer Guide](docs/DEVELOPER_GUIDE.md) covers the rest: setting up, the code layout, the main flows, testing and packaging.
