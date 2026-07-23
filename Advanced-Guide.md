<div align="center">

<p>
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Aniki.png?raw=true" alt="Aniki ReMake logo" width="6%" />
</p>

# **ANIKI REMAKE — ADVANCED GUIDE**

### Advanced customization, integrations, media, Steam features, overlay, and splash screens

[Beginner Guide](Beginner-Guide) · [Troubleshooting & FAQ](Troubleshooting-and-FAQ) · [Support](#support)

</div>

---

## About this guide

This guide is intended for users who have already completed the [Beginner Guide](Beginner-Guide) and have a working Aniki ReMake installation.

It explains how to configure and combine the advanced systems provided by:

- **Aniki ReMake**;
- **Aniki Helper**;
- **ExtraMetadataLoader**;
- **PlayniteAchievements**;
- **UniPlaySong**;
- screenshot plugins;
- supported Playnite extensions.

This guide does not require you to edit XAML files. Manual theme-file customization is covered only as a last resort because theme updates can overwrite modified files.

> [!NOTE]
> This page focuses on configuration and advanced features. For errors, missing content, controller issues, performance problems, or diagnostic steps, use the [Troubleshooting & FAQ](Troubleshooting-and-FAQ) page.

> [!IMPORTANT]
> Keep **Playnite**, **Aniki ReMake**, **Aniki Helper**, and all integrated plugins up to date. Some theme features are only available when the required plugin version has been released and installed.

---

## Table of Contents

1. [Updates, Backups, and Theme Files](#1-updates-backups-and-theme-files)
2. [Theme Customization Reference](#2-theme-customization-reference)
3. [Library Layout and Cover Configuration](#3-library-layout-and-cover-configuration)
4. [Metadata, Backgrounds, and Artwork](#4-metadata-backgrounds-and-artwork)
5. [Custom Filter Icons, Source Icons, and Banners](#5-custom-filter-icons-source-icons-and-banners)
6. [Avatar and Profile Configuration](#6-avatar-and-profile-configuration)
7. [ExtraMetadataLoader: Logos and Trailers](#7-extrametadataloader-logos-and-trailers)
8. [UniPlaySong Integration](#8-uniplaysong-integration)
9. [Achievements Integration](#9-achievements-integration)
10. [Steam Integration](#10-steam-integration)
11. [Hub and Store Configuration](#11-hub-and-store-configuration)
12. [In-Game Overlay](#12-in-game-overlay)
13. [Screenshot and Capture Integration](#13-screenshot-and-capture-integration)
14. [Splash Screen Manager](#14-splash-screen-manager)
15. [Dynamic Colors and Cache](#15-dynamic-colors-and-cache)
16. [Library Statistics and Monthly Tracking](#16-library-statistics-and-monthly-tracking)
17. [Aniki News and RSS Feeds](#17-aniki-news-and-rss-feeds)
18. [Controller Shortcuts and Secondary Windows](#18-controller-shortcuts-and-secondary-windows)
19. [Additional Plugin Integrations](#19-additional-plugin-integrations)

---

# 1. Updates, Backups, and Theme Files

## Update order

When several updates are available, use this order:

1. Update **Playnite**.
2. Restart Playnite.
3. Update **Aniki Helper** and the other plugins.
4. Restart Playnite again.
5. Update **Aniki ReMake**.
6. Launch Fullscreen mode and verify the theme.

This order avoids situations where a recent theme expects a newer Aniki Helper or Playnite API.

## Back up Playnite

Before a major update:

1. Open Playnite in **Desktop mode**.
2. Open **Main menu → Settings → Backup**.
3. Create a manual backup or confirm that automatic backups are enabled.
4. Include your library, settings, extensions, themes, and extension data when available.

You should also keep a separate copy of any custom images, music, banners, icons, or modified theme files.

## Open the Aniki ReMake installation folder

1. Open Playnite in **Desktop mode**.
2. Press **F9**, or open **Main menu → Add-ons**.
3. Go to **Installed → Fullscreen Themes → Aniki ReMake**.
4. Click **Installation Folder** in the right panel.

> [!WARNING]
> Files inside the installed theme folder can be replaced during an update. Prefer the custom external folders provided by Aniki Helper whenever possible.

## Reinstalling the theme

A normal update does not require uninstalling the theme.

Reinstall Aniki ReMake only when:

- files were manually modified and you want to restore the original version;
- the installation was interrupted;
- files are missing or corrupted;
- a release note specifically asks for a clean installation.

---

# 2. Theme Customization Reference

Aniki ReMake settings are managed by **Aniki Helper**. The old ThemeOptions plugin is no longer required.

To open the theme settings:

1. Launch Playnite in **Fullscreen mode**.
2. Open the **Quick Access** menu.
3. Go to **Settings → Theme Customization**.

<p align="center">
  <a href="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/ThemeCustomization.png">
    <img src="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/ThemeCustomization.png" alt="Aniki ReMake Theme Customization menu" width="45%" />
  </a>
</p>

The exact option order may change between releases, but the settings are organized around the following areas.

## Main layout

Choose the main library presentation that best fits your display and artwork.

Different layouts can change:

- the position and size of the game list;
- how much game information remains visible;
- whether information is shown in a compact or detailed panel;
- how covers, logos, backgrounds, and achievements are arranged;
- the transition between the library and game details.

Do not assume that every option has the same visual effect in every layout. Some options only apply to a specific layout.

## Game information

You can adjust the amount of information shown on the main view, including:

- compact or expanded game information;
- description and metadata panels;
- playtime, last played date, install size, scores, and completion status;
- HowLongToBeat information;
- achievements and completion progress;
- source and platform information.

For a clean interface, disable information you never use instead of enabling every available block.

## Top and bottom bars

Available options can control:

- visibility;
- automatic hiding;
- opacity;
- shortcut prompts;
- top-bar buttons;
- the Overlay button;
- the Music Player button;
- source, achievement, and status capsules.

If a button depends on another plugin, it can remain hidden until that plugin is installed and active.

## Theme colors

Aniki ReMake supports:

- fixed color presets;
- visual-pack colors;
- dynamic colors extracted by Aniki Helper;
- different opacity and fade levels;
- reduced dark-fade effects on the main view.

Dynamic Colors are explained in [Dynamic Colors and Cache](#15-dynamic-colors-and-cache).

## Visual Packs

Visual Packs change the theme's visual identity. Depending on the selected pack, they can modify interface artwork, accents, decorations, and other visual resources.

Visual Packs are selected from **Theme Customization** and include a preview.

> [!TIP]
> First choose the layout and cover size you want, then select a Visual Pack. This makes it easier to judge whether the pack works well with your actual library.

## Typography and shapes

Depending on the current theme version, you can adjust options such as:

- font style;
- corner radius;
- panel and card appearance;
- transparency;
- cover and interface shadows;
- focus animations.

Large blur, shadow, and opacity effects can affect performance on high-resolution displays.

## Login screen

The login screen can be customized with:

- a selected included design;
- random mode;
- profile information;
- avatar behavior;
- video or animated backgrounds when supported;
- login-screen music.

If videos do not play, see the media-component section in [Troubleshooting & FAQ](Troubleshooting-and-FAQ).

---

# 3. Library Layout and Cover Configuration

## Columns and cover size

Aniki ReMake supports several game-list sizes. Current versions allow the number of columns to be adjusted from **6 to 10** in supported layouts.

- Fewer columns display larger covers.
- More columns display more games at once.
- Very large covers can make low-resolution artwork look soft.
- Very small covers can make status and banner overlays difficult to read.

## Cover ratios

Use one of Playnite's built-in cover ratio presets:

1. Open Playnite in **Desktop mode**.
2. Go to **Main menu → Settings → Appearance → Grid View**.
3. Select a built-in **Target Aspect Ratio**.

Common choices:

- **Square (1:1)** for the most console-like Aniki presentation;
- a vertical preset for Steam-style covers;
- another built-in preset when a layout was designed for it.

> [!WARNING]
> Avoid manually entering a custom cover ratio. Unsupported ratios can trigger the theme's layout warning or misalign covers and banners.

## Rows, spacing, and layout warnings

If Aniki ReMake displays a blocking layout message:

- use the column and row values shown by the warning;
- verify the cover ratio in Desktop mode;
- keep sufficient spacing between covers;
- restart Fullscreen mode after applying the values.

Do not edit the theme files to hide the warning. It is there to prevent a layout that the selected view cannot render correctly.

---

# 4. Metadata, Backgrounds, and Artwork

Aniki ReMake uses Playnite metadata in more places than a basic theme. Accurate metadata improves:

- backgrounds;
- covers;
- logos;
- platform and source banners;
- Store and Hub information;
- filters;
- splash-screen matching;
- game-detail pages.

## Recommended metadata fields

For each game, try to provide:

- cover image;
- background image;
- icon;
- description;
- genre;
- developer and publisher;
- release date;
- platform;
- source;
- features;
- age rating;
- community or critic score.

## Configure metadata-source priority

1. Open **Desktop mode**.
2. Go to **Main menu → Settings → Metadata**.
3. Review the source list for each metadata field.
4. Place your preferred provider at the top.
5. Keep one or more fallback providers below it.

Playnite tries the sources in order.

## Artwork recommendations

### Backgrounds

Aniki ReMake generally works best with clean, high-resolution backgrounds where the main character or focal point does not sit directly behind the information panel.

PlayStation Store backgrounds, Steam backgrounds, IGDB, and other metadata sources can all work well. The best source can vary by game.

### Covers

Use consistent cover ratios across the library. Mixing square and vertical artwork while using one fixed Playnite ratio can cause cropping.

### Source and platform metadata

Platform and source names are important for:

- source logos;
- platform banners;
- splash-screen rules;
- filtering;
- some Hub and library displays.

If a banner or source icon is incorrect, check the game's **Source** and **Platform** fields before changing any theme file.

---

# 5. Custom Filter Icons, Source Icons, and Banners

Aniki Helper supports external folders for custom assets. This is the recommended method because these files remain outside the theme installation folder.

## Configure custom folders

1. Open Playnite in **Desktop mode**.
2. Go to **F9 → Extension settings → Generic → Aniki Helper**.
3. Open the **General** settings.
4. Select the custom folders you want to use for:
   - Filter icons;
   - Source icons;
   - Custom banner images.
5. Save the settings.
6. Restart Fullscreen mode if the assets do not refresh immediately.

<p align="left">
  <a href="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/AnikiHelperCustomIcons.png">
    <img src="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/AnikiHelperCustomIcons.png" alt="Aniki Helper custom icon folders" width="25%" />
  </a>
</p>

## Exact filename matching

Custom assets use strict filename matching.

The filename must match the Playnite name exactly:

- same spelling;
- same spaces;
- same punctuation;
- same language;
- same visible source, platform, or filter name.

Example:

```text
Playnite filter preset: My Games
Required filename:     My Games.png
```

Use `.png` files unless the current Aniki Helper setting explicitly supports another format.

## Icon priority

The theme uses this general priority:

1. custom user asset from the folder selected in Aniki Helper;
2. default asset included with Aniki ReMake;
3. plain text when no matching image exists.

You only need to add the files you want to override.

## Filter icons

The icon filename must match the **filter preset name**.

Examples:

```text
Favorites.png
Recently Played.png
My Backlog.png
```

Renaming the filter preset in Playnite also requires renaming its custom icon.

## Source icons

The filename must match the game's Playnite **Source** name.

Examples:

```text
Steam.png
Epic Games.png
GOG.png
Xbox.png
```

Different library plugins can use slightly different source names. Check the exact value in the game's properties.

## Platform and source banners

Aniki ReMake supports banners displayed:

- **Above Cover**;
- **On Cover**.

Current versions can use separate images for the two banner modes. They also allow different stretch behavior, including modes equivalent to `UniformToFill` and `Fill`.

The normal matching priority is:

1. source banner;
2. platform banner when no source banner exists.

Only the first relevant source or platform assigned to the game is used.

> [!TIP]
> Use the external banner folder selected in Aniki Helper instead of replacing the default banner files inside the theme.

---

# 6. Avatar and Profile Configuration

Aniki ReMake can display several avatar sources.

## Theme avatar

Choose one of the included avatars from:

**Fullscreen mode → Quick Access → Settings → Theme Customization**

This is the simplest method and does not require another plugin.

## Custom profile picture through Extra Metadata

To use your own persistent image:

1. Open Playnite in **Desktop mode**.
2. Open **Main menu → Extensions → Extra Metadata → Themes**.
3. Select **Set profile picture**.
4. Choose your image.

This method stores the profile picture outside the theme's built-in avatar collection and is less likely to be affected by theme updates.

## Steam avatar

Current versions of Aniki ReMake can use your Steam avatar when:

- Steam is connected through Aniki Helper;
- the Steam-avatar option is enabled in Theme Customization.

If the Steam avatar does not appear, verify the Steam connection first.

## Avatar priority

The final avatar depends on the enabled options. In general:

- an explicitly enabled Steam-avatar option can use the connected Steam profile;
- a custom Extra Metadata profile picture can override the built-in profile image in supported views;
- otherwise, the selected theme avatar is used.

After changing the avatar source, reopen the affected view or restart Fullscreen mode.

---

# 7. ExtraMetadataLoader: Logos and Trailers

## Logo settings

Open:

**Desktop mode → F9 → Extension settings → Generic → Extra Metadata Loader → Logo Settings**

Recommended values:

- maximum width: `600`;
- maximum height: `320`;
- automatically download logos for newly added games during library updates.

## Download logos manually

1. Select one or more games in Desktop mode.
2. Right-click the selection.
3. Open **Extra Metadata → Logos**.
4. Choose SteamGridDB, Steam, Google, or a local file.

A transparent logo usually gives the best result.

## Trailer setup

ExtraMetadataLoader may require external tools before it can download videos. Follow the buttons and path fields shown in the plugin settings.

To download trailers:

1. Select one or more games in Desktop mode.
2. Right-click the selection.
3. Open the Extra Metadata video or trailer command.
4. Download the video locally.

## Downloaded trailers versus streaming

Downloaded trailers are strongly recommended.

Streaming trailers can cause:

- brief freezes when changing the selected game;
- delayed controller input;
- repeated network requests;
- WPF interface stuttering even when the trailer is not visibly playing.

For smoother navigation, prefer downloaded trailers instead of streaming.

## Trailer audio behavior

The current Aniki ReMake setup is designed so that:

- trailers shown automatically on the main library view can remain muted, allowing UniPlaySong music to continue;
- trailers opened intentionally in the game-detail view can play with sound;
- the ExtraMetadataLoader option controlling whether trailers start muted mainly affects the views that use the audio-enabled trailer control.

This allows background music while browsing without permanently removing trailer audio.

## Recommended ExtraMetadataLoader settings

For the smoothest result:

- disable video streaming;
- disable **Show video preview when video is not playing** if it causes playback issues;
- disable logo shadow effects when navigation is slow;
- disable logo opacity animations when they cause input delay;
- download only the trailers you actually want.

---

# 8. UniPlaySong Integration

[UniPlaySong](https://github.com/aHuddini/UniPlaySong) is the recommended music plugin for Aniki ReMake.

It provides:

- per-game music;
- default library music;
- controller-friendly music management;
- fade transitions;
- audio normalization and editing tools;
- Radio Mode;
- Spotify support;
- theme media controls;
- achievement and completion sounds in supported configurations.

## Installation

Install UniPlaySong from Playnite's **Generic** add-ons section or from its GitHub releases.

For music-download and editing features, UniPlaySong may require:

- `yt-dlp`;
- Deno;
- FFmpeg.

Set their paths in the UniPlaySong settings as instructed by the plugin.

## Add music to a game

In Desktop mode:

1. Right-click a game.
2. Open the UniPlaySong commands.
3. Search for or import a track.
4. Preview it when available.
5. Download or assign it to the game.

UniPlaySong also provides bulk and repair tools for existing music libraries.

## Aniki ReMake Music Player

When UniPlaySong is installed and the related option is enabled, Aniki ReMake can display:

- a Music Player button in the top bar;
- play and pause controls;
- mute controls;
- track information;
- Radio or Spotify controls;
- Night Mode / Calm Down behavior when supported by UniPlaySong.

The top-bar button can be hidden from Theme Customization.

## Default theme music

Aniki ReMake supports a UniPlaySong default-theme track through the theme audio folder.

To provide default music:

1. Open the Aniki ReMake installation folder.
2. Open its **Audio** folder.
3. Add an audio file named:

```text
UPS_BackgroundAudio.mp3
```

UniPlaySong can use this file as the theme's default music when no game-specific track is active.

> [!WARNING]
> A file placed inside the theme installation folder can be replaced or removed during a theme update. Keep a backup.

## View-specific music

Advanced theme creators can use a silent Playnite `background.mp3` together with view-specific `MediaElement` audio and Aniki Helper / UniPlaySong visibility controls.

The general technique is:

1. use a silent `background.mp3` so Playnite's native theme music does not play continuously;
2. start the desired music from the XAML view where it should be active;
3. use the supported UniPlaySong control or state binding to pause the default UniPlaySong music while that view is visible;
4. restore UniPlaySong playback when leaving the view.

This is intended for custom theme development and requires XAML knowledge. It is not necessary for normal users.

## Music and secondary windows

Current versions of Aniki ReMake and Aniki Helper manage music transitions between secondary theme windows to reduce unnecessary restarts.

Music should also pause or be hidden correctly while menus cover those views. Keep both Aniki ReMake and Aniki Helper updated if music restarts while navigating between custom windows.

## Music and trailers

For the intended behavior:

- keep automatic main-view trailers muted;
- allow the details-view trailer to use audio when desired;
- let UniPlaySong continue while silent preview videos are displayed;
- avoid using old Playnite Sound Mod trailer-pause instructions with the current recommended setup.

## Migrating from Playnite Sound Mod

Playnite Sound Mod is no longer the recommended music solution for Aniki ReMake.

Before removing it:

1. back up its music folder;
2. inspect UniPlaySong's import or repair tools;
3. test a few games before moving the whole library;
4. disable the old plugin temporarily instead of deleting all files immediately.

Interface navigation sounds are handled by Aniki Helper and do not require Playnite Sound Mod.

---

# 9. Achievements Integration

## Recommended provider

**PlayniteAchievements** is the recommended achievement plugin for current Aniki ReMake versions.

SuccessStory can remain useful as a legacy or fallback provider, but the newest theme integrations are designed around PlayniteAchievements.

## Basic configuration

1. Install PlayniteAchievements.
2. Configure and authenticate its supported achievement providers.
3. Allow it to scan your library.
4. Open Aniki ReMake Theme Customization.
5. Select the preferred achievement presentation and display options.

Depending on the chosen layout, Aniki ReMake can display:

- overall completion;
- unlocked and locked achievements;
- rarity;
- points or Gamerscore;
- player level;
- recent achievements;
- rare achievements;
- game-completion status;
- friend achievements.

## Gamerscore versus player level

Aniki ReMake provides an option to display **Gamerscore** instead of the PlayniteAchievements player level in supported views.

Choose the value that matches the achievement ecosystem you use most.

## PlayniteAchievements 3.0 features

Several Aniki ReMake systems are prepared for PlayniteAchievements 3.0, including:

- achievement-unlock notifications;
- game-completion notification after unlocking every achievement;
- friend achievement lists;
- improved achievement list filtering and sorting;
- current-game achievements in the in-game overlay.

> [!IMPORTANT]
> If PlayniteAchievements 3.0 is not yet available in your Add-ons menu, those specific features may remain inactive. This is expected and does not mean Aniki ReMake is broken.

## Achievement notification pipeline

The complete notification system uses three separate components:

1. **PlayniteAchievements** detects the unlock and provides achievement data.
2. **Aniki ReMake** displays the visual notification.
3. **UniPlaySong** can play the notification sound when its achievement sounds are enabled.

Therefore:

- enable achievement notifications in PlayniteAchievements;
- enable the desired sounds separately in UniPlaySong;
- select the desired notification appearance in Aniki ReMake when options are available.

Disabling sounds in UniPlaySong does not disable the visual toast. Disabling notifications in PlayniteAchievements prevents the event from reaching the theme.

## Completion notifications

The game-completion notification appears when every achievement in a game has been unlocked.

Its information can include:

- game name;
- game cover or icon;
- completion title and description;
- unlock date and time;
- a special completion frame.

The exact fields depend on the installed PlayniteAchievements version.

## Screenshots and recordings on unlock

PlayniteAchievements 3.0 can provide screenshot and video-capture features when they are enabled in that plugin.

Possible modes include:

- screenshot without the notification;
- screenshot including the notification;
- a framed achievement image;
- a short recording.

Configure capture behavior in PlayniteAchievements, not in Aniki ReMake.

---

# 10. Steam Integration

Steam-related features are managed by **Aniki Helper**.

## Connect Steam

1. Open Playnite in **Desktop mode**.
2. Go to **F9 → Extension settings → Generic → Aniki Helper**.
3. Open the **Steam** settings.
4. Use the Steam login command.
5. Complete the web authentication.
6. Save the settings.
7. Restart Fullscreen mode.

A connected Steam account is required for features such as:

- Steam friends;
- friend activity;
- wishlist;
- personalized recommendations;
- Steam Store sections;
- library events and announcements.

## Steam web login and Steam API key

Some Steam features can use the authenticated web session. Other profile or friend data may additionally require a Steam Web API key.

Follow the fields and explanations shown in the current Aniki Helper settings.

> [!CAUTION]
> Never share your Steam API key. Treat it like a password.

Current Aniki Helper versions protect the saved Steam API key with Windows **DPAPI** for the current Windows user. The encrypted value is tied to that Windows account and should not be expected to work after blindly copying the settings file to another user or PC.

## Steam Friends

Steam Friends Fullscreen is integrated directly into Aniki Helper for Aniki ReMake.

You do not need to install the separate Steam Friends Fullscreen plugin for this theme.

The integrated views can display supported friend information such as:

- online state;
- current game;
- recent activity;
- owned-game or achievement information when available;
- access to Steam-related friend pages.

## Steam wishlist and recommendations

The **Wishlist** and **For You** Store sections require a valid Steam connection.

Recommendations are personalized using data available from the connected Steam profile. They are not generated from the Playnite library alone.

## Steam update scanning

Aniki Helper can scan Steam games for recent updates and patch information.

In the Steam settings:

- enable Steam update scanning;
- use **Scan library now** to pre-fill the update cache;
- allow the cache to build before judging first-run results.

The initial scan prevents every game from appearing as newly updated.

## Steam player count

Enable the Steam player-count option to display current players in supported views.

This performs live network requests and may slightly increase loading time when changing between Steam games.

Disable it when:

- you do not use the information;
- your connection is slow;
- switching between Steam games feels delayed.

---

# 11. Hub and Store Configuration

## Hub pages

The Hub can combine information from Playnite, Aniki Helper, Steam, and supported plugins.

Depending on configuration, it can display:

- library statistics;
- monthly activity;
- recent games;
- suggested games from your library;
- screenshot and achievement memories;
- Friends Activity;
- gaming news;
- Steam events and updates from games you own;
- Playnite add-on update news;
- software applications.

Some pages remain hidden when their required data source is unavailable.

## News From Your Library

This Hub card rotates Steam content related to games in your library, including supported:

- DLC announcements;
- events;
- updates;
- patch notes;
- news;
- trailers;
- community announcements.

Steam authentication is required for the Steam-specific content.

## Suggested games

The Suggested page selects games from your own Playnite library.

Suggestions depend on available metadata, play history, library status, and Aniki Helper's current selection logic. Better metadata produces more useful results.

## Hub applications

Aniki Helper can display up to **four** entries from Playnite's **Software Tools** section.

To configure them:

1. Add or configure the applications in Playnite's Software Tools.
2. Open the Aniki Helper settings.
3. Enable the Hub Apps page.
4. Select an application for each available slot.
5. Save and restart Fullscreen mode.

Applications can also be exposed in supported overlay views.

## Store sections

Current Store layouts can include:

- Upcoming Games;
- Most Wishlisted Games;
- Popular New Releases;
- For You;
- Wishlist.

The **For You** and **Wishlist** sections require Steam authentication.

Store data is external and can occasionally be unavailable even when the rest of the theme works correctly.

---

# 12. In-Game Overlay

The Aniki ReMake in-game overlay is powered by Aniki Helper.

## Open the overlay

The default shortcut is the controller **Guide / Home** button when:

- the overlay is enabled;
- Playnite receives the button;
- Steam Input, Xbox Game Bar, another launcher, or another overlay has not captured it first.

## Available overlay actions

Depending on installed plugins and current configuration, the overlay can provide:

- return to the running game;
- return to Playnite;
- close the current game;
- current-game information;
- current-game achievements;
- latest captures;
- AudioSwitcher controls;
- Windows and game-volume controls;
- UniPlaySong controls;
- the UniPlaySong Music Player;
- selected Software Tools or apps.

Buttons that depend on a missing plugin are hidden or unavailable.

## Return to Playnite and return to game

The overlay can move focus between the running game and Playnite.

From the overlay:

- **Return to Game** closes the overlay and restores the game;
- **Return to Playnite** brings Fullscreen mode forward while the game remains running;
- from Playnite, the theme can return to the active game or close it.

Some games using exclusive fullscreen or unusual launchers can behave differently. Borderless fullscreen is usually more reliable for overlay transitions.

## Close game

The Quit or Close Game command asks Aniki Helper / Playnite to stop the current game process.

Games with launchers, anti-cheat, emulators, or multiple child processes may not always close instantly. Test this feature with each problematic game before relying on it.

## Suspend the game while the overlay is open

Aniki Helper can temporarily suspend the running game to reduce accidental double inputs.

This feature is **disabled by default**.

To enable it:

1. Open the Aniki Helper settings.
2. Enable the option to suspend the running game while the overlay is open.
3. Save and test it with several games.

> [!WARNING]
> Process suspension is not appropriate for every game. Online games, anti-cheat systems, emulators, launchers, or games with strict timing can react badly.

## Exclude a game from suspension

In Desktop mode:

1. Right-click the game.
2. Open the Aniki Helper commands.
3. Add the game to the overlay-suspension exclusion list.

Use exclusions for:

- online games;
- games with anti-cheat;
- games that lose audio or network state after suspension;
- emulators that do not resume correctly.

---

# 13. Screenshot and Capture Integration

Aniki Helper can read screenshot data from:

- **Screenshot Visualizer**;
- **Screenshot Utilities**.

Install the plugin that matches your workflow. You do not normally need both.

## Screenshot Visualizer setup

In its settings:

1. use the automatic configuration buttons for supported launchers;
2. configure a global screenshot path for manually stored captures;
3. use `{Name}` in a path when each game has a folder matching its Playnite name;
4. add game-specific folders when one game uses several locations.

<p align="center">
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/ScreenshotsVisualizer.png?raw=true" alt="Screenshot Visualizer settings" width="45%" />
</p>

## Screenshot Utilities setup

Configure its screenshot and capture folders according to the plugin documentation. Aniki Helper reads the data exposed by the plugin for supported views.

## Where captures appear

Configured media can be used in:

- screenshot views;
- game details;
- Hub memories;
- latest media sections;
- the in-game overlay's Last Captures view.

## Achievement captures

Screenshots or videos created by PlayniteAchievements only appear in other capture views when they are saved in a location monitored by your screenshot plugin or are otherwise exposed to Aniki Helper.

---

# 14. Splash Screen Manager

Aniki Helper provides an advanced splash-screen system shown while a game starts.

## Open the manager

Open Playnite in Desktop mode and use the Aniki Helper command in the **Extensions** menu to open the Splash Screen Manager.

The exact command name can change between releases, but it is part of Aniki Helper rather than the theme folder.

## Supported splash types

You can assign splash screens:

- globally;
- per game;
- by source;
- by platform.

A per-game splash is useful for important titles. Source or platform rules are useful for giving all Steam, PlayStation, Nintendo, or emulator entries a shared identity.

## Images and videos

Splash files can be:

- images;
- videos.

Image splashes can display the game logo when the related option is enabled.

Video splashes can:

- play with or without sound;
- use a configurable volume;
- use a minimum display timer.

## Multiple files and random selection

A game or rule can contain several splash files.

You can:

- select one file as the main splash;
- use random selection;
- return from a fixed selection to random mode.

## Priority

When several rules match the same game, Aniki Helper uses its configured priority system.

For predictable results:

1. define the global fallback;
2. configure source or platform rules;
3. add per-game overrides last;
4. verify the priority setting in Aniki Helper.

## Minimum timer

The global minimum splash timer prevents the splash from disappearing too quickly.

A custom per-game timer can override it for games that take longer to initialize or for video splashes that need time to finish.

> [!TIP]
> Do not use an unnecessarily long minimum timer. It can make a fast-launching game feel slower even though the game is already ready.

---

# 15. Dynamic Colors and Cache

Dynamic Colors allow Aniki Helper to adapt interface colors to the currently selected game's artwork.

## Enable Dynamic Colors

1. Open Aniki ReMake in Fullscreen mode.
2. Go to **Theme Customization**.
3. Select the Dynamic Color option or mode.
4. Open the Aniki Helper settings if you want to configure pre-caching.

## Pre-cache colors

The **Pre-cache colors in the background** option analyzes game artwork in advance and stores the result.

Advantages:

- faster color changes;
- fewer calculations while browsing;
- smoother navigation in large libraries.

Possible downside:

- background analysis can cause temporary CPU or storage activity;
- very low-end systems may feel small stutters while the cache is being built.

## Reset the color cache

Use **Reset color cache** when:

- you replaced many backgrounds or covers;
- colors no longer match the artwork;
- a previous image remains associated with a game;
- the cache became corrupted;
- you changed metadata providers for the entire library.

After resetting, allow time for the cache to rebuild.

## Artwork requirements

Dynamic Colors need usable local artwork. If a game has no valid background or cover, the theme uses its fallback color.

---

# 16. Library Statistics and Monthly Tracking

Aniki Helper provides extended library statistics used by the Profile and Hub views.

## Hidden games

The **Include hidden games in stats** option controls whether hidden entries count toward:

- total games;
- installed games;
- playtime totals;
- completion statistics;
- provider and platform summaries.

Disable it when hidden games are duplicates, tools, test entries, or ignored imports.

## Monthly tracking

At the start of a month, Aniki Helper stores a reference snapshot used to calculate:

- time played this month;
- games played this month;
- most-played game;
- monthly changes shown by the theme.

Statistics update after supported game sessions and can also react to manual playtime changes.

## Start fresh for this month

Use **Start fresh for this month** when:

- you enabled tracking in the middle of the month;
- imported playtime caused incorrect values;
- manually edited large amounts of playtime;
- restored an old backup;
- simply want to restart the current month's calculations.

This resets the current monthly reference. It does not delete your Playnite lifetime playtime.

## Accurate tracking

For reliable results:

- launch games through Playnite;
- avoid editing playtime while a game is running;
- keep library integrations configured consistently;
- let Playnite process the game-stopped event before closing the application.

---

# 17. Aniki News and RSS Feeds

Aniki Helper can fetch and cache an RSS feed for the Aniki News view.

## Enable news

1. Open **Desktop mode → F9 → Extension settings → Generic → Aniki Helper**.
2. Open **Aniki News**.
3. Enable RSS news scanning.
4. Save the settings.
5. Restart Fullscreen mode.

## Default feed

Leave the RSS URL field empty to use Aniki Helper's default compatible feed.

## Custom feed

To use another feed:

1. paste the RSS URL into the feed field;
2. save the settings;
3. click **Clear news cache**;
4. reopen Fullscreen mode and allow the next scan to complete.

The URL must point to an actual compatible RSS or Atom feed, not a normal website page.

## Clear news cache

Clear the cache when:

- changing the feed URL;
- old articles remain visible;
- feed images or titles are incorrect;
- you want to force a complete reload.

## Disable network activity

Disable RSS news scanning when you do not use the News view. This prevents further feed requests and leaves the news section empty.

---

# 18. Controller Shortcuts and Secondary Windows

Aniki ReMake adds shortcuts on top of Playnite's standard Fullscreen controls.

## Main shortcuts

| Action | Default shortcut |
|---|---|
| Confirm / Open | **A / South button** |
| Back / Cancel | **B / East button** |
| Open Quick Access | Press **Start** |
| Open Settings directly | Hold **Start** |
| Open Quick Options | Press **Back / View** |
| Open Game Options | Press **Y / North button** |
| Switch library view | Hold **Y / North button** |
| Open in-game overlay | **Guide / Home button**, when enabled and available |

The displayed button labels depend on Playnite's detected controller layout.

## Short press versus hold

Do not release a long-press shortcut too quickly.

For example:

- a short Start press opens Quick Access;
- holding Start opens Settings directly;
- a short Y press opens Game Options;
- holding Y changes the library view.

## Secondary theme windows

Aniki ReMake uses custom Fullscreen windows for views such as:

- Hub;
- Store;
- Profile;
- Friends;
- Music Player;
- Captures;
- achievement pages;
- settings and extensions.

Aniki Helper manages focus and controller shortcuts in these windows.

---

# 19. Additional Plugin Integrations

## AudioSwitcher

AudioSwitcher can provide:

- output-device switching;
- Windows master-volume controls;
- current-game volume controls;
- overlay and top-bar access in supported configurations.

Install and configure AudioSwitcher separately. Aniki ReMake only exposes its available controls.

## DuplicateHider

Aniki ReMake supports DuplicateHider for libraries containing several editions or store versions of the same game.

Configure duplicate groups in DuplicateHider first. The theme displays the data provided by the plugin.

## GamePad Tester

When the GamePad Tester plugin is installed, Aniki ReMake can expose it from the **Help & Support** menu.

Use it to verify controller buttons and axes before assuming a theme shortcut is broken.

## CustomFadeAnim

CustomFadeAnim can modify some background transitions.

It is optional. Test it carefully because Aniki ReMake already contains its own transitions and additional animation plugins can increase WPF rendering load.

## BackgroundChanger

BackgroundChanger can rotate artwork, but frequent high-resolution image or video changes can reduce navigation performance.

## Screenshot plugins

Use either Screenshot Visualizer or Screenshot Utilities as described in [Screenshot and Capture Integration](#13-screenshot-and-capture-integration).

## Legacy plugins

The following are not part of the current recommended setup:

- ThemeOptions;
- the separate Steam Friends Fullscreen plugin for Aniki ReMake;
- Playnite Sound Mod as the primary music system;
- Friends Achievement Feed Fullscreen Companion as a required theme dependency.

They may still be useful for other themes or personal workflows, but Aniki ReMake no longer requires them.

---

# Recommended Advanced Setup Checklist

Your advanced setup is complete when:

- your preferred layout, bars, panels, and visual effects are configured;
- covers use a supported Playnite ratio;
- custom icons and banners are stored outside the theme folder;
- logos and trailers are downloaded locally;
- UniPlaySong controls and trailer audio behave as intended;
- your achievement provider is configured;
- Steam authentication works for Friends, Wishlist, and For You;
- Hub Apps point to the correct Software Tools;
- the overlay can return to the game and Playnite reliably;
- unsafe games are excluded from process suspension;
- screenshot folders are correctly associated;
- splash-screen priorities produce the expected result;
- Dynamic Colors have a valid cache;
- monthly tracking and RSS settings match your preferences;
- your selected effects and integrations match the experience you want.

---

<div align="center">

# Support

[Aniki ReMake GitHub](https://github.com/Mike-Aniki/Aniki-ReMake)  
[Aniki Helper GitHub](https://github.com/Mike-Aniki/AnikiHelper)  
[UniPlaySong GitHub](https://github.com/aHuddini/UniPlaySong)  
[PlayniteAchievements GitHub](https://github.com/justin-delano/PlayniteAchievements)  
[Official Playnite User Manual](https://api.playnite.link/docs/manual/)  
[Playnite Discord](https://discord.gg/BrtABqe)  
[Support the project on Ko-fi](https://ko-fi.com/W7W1Y9DRB)

### [Back to top](#aniki-remake--advanced-guide)

</div>
