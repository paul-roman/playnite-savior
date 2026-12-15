# Savior

Savior is a fullscreen theme for [Playnite](https://playnite.link). It shows each game's background art, logo and micro trailer, and adds details such as HowLongToBeat times and SuccessStory achievements.

## Credits

Savior is based on a theme by **Ryan Guest**. The original theme is no longer available online. Paul Roman adapted and maintains this version.

## Installation

1. Download the latest `Savior_<version>.pthm` file from the [Releases](https://github.com/paul-roman/playnite-savior/releases) page.
2. Open the file. Playnite asks to install the theme.
3. In the Playnite settings, select **Savior** as the fullscreen theme.

## Requirements

The theme uses the [Lato](https://www.latofonts.com) font. Install Lato on Windows, with its Semibold weight (Lato 2.0), or Windows shows another font.

## Recommended extensions

The theme works without these extensions, but some parts stay empty:

| Extension | Used for |
| --- | --- |
| [Extra Metadata Loader](https://github.com/darklinkpower/PlayniteExtensionsCollection) | Game logos, trailers and micro trailers |
| [HowLongToBeat](https://github.com/Lacro59/playnite-howlongtobeat-plugin) | Completion times in the game details |
| [SuccessStory](https://github.com/Lacro59/playnite-successstory-plugin) | Achievements in the game details |

## Releases

Each push to `main` builds the theme package. When the `Version` field in `theme.yaml` has no release yet, the build publishes a new GitHub release. Increment `Version` before you push a change to the theme files.

Each push to a `release/<name>` branch builds a beta, published as the pre-release `v<version>-<name>`.

## License

The theme is released under the [MIT License](LICENSE).
