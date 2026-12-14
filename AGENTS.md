# Savior

Savior is a Playnite fullscreen theme (WPF XAML). It is derived from a theme by Ryan Guest. Playnite runs on Windows, so the theme cannot be run on macOS.

## Versioning

The `Version` field in `theme.yaml` is the theme version. Every push to `main` triggers `.github/workflows/build.yml`. The workflow packages the theme as `Savior_<version>.pthm`. If the tag `v<version>` does not exist yet, it creates a GitHub release with that tag.

GitHub Actions never changes the version. Before you push a change to the theme files, increment `Version` in `theme.yaml` in the same push, with semantic versioning:

- patch (1.0.0 → 1.0.1): fixes, cleanup, refactoring with no visible change;
- minor (1.0.0 → 1.1.0): new features or visible changes;
- major (1.0.0 → 2.0.0): changes that need a newer Playnite, a new required plugin, or that remove a feature.

Do not increment the version for a push that changes only repository files (`.github/`, `AGENTS.md`, `.gitignore`, `.gitattributes`): no theme content changes, so no release is needed.

## Packaging

A Playnite theme package is a zip file with the `.pthm` extension, with `theme.yaml` at its root. The `.pext` extension is for Playnite extensions (plugins), not themes. The package excludes hidden files and `AGENTS.md`, `CLAUDE.md` and `README.md`.

## Resource keys

Playnite loads its default fullscreen theme before this one. Keep every key that the default `Constants.xaml` defines, even when this theme does not reference it: Playnite can read these keys itself.

## Fonts

The theme ships Lato 2.0 (Regular, Semibold, Bold) in `Fonts/`, under the SIL Open Font License (`Fonts/OFL.txt`). Google Fonts' Lato 1 has no Semibold weight: keep Lato 2.0 from latofonts.com.

Inside a `ControlTemplate` or `DataTemplate`, reference the font with `FontFamily="{ThemeFileBinding Source=Lato, PathFormat='Fonts/#Lato', FallbackValue=Lato}"`. Do not use `FontFamily="Lato"`: it works only when Lato is installed on the PC.

Use `ThemeFile` and `ThemeFileBinding` only inside a template:

- In a `Setter` value, Playnite returns the markup extension object itself, and Playnite crashes at startup (1.0.2).
- On an element outside a template, for example a resource, Playnite applies the binding and then returns the `BindingExpression`, so WPF applies it twice and fails with "NonShareable ... has already been used". Playnite then rejects the theme and loads the default theme (1.0.3).

In a `Setter`, use a standard WPF binding on the theme folder: `Value="{Binding DirectoryPath, Source={x:Static playnite:ThemeManager.CurrentTheme}, Converter={StaticResource LatoFontPathConverter}, FallbackValue=Lato}"`. `LatoFontPathConverter` is a `pconv:GenericTypeConverter` (`xmlns:pconv="clr-namespace:Playnite.Converters;assembly=Playnite"`) that formats the path as `{0}\Fonts\#Lato` and converts it only if that file exists. Define it in each XAML file that needs it: Playnite first loads each theme file alone to validate it, so a `StaticResource` cannot reach a key defined only in another theme file.

How the path works: `ThemeFileBinding` builds the absolute path `<theme folder>\Fonts\#Lato` and converts it to a `FontFamily` only if a file exists at that exact path. The empty file `Fonts/#Lato` makes that check pass. WPF then reads the path as "the Lato family in the `Fonts` folder". Do not delete `Fonts/#Lato`.

`HtmlTextView.HtmlFontFamily` takes an HTML font name, not a file, so it keeps `Lato`.

## Playnite paths

To build a path to Playnite user data, use `{x:Static playnite:PlaynitePaths.ConfigRootPath}` (`xmlns:playnite="clr-namespace:Playnite;assembly=Playnite"`). Never hardcode a user folder.
