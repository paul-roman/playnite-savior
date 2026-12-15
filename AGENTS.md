# Savior

Savior is a Playnite fullscreen theme (WPF XAML). It is derived from a theme by Ryan Guest. Playnite runs on Windows, so the theme cannot be run on macOS.

## Versioning

The `Version` field in `theme.yaml` is the theme version. Every push to `main` triggers `.github/workflows/build.yml`. The workflow packages the theme as `Savior_<version>.pthm`. If the tag `v<version>` does not exist yet, it creates a GitHub release with that tag.

GitHub Actions never changes the version. Before you push a change to the theme files, increment `Version` in `theme.yaml` in the same push, with semantic versioning:

- patch (1.0.0 → 1.0.1): fixes, cleanup, refactoring with no visible change;
- minor (1.0.0 → 1.1.0): new features or visible changes;
- major (1.0.0 → 2.0.0): changes that need a newer Playnite, a new required plugin, or that remove a feature.

Do not increment the version for a push that changes only repository files (`.github/`, `AGENTS.md`, `.gitignore`, `.gitattributes`): no theme content changes, so no release is needed.

### Betas

A push to a branch `release/<name>` builds a beta: `Savior_<version>-<name>.pthm`, published as the GitHub pre-release `v<version>-<name>`. Each later push to the branch replaces the package and moves the tag. Increment `Version` on the branch to the version the change would get on `main`. To ship a beta, merge its branch into `main`: the build then creates the release `v<version>`.

## Packaging

A Playnite theme package is a zip file with the `.pthm` extension, with `theme.yaml` at its root. The `.pext` extension is for Playnite extensions (plugins), not themes. The package excludes hidden files and `AGENTS.md`, `CLAUDE.md` and `README.md`.

## Resource keys

Playnite loads its default fullscreen theme before this one. Keep every key that the default `Constants.xaml` defines, even when this theme does not reference it: Playnite can read these keys itself.

## Fonts

Every text uses `FontFamily="{DynamicResource SaviorFontFamily}"`. `Constants.xaml` defines this resource: `Segoe UI Variable Text`, which comes with Windows 11, with `Segoe UI` as the fallback. To change the font, change only this resource. Icons use `Segoe MDL2 Assets`.

The theme used Lato until 1.3.3. Bundling Lato in the theme was tried in 1.0.2 to 1.0.4 and abandoned: it caused a startup crash, then a theme load error, then odd behavior. Do not bundle fonts again unless the user asks.

Use `ThemeFile` and `ThemeFileBinding` only inside a `ControlTemplate` or `DataTemplate`. In a `Setter` value, Playnite returns the markup extension object itself and crashes at startup. On an element outside a template, WPF applies the binding twice and Playnite rejects the theme ("NonShareable ... has already been used").

## Playnite paths

To build a path to Playnite user data, use `{x:Static playnite:PlaynitePaths.ConfigRootPath}` (`xmlns:playnite="clr-namespace:Playnite;assembly=Playnite"`). Never hardcode a user folder.

## Localization

Playnite loads `Localization/en_US.xaml` from the theme, then the file of its current language (for example `fr_FR.xaml`). It does not load these files as theme files.

The game details page translates genre names with `LOCSaviorGenre*` keys. To translate a new genre, add its key to every file in `Localization/` and add a `DataTrigger` on its exact name in the genre template of `Views/GameDetails.xaml`. A genre without a trigger keeps its name.
