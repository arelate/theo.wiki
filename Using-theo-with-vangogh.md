## tl;dr;

- `theo install {GOG-Id}`
- `theo run {GOG-Id}`

## Key theo commands for vangogh

`theo install {GOG-Id}` - will install current OS version of a game when available or Windows-version. Specific operating system can be specified with `-os {OperatingSystem}`, where {OperatingSystem} is macOS, Linux or Windows. Language code can be specified with `-lang-code {LanguageCode}` where {LanguageCode} is one of supported language codes for a game, e.g `ja` ([see full list](https://github.com/arelate/southern_light/blob/main/gog_integration/languages.go)). If language code is not specified - `en` will be used by default.

`theo run {GOG-Id}` - will run installed version of a game. If multiple operating system or language versions are installed the desired one can be specified with `-os {OperatingSystem}` or `-lang-code {LanguageCode}, where {OperatingSystem} is macOS, Linux or Windows and {LanguageCode} is [one of the supported values](https://github.com/arelate/southern_light/blob/main/gog_integration/languages.go).

`theo uninstall {GOG-Id} -force` - will uninstall a game. See the note above for multiple operating systems and language codes.

## Other commands

`theo list -installed` - will print all currently installed games

`theo reveal -installed <gog-game-id>` - will open the directory containing game installation

