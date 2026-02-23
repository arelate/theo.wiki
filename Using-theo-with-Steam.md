## tl;dr;

- Using theo with Steam is very similar to [using theo with vangogh](https://github.com/arelate/theo/wiki/Using-theo-with-vangogh)
- The key difference - install games with `-steam` parameter: `theo install {Steam-AppId} -steam`, where `{Steam-AppId}` is a Steam game identifier, e.g. `theo install 1145360 -steam` for [Hades](https://store.steampowered.com/app/1145360/Hades/), generally you can extract it from Steam game URL: https://store.steampowered.com/app/{Steam-AppId}
- After that the regular theo commands work, e.g. `theo run {Steam-AppId}`, `theo uninstall {Steam-AppId} -force`