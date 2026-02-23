Basic usage of `theo` comes down to the following commands:

`theo install <gog-game-id>` - will install current OS version of a game when available or Windows-version. Specific operating system can be specified with `-os {OperatingSystem}`, where {OperatingSystem} is macOS, Linux or Windows. Language code can be specified with `-lang-code {LanguageCode}` where {LanguageCode} is one of supported language codes for a game, e.g `ja` ([see full list](https://github.com/arelate/southern_light/blob/main/gog_integration/languages.go)). If language code is not specified - `en` will be used by default.

`theo run <gog-game-id>` - will run installed version of a game. There's no need to specify operating system if different from the current OS. If multiple operating system versions are installed the desired one can be specified with `-os {OperatingSystem}`, where {OperatingSystem} is macOS, Linux or Windows.

`theo uninstall <gog-game-id> -force` - will uninstall a game. There's no need to specify operating system if different from the current OS. If multiple operating system versions are installed the desired one can be specified with `-os {OperatingSystem}`, where {OperatingSystem} is macOS, Linux or Windows.

More helpful commands:

`theo list -installed` - will print all currently installed games

`theo reveal -installed <gog-game-id>` - will open the directory containing game installation

