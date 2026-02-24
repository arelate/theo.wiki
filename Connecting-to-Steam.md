## tl;dr;

- [Connect to vangogh](https://github.com/arelate/theo/wiki/Connecting-to-vangogh) 
- Setup SteamCMD: `theo setup-steamcmd`
- Connect to Steam: `theo connect -steam -username {SteamUsername}`
- (Optionally) [Setup WINE](https://github.com/arelate/theo/wiki/Setting-up-WINE) if you're planning to run Windows versions on macOS, Linux

## Pre-requisites

- Make sure [theo is connected to vangogh](https://github.com/arelate/theo/wiki/Connecting-to-vangogh). Steam operations are enabled by [Valve's official Steam CLI client: SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD). vangogh downloads and serves SteamCMD binaries for various operating systems, so theo requires a valid vangogh session established (and user permissions enabling downloads) to be able to download and setup SteamCMD for the current operating system.
- Make sure SteamCMD is set up by running `theo setup-steamcmd` once. SteamCMD updates itself, so after unpacking the binaries you should be good to go!

## Connecting to Steam

Run `theo connect -steam -username {SteamUsername}` to go through SteamCMD authorization flow. 

SteamCMD will request a password for a provided {SteamUsername}. If this user has [Steam Guard](https://help.steampowered.com/en/faqs/view/06B0-26E6-2CF8-254C) setup - SteamCMD will wait for confirmation on a mobile device.

Important: theo doesn't see or store Steam password or cached credentials. This is managed by SteamCMD. What that means is that `password` parameter is not used, nor stored. You will need to provide it every time SteamCMD asks for it. SteamCMD has its own logic for caching credentials and may ask to re-authenticate. It's recommended to run `theo connect -steam` (you can omit username if you've run `connect -steam` before with username at least once) before installing new Steam games.

## Resetting connection

Run `theo connect -steam -reset` to log out of Steam (SteamCMD `logout` command) and remove cached {SteamUsername}. 