<div align="center">

<p>
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Aniki.png?raw=true" alt="Aniki ReMake logo" width="6%" />
</p>

# **ANIKI REMAKE — BEGINNER GUIDE**

### Get Aniki ReMake installed, configured, and ready to use

[Advanced Guide](Advanced-Guide) · [Troubleshooting & FAQ](Troubleshooting-and-FAQ) · [Support](#support)

</div>

---

## About this guide

This guide is intended for users who are new to **Playnite** or **Aniki ReMake**.

It covers only the essential steps required to:

- complete the essential Playnite setup and import your games;
- install the theme and its main dependencies;
- select Aniki ReMake in Fullscreen mode;
- configure the basic appearance;
- prepare covers, backgrounds, logos, and trailers;
- enable the most useful optional integrations;
- solve the most common first-launch problems.

Advanced customization, custom assets, splash screens, the in-game overlay, caches, RSS feeds, and detailed plugin settings are covered in the [Advanced Guide](Advanced-Guide).

---

# 1. Before You Start

## What is Playnite?

[Playnite](https://playnite.link/) is a free game library manager that can combine games from Steam, Epic Games, GOG, Xbox, emulators, and many other sources into one library.

Playnite has two separate interfaces:

- **Desktop mode** is used to import and manage games, install add-ons, edit metadata, and configure plugins.
- **Fullscreen mode** is designed for a TV, controller, or console-style experience.

Playnite brings your libraries together, but it does not normally replace Steam, Epic Games, GOG, the Xbox app, or other store clients. Depending on the library integration, the original client may still be required to install, update, or launch a game.

**Aniki ReMake is a Fullscreen theme.** Most installation and library-management steps must first be completed from Desktop mode.

## Requirements

Before installing Aniki ReMake, make sure you have:

- the latest stable version of [Playnite](https://playnite.link/);
- Windows 10 or Windows 11;
- at least one store account to connect, or a game you can add manually;
- the latest available versions of Aniki ReMake and Aniki Helper.

> [!IMPORTANT]
> Always keep Playnite, Aniki ReMake, and Aniki Helper up to date. An outdated Playnite installation may prevent the newest Aniki Helper version from appearing in the Add-ons menu.


---

# 2. Configure Playnite First

If you have already imported your games and configured Playnite, you can continue directly to [Install Aniki ReMake](#3-install-aniki-remake).

## Complete the first-time setup

The first time Playnite starts, it displays a configuration wizard.

1. Select the library integrations you use, such as Steam, Epic Games, GOG, Xbox, EA, Ubisoft Connect, or others.
2. Continue through the configuration page for each selected integration.
3. Sign in when the integration requests authentication.
4. Choose whether the integration should import installed games only or also games that are not currently installed.
5. Finish the wizard and allow Playnite to complete the initial library and metadata import.

Authentication and available import options differ between integrations. If a library is empty after setup, verify that you signed in to the correct account and that importing uninstalled games is enabled when the integration provides that option.

> [!IMPORTANT]
> Do not close Playnite while the first library and metadata import is still running. Interrupting it can leave some games without covers, backgrounds, descriptions, or other information.

## Add or reconfigure a library later

You can install another library integration at any time:

1. Open Playnite in **Desktop mode**.
2. Press **F9**, or open **Main menu → Add-ons**.
3. Go to **Browse → Libraries**.
4. Install the integration you need.
5. Click **Save** and restart Playnite.
6. Return to **F9 → Extension settings → Libraries**.
7. Select the new integration, configure its import options, and sign in if required.
8. Open **Main menu → Update Game Library**, or press **F5**, to import the games.

## Recommended basic settings

Open **Main menu → Settings** in Desktop mode and review the following options.

### General

- Set **Import playtime of games in library** to **Always** if you want supported library integrations to keep your store playtime synchronized during library updates.
- Enable **Start in Fullscreen mode** if this PC is mainly used as a living-room console. Leave it disabled while you are still configuring your library and add-ons.
- **Auto Close Clients** is optional. It can close supported store clients after a game ends, but behavior depends on the library integration.

### Performance

In **Settings → Advanced → Performance**:

- keep **Hardware acceleration** enabled;
- enable **Asynchronous image loading**, especially for a large library or high-resolution artwork.

These settings generally provide the smoothest Fullscreen navigation.

### Backups

Open the **Backup** section and enable automatic backups. A weekly backup is a sensible starting point for most users.

Playnite backups can preserve your settings, library database, game artwork, installed extensions, themes, and extension data, depending on the selected backup options.

## Check controller support

Controller navigation is available in Fullscreen mode.

1. Press **F11** to open Fullscreen mode.
2. Open the menu with the **Back / Select** button.
3. Go to **Settings → Input**.
4. Make sure controller support is enabled and that your controller has not been disabled in the device list.

If the controller works in games but not in Playnite, first test another USB port or connection mode, then check the official Playnite controller troubleshooting documentation.

## Understand playtime tracking

For Playnite to track a gaming session correctly, launch the game **from Playnite**.

Starting a game directly from its executable or original launcher is normally not detected by Playnite. This can also prevent features that depend on game start and stop events from working correctly.

You can still create a desktop shortcut from Playnite if you want to start a game without first opening the library interface. The shortcut will route the launch through Playnite so the session can be tracked.

## Add a game manually

For games that are not provided by a library integration, use one of these methods in Desktop mode:

- drag a game executable or shortcut onto the Playnite window;
- open **Main menu → Add Game → Scan Automatically** to scan a folder;
- open **Main menu → Add Game → Manually** to create an entry yourself.

A manually created game needs a valid **Play Action** before Playnite can launch it. Dragging an executable or shortcut into Playnite usually fills the essential launch information automatically.

Emulated games require emulator profiles and scan settings. They are outside the scope of this beginner guide; see the [official Playnite emulation guide](https://api.playnite.link/docs/manual/features/emulationSupport/addingEmulatedGames.html) when needed.

## Useful Desktop mode shortcuts

| Shortcut | Action |
|---|---|
| **F5** | Update the game library and retrieve fresh data from configured library integrations |
| **F9** | Open Add-ons |
| **F11** | Switch to Fullscreen mode |
| **Ctrl + D** | Open the bulk metadata download window |
| **Ctrl + F** | Search the library |
| **F3** | Edit the selected game |

> [!TIP]
> If games suddenly appear to be missing, check whether a filter is active before importing them again. Open the Filter panel and clear the current filters.

---

# 3. Install Aniki ReMake

## Install the theme

1. Open Playnite in **Desktop mode**.
2. Press **F9**, or open **Main menu → Add-ons**.
3. Go to **Browse → Themes Fullscreen**.
4. Search for **Aniki ReMake**.
5. Select it and click **Install**.
6. Click **Save** and restart Playnite when requested.

You can also open its Add-on Database page directly:

- [Aniki ReMake](https://playnite.link/addons.html#Aniki_ReMake_bb8728bd-ac83-4324-88b1-ee5c586527d1)

---

# 4. Install the Main Add-ons

Open **Desktop mode → F9 → Browse → Generic**, then install the following add-ons.

| Add-on | Status | Purpose |
|---|---|---|
| [Aniki Helper](https://playnite.link/addons.html#AnikiHelper_96a983a3-3f13-4dce-a474-4052b718bb52) | **Required** | Powers the theme settings, menus, notifications, Steam integrations, dynamic content, overlay features, splash screens, and other core systems. |
| [ExtraMetadataLoader](https://playnite.link/addons.html#ExtraMetadataLoader_705fdbca-e1fc-4004-b839-1d040b8b4429) | **Required for complete media support** | Provides game logos, trailers, and additional media used by the theme. |
| [ExtraMetadataLoader Fullscreen Helper](https://playnite.link/addons.html#Extra_Metadata_tools_2e0349ed-6da2-4095-9457-4c9fb544551e) | **Required for complete media support** | Improves ExtraMetadataLoader compatibility in Fullscreen mode. |

After installing them:

1. Click **Save**.
2. Restart Playnite.
3. Return to **F9 → Updates** and make sure no update is still pending.

> [!NOTE]
> Aniki Helper is the core companion plugin for Aniki ReMake. The theme may display a blocking compatibility message if Aniki Helper is missing or too old.

---

# 5. Select Aniki ReMake

1. Switch to Fullscreen mode by pressing **F11**.
2. Open the Playnite menu using the **Back / Select** controller button.
3. Go to **Settings → Visuals**.
4. Find the **Theme** option.
5. Select **Aniki ReMake**.
6. Exit the menu and restart Fullscreen mode when requested.

The first launch may take a little longer while Playnite and the installed add-ons prepare their data.

---

# 6. Configure the Theme

Aniki ReMake no longer uses the old ThemeOptions plugin. Its settings are managed through **Aniki Helper** directly inside the theme.

To open the customization menu:

1. Launch Playnite in Fullscreen mode.
2. Open the **Quick Access** menu from the avatar in the top-left corner.
3. Go to **Settings**.
4. Open **Theme Customization**.

From this menu, you can configure options such as:

- theme color;
- avatar and username;
- main library layout;
- game list appearance;
- top and bottom bars;
- visual effects;
- login screen;
- controller shortcut display.

<p align="center">
  <a href="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/ThemeCustomization.png">
    <img src="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/ThemeCustomization.png" alt="Aniki ReMake Theme Customization menu" width="45%" />
  </a>
</p>

## Recommended first setup

For your first launch, keep the configuration simple:

- choose the layout you prefer;
- select a theme color or enable Dynamic Colors;
- choose an avatar;
- leave advanced visual effects at their default values;
- do not enable every optional feature at once.

This makes it easier to identify which setting causes a problem if something does not behave as expected.

---

# 7. Prepare Your Game Artwork

Good artwork is important because Aniki ReMake uses covers, backgrounds, and logos throughout its interface.

## Covers and backgrounds

In Playnite Desktop mode:

1. Open **Main menu → Settings → Metadata**.
2. Make sure a metadata source is configured for:
   - **Cover Image**;
   - **Background Image**.
3. Put your preferred provider at the top of each source list.
4. Save the settings.

Playnite tries the first provider in the list. If it cannot find the requested media, it moves to the next provider.

> [!TIP]
> PlayStation-style backgrounds often work well with Aniki ReMake because the main subject is frequently positioned away from the interface text. **Universal PSN Metadata**, IGN, Steam, and IGDB can all be useful depending on the game.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingMetadata.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingMetadata.png?raw=true" alt="Playnite metadata settings" width="45%" />
  </a>
</p>

## Choose a supported cover ratio

Aniki ReMake supports Playnite's built-in cover ratio presets.

In Desktop mode:

1. Open **Main menu → Settings → Appearance → Grid View**.
2. Select a standard **Target Aspect Ratio**.
3. Use **Square (1:1)** for the most console-like presentation, or choose another built-in preset if you prefer vertical covers.

Avoid manually entering a custom ratio. Unsupported ratios can cause layout warnings or incorrectly positioned covers.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SquareCover.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SquareCover.png?raw=true" alt="Square cover ratio setting" width="45%" />
  </a>
</p>

## Download missing metadata for existing games

To update several games at once:

1. Open **Main menu → Library → Download Metadata** or press **Ctrl + D**.
2. Choose the games you want to update.
3. Select the media and information you want Playnite to download.
4. Review the option for downloading only missing metadata before continuing.

Be careful when replacing metadata for your entire library, especially if you already selected custom artwork manually.

---

# 8. Configure Game Logos

Game logos are provided by **ExtraMetadataLoader**.

In Desktop mode:

1. Open **F9 → Extension settings → Generic → Extra Metadata Loader**.
2. Open the **Logo Settings** section.
3. Set the maximum logo width to **600**.
4. Set the maximum logo height to **320**.
5. Enable the option to download logos for newly added games during library updates.
6. Save the settings.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingLogo.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingLogo.png?raw=true" alt="ExtraMetadataLoader logo settings" width="45%" />
  </a>
</p>

## Download a missing logo manually

1. Select one or more games in Desktop mode.
2. Right-click the selection.
3. Open **Extra Metadata → Logos**.
4. Choose a source such as SteamGridDB, Steam, Google, or a local file.

If a new logo does not appear immediately in Fullscreen mode, change the selected game or restart Fullscreen mode.

---

# 9. Configure Game Trailers

Trailers are optional. Aniki ReMake works without them.

If you want to use trailers:

1. Open the ExtraMetadataLoader settings in Desktop mode.
2. Install or select any external components requested by the plugin.
3. Download trailers locally for your games from the Extra Metadata context menu.

> [!IMPORTANT]
> For the smoothest navigation, prefer **downloaded trailers** instead of video streaming. Streaming can cause short freezes or stuttering when switching quickly between games.

For a simple first setup:

- disable trailer streaming;
- download trailers only for games where you want them;
- keep automatic trailers muted while browsing;
- use the dedicated trailer view when you want to hear the trailer audio.

Detailed trailer audio behavior and UniPlaySong interaction are covered in the [Advanced Guide](Advanced-Guide).

---

# 10. Recommended Optional Add-ons

The theme can be used without the add-ons below, but they unlock some of its most useful features.

## Achievements — PlayniteAchievements

[PlayniteAchievements](https://github.com/justin-delano/PlayniteAchievements) adds achievement lists, progress, rarity information, and achievement-related views to Aniki ReMake.

After installing it, open the Aniki Helper settings and make sure **PlayniteAchievements** is selected as the achievement source when that option is available.

> [!NOTE]
> Some achievement features prepared in Aniki ReMake require **PlayniteAchievements 3.0**, including certain friend achievement views, in-game overlay features, and achievement notifications. If version 3.0 is not publicly available yet, those specific features may not work. This is expected and does not mean your installation is broken.

## Game music — UniPlaySong

[UniPlaySong](https://playnite.link/addons.html#UniPlaySong.a1b2c3d4-e5f6-7890-abcd-ef1234567890) adds console-style music while browsing your library and is directly integrated into Aniki ReMake.

It supports features such as:

- music assigned to individual games;
- default library music;
- fade transitions;
- controller-friendly playback controls;
- the Aniki ReMake music player;
- optional Spotify and Radio features.

**UniPlaySong is the recommended music plugin for the current version of Aniki ReMake.** You do not need Playnite Sound Mod for the recommended setup.

## Screenshots — choose one plugin

Install **one** of the following:

- [Screenshot Visualizer](https://playnite.link/addons.html#playnite-screenshotsvisualizer-plugin)
- [Screenshot Utilities](https://playnite.link/addons.html#ScreenshotUtilities_485d682f-73e9-4d54-b16f-b8dd49e88f90)

Aniki Helper can use screenshot data from either plugin for supported screenshot views, Hub memories, and the in-game overlay.

You do not normally need both plugins.

## Completion estimates — HowLongToBeat

The HowLongToBeat plugin can display estimated completion times in supported game detail layouts.

If its values are cut off, open its Appearance settings and enable the option that displays time using hours only.

---

# 11. Optional Steam Features

A Steam connection is not required to browse or launch your games with Aniki ReMake.

However, signing in to Steam through Aniki Helper unlocks features such as:

- Steam friends and their current status;
- friend activity;
- your Steam wishlist;
- personalized Steam recommendations;
- Steam Store sections;
- events, news, updates, and announcements related to your library.

To connect Steam:

1. Open Playnite in Desktop mode.
2. Go to **F9 → Extension settings → Generic → Aniki Helper**.
3. Open the Steam-related settings.
4. Use the Steam login option and follow the instructions shown by the plugin.
5. Save the settings and restart Fullscreen mode.

> [!NOTE]
> Steam-related pages can remain empty until you connect your Steam account. The rest of Aniki ReMake will continue to work normally.

---

# 12. Basic Controller Shortcuts

The exact button icons depend on your controller and Playnite configuration.

| Action | Default shortcut |
|---|---|
| Confirm / Open | **A** |
| Back / Cancel | **B** |
| Open Quick Access | Press **Start** |
| Open Settings directly | Hold **Start** |
| Open Quick Options | Press **Back / View** |
| Open Game Options | Press **Y** |
| Switch library view | Hold **Y** |
| Open the in-game overlay | **Guide / Home button**, when enabled and not intercepted by another application |

You can also open Fullscreen mode from Desktop mode using **F11**.

---

# 13. Common First-Launch Problems

## The theme is blocked by an Aniki Helper warning

This means Aniki Helper is missing, disabled, or too old.

1. Return to Desktop mode.
2. Update Playnite.
3. Open **F9 → Updates**.
4. Install the latest Aniki Helper update.
5. Restart Playnite.

<p align="center">
  <img src="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/AnikiHelperMissing.png" alt="Aniki Helper missing or outdated warning" width="45%" />
</p>

## The theme displays an incorrect layout warning

Follow the values displayed by the warning message.

Check:

- the number of columns;
- the number of rows;
- the configured spacing;
- the cover ratio selected in Desktop mode.

Use one of Playnite's built-in ratio presets and avoid an unsupported custom value.

<p align="center">
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/WrongSettings.png?raw=true" alt="Incorrect layout settings warning" width="45%" />
</p>

## No background appears on the main library view

In Fullscreen mode:

1. Open **Settings → Visuals**.
2. Enable **Show background image on main screen**.
3. Confirm that the selected game actually has a background image in Playnite.

## Game logos are missing

Check that:

- ExtraMetadataLoader is installed and enabled;
- the game has a downloaded logo;
- logo downloading is enabled in ExtraMetadataLoader;
- the maximum logo size is set to `600 × 320`.

## Navigation feels slow or stutters

Try these changes one at a time:

1. Disable video streaming in ExtraMetadataLoader.
2. Set the theme background blur to **Off / 0**.
3. Enable Playnite's **Asynchronous image loading** option.
4. Disable ExtraMetadataLoader logo shadow and opacity animation effects.
5. Make sure Playnite is using your dedicated GPU on laptops.
6. Test Playnite with G-Sync, FreeSync, or VRR disabled specifically for Playnite.

Do not change every option at the same time, or you will not know which setting solved the problem.

For more solutions, open the [Troubleshooting & FAQ](Troubleshooting-and-FAQ).

---

# 14. You Are Ready

Your basic Aniki ReMake setup is complete when:

- Aniki ReMake loads without a compatibility warning;
- Aniki Helper is installed and up to date;
- your game covers and backgrounds display correctly;
- logos appear for games that have one downloaded;
- navigation works correctly with your controller;
- optional Steam, achievement, music, and screenshot features are enabled only if you want them.

You can now explore the theme and gradually enable more features.

For detailed customization, open the [Advanced Guide](Advanced-Guide).

---

<div align="center">

# Support

[Aniki ReMake GitHub](https://github.com/Mike-Aniki/Aniki-ReMake)  
[Aniki Helper GitHub](https://github.com/Mike-Aniki/AnikiHelper)  
[Official Playnite User Manual](https://api.playnite.link/docs/manual/)  
[Playnite Discord](https://discord.gg/BrtABqe)  
[Support me on Ko-fi](https://ko-fi.com/W7W1Y9DRB)

### [Back to top](#aniki-remake--beginner-guide)

</div>

<div align="center">

<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Banner.png?raw=true" alt="Mike Aniki" width="100%">

</div>
