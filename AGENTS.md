# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers what the tool does, its options and
how to publish it; this file covers how the code is put together and the rules that keep it working.

## What this is

A desktop tool for Microsoft SQL Server, in C# on .NET 9 and Avalonia 11.3 (MVVM with CommunityToolkit.Mvvm).
It lists a database's tables, views and stored procedures in a tree, and generates a "drop and recreate" T-SQL
script for the ones you tick, optionally with `INSERT` statements for table data. It runs on Windows, macOS and
Linux.

## Commands

```bash
dotnet build SqlScripter.sln -warnaserror
dotnet test SqlScripter.sln                  # tests/SqlScripter.Tests: the Linux desktop entry
dotnet run                                   # needs a reachable SQL Server to do anything useful
./publish-all.sh [outRoot] ["rid,rid"]       # self-contained single-file builds into publish/<rid>/
```

`publish-all.ps1` does the same on Windows. CI (`.github/workflows/build.yml`) builds, tests and publishes all six
runtimes on every push, refreshes the `latest` pre-release from `main`, and makes a release for each `v*` tag.

## Layout

- `SqlScripter.csproj`: the app (`net9.0`, nullable on, compiled bindings by default). It lists six
  runtime identifiers: win, osx and linux, each x64 and arm64.
- `Program.cs`: `--version`/`-v` prints `SqlScripter <version>` (from `<Version>` in the `.csproj`) and exits;
  `install-desktop`/`uninstall-desktop` (Linux) go to `Desktop/DesktopEntry.cs`. Neither opens a window.
- `tests/SqlScripter.Tests`: xunit; compiles `Desktop/DesktopEntry.cs` in directly (no Avalonia). The app's
  `.csproj` excludes `tests/**` from its own globbing.
- `Services/DatabaseService.cs`: tests a connection and lists user objects of type `U`, `V` and `P` from
  `sys.objects`.
- `Services/SqlScriptGenerator.cs`: builds the script.
  - Views and procedures replay their stored module text after an optional `OBJECT_ID` drop guard; encrypted
    modules get a comment instead.
  - Tables are rebuilt from the catalog: columns (types, identity, computed, defaults, collation), key, foreign
    key and check constraints, and indexes, then optional data as `INSERT`s.
- `Services/ScriptOptions.cs`: the switches (drop checks, table data, `MaxDataRows`, where 0 means all rows).
- `Models/DbObjectInfo.cs`: schema, name and type of one object.
- `ViewModels/MainWindowViewModel.cs`: connect, generate, filter (contains or does-not-contain on
  `schema.name`), select all and none. Ticks are kept in `_selectedKeys`, so they survive filter changes.
- `ViewModels/DbObjectNode.cs`: one tree node; ticking a category ticks its children.
- `Views/MainWindow.axaml(.cs)`: the window, with the `SyntaxColorizer` editor set to `MsSql`; the code-behind
  handles copying and saving the output.
- `tools/gen_usage_doc.py` and `make-usage-doc.sh`: rebuild `USAGEDOCUMENT_ForSQLSCRIPTER.DOCX` from screenshots,
  using python-docx in a local `.docvenv`.

## Rules that keep it working

- **Avalonia stays on 11.3.x.** `SyntaxColorizer` 1.0.2 is built against Avalonia 11; moving to Avalonia 12
  breaks it.
- **`InvariantGlobalization` must stay false.** `Microsoft.Data.SqlClient` throws in invariant mode.
- **Generate from the catalog, not from guesses.** All table scripting reads `sys.*` views over the one open
  `SqlConnection`; quote names in brackets, as `DbObjectInfo.FullName` does.
- **Keep connection strings out of the repo.** The tool passes whatever is typed straight to SqlClient and stores
  nothing.
- **The screenshot harness is missing.** `screenshots.sh` and `make-usage-doc.sh` run `tools/Screenshots`, and
  the `.csproj` excludes `tools/**` for it, but that project is not in the repository. Those scripts fail until
  it is added back.
- **The icon** is drawn in `Assets/AppIcon.svg` (and `Assets/AppIcon-small.svg`, on a pixel grid for 16 to 24
  px). `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and every window's
  `Icon`), `AppIcon.png` (embedded, for `install-desktop`) and `AppIcon.icns`; commit what it writes. A new window
  needs `Icon="/Assets/AppIcon.ico"`. On macOS CI (a `macos-15` runner; the rest on Linux) puts the program in
  `SqlScripter.app` with `AppIcon.icns` and `packaging/macos/Info.plist`, then `codesign --force --sign -` seals
  the bundle ad hoc and `codesign --verify --deep --strict` checks it; the arm64 build must start there
  (`--version`). There's no developer ID, so users click **Open Anyway** in System Settings › Privacy & Security
  (fallback `xattr -dr com.apple.quarantine SqlScripter.app`); keep that in the README and
  `packaging/release-install.md`. On Linux the desktop entry's `StartupWMClass` is the assembly name,
  `SqlScripter`.
- **One self-extracting file.** Publish with `PublishSingleFile`, self-contained,
  `IncludeNativeLibrariesForSelfExtract` and `IncludeAllContentForSelfExtract` (the SDK warns about the second;
  keep it). That makes `AppContext.BaseDirectory` the temporary unpack folder, so never read user files from
  there. CI checks with `tools/check_single_file.py` (on Windows, SqlClient's SNI DLL must be packed inside).

## Making a change

- Check generated scripts against a scratch database: run the output and confirm the objects come back the same.
- Update `README.md` when options or the UI change.
