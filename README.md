# My Favorite Vencord Plugins

This repository contains my personal Vencord configuration in [`plugins.json`](./plugins.json).

The file is an exported snapshot of my Vencord settings: enabled plugins, plugin options, theme options, and general settings. The Quick CSS section is currently empty.

## What's Configured?

The configuration includes, among others:

- **Messages and chat**
  - `BetterGifAltText`
  - `BetterGifPicker`
  - `GifPaste`
  - `ImageFilename`
  - `ImageZoom`
  - `MessageClickActions`
  - `MessageLogger`
  - `VoiceMessages`
- **Discord appearance and tools**
  - `ClientTheme`
  - `ColorSighted`
  - `FixSpotifyEmbeds`
  - `ReadAllNotificationsButton`
  - `ValidUser`
  - `VencordToolbox` is disabled in this configuration
- **Profiles and reactions**
  - `FakeProfileThemes`
  - `petpet`
  - `SecretRingToneEnabler`
- **Spotify**
  - `SpotifyControls`
  - `SpotifyCrack`
  - `SpotifyShareCommands`
- **Other**
  - `FakeNitro`
  - `NoProfileThemes`
  - `NoTrack`
  - `NoDevtoolsWarning`

The complete list, including every disabled plugin and plugin setting, is available in [`plugins.json`](./plugins.json).

## Installation

Vencord must already be installed. See the official installation guide:  
<https://vencord.dev/download/>

### Option 1: Use the Configuration Directory

1. Close Discord completely.
2. Back up your existing Vencord configuration.
3. Download [`plugins.json`](https://raw.githubusercontent.com/codevictorini/my-favorite-vencord-plugins/main/plugins.json).
4. Rename the file to `settings.json` and place it in the Vencord configuration directory:

| Platform | Location |
| --- | --- |
| Windows | `%appdata%\Vencord\settings\settings.json` |
| macOS | `~/Library/Application Support/Vencord/settings/settings.json` |
| Linux | `~/.config/Vencord/settings/settings.json` |

5. Start Discord again.

> **Warning:** This file replaces your complete Vencord settings file. Always back up your existing `settings.json`.

### Option 2: Restore Your Own Settings

Use Vencord's export/import feature from Discord settings if you prefer to restore a complete backup. After restoring, verify that all required plugins are still enabled and available.

## Updating Plugins

The names in this file correspond to the built-in plugins offered by the Vencord version for which the configuration was created.

After updating Vencord:

1. Open **Discord Settings > Vencord > Plugins**.
2. Verify that all desired plugins are still available.
3. Enable any missing plugins or settings manually.

Older or removed plugins may disappear after an update. Existing plugin settings may also change in newer Vencord versions.

## Support and Contributing

Found a problem or have a suggestion?

- Open an [issue](https://github.com/codevictorini/my-favorite-vencord-plugins/issues).
- Or submit a [pull request](https://github.com/codevictorini/my-favorite-vencord-plugins/pulls) with an updated configuration.

Because this file contains personal preferences, a change is more likely to be useful as a suggestion than as a replacement for everyone else's configuration.

## Disclaimer

Vencord and Discord are external projects. Modifying Discord clients may conflict with Discord's Terms of Service. Use this configuration at your own risk.

This repository does not modify or add third-party plugins. The file only contains settings for plugins supplied by your Vencord installation.
