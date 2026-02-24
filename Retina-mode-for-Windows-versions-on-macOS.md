theo provides `prefix mod retina` command to set Retina mode. See more information [here](https://gitlab.winehq.org/wine/wine/-/wikis/Commands/winecfg#screen-resolution-dpi-setting): `theo prefix mod retina {Game-Id}`, where {Game-Id} is {GOG-Id} or {Steam-AppId}.

To revert this change (disable Retina mode) use the command with a `revert` flag, e.g.: `theo prefix mod retina {Game-Id} -revert`.