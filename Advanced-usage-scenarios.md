## Using specific operating system verion

theo allows you to specify operating system version to use (Windows, macOS, Linux):

- `theo install {GOG-Id} -os Windows` - will force installing Windows version on macOS, Linux, even if native version is available (e.g. when it's a better version)

- `theo run {GOG-Id} -os Windows` - will run Windows version of a game (if it's installed). Note: specifying operating system is only required if more than one OS version is installed (e.g. both macOS and Windows versions). If you only have one version installed (doesn't matter which one) - you can `theo run {GOG-Id}` and theo will pick up the installed version automatically. 

You need to specify operating system for every command (e.g. `run`, `uninstall`, `reveal-installed`) when several language versions are installed. With this functionality you can have multiple versions of the same game for different operating systems installed at the same time or force a specific version when desired.

## Using specific language version

Similarly to operating system, theo allows you to specify [language code](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) with a `lang-code` parameter, for example:

- `theo install {GOG-Id} -lang-code ja`

- `theo run {GOG-Id} -lang-code ja`

Note: similarly to different operating system versions, you only need to specify language code when multiple versions are installed. If only one is installed (doesn't matter which one), theo will use the installed one for all operations (e.g. `run`, `uninstall`).

## Prefix operations

### Installing Microsoft Visual Studio C++ Redistributable

During [WINE setup](https://github.com/arelate/theo/wiki/Setting-up-WINE) theo fetches [Microsoft Visual C++ Redistributable latest supported downloads](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). You can install them in a game prefix with `theo prefix -install-wine-binary vcredistx64` (for 64-bit version, or `vcredistx86` for 32-bit version).

### Retina mode for Windows versions on macOS

theo provides prefix mod retina command to set Retina mode. See more information [here](https://gitlab.winehq.org/wine/wine/-/wikis/Commands/winecfg#screen-resolution-dpi-setting): theo prefix mod retina {Game-Id}, where {Game-Id} is {GOG-Id} or {Steam-AppId}.

To revert this change (disable Retina mode) use the command with a revert flag, e.g.: theo prefix mod retina {Game-Id} -revert.