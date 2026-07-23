<div align="center">

<p>
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Aniki.png?raw=true" alt="Aniki ReMake logo" width="6%" />
</p>

# **ANIKI REMAKE — TROUBLESHOOTING & FAQ**

### Solutions for installation, media, performance, controller, Steam, achievements, music, overlay, and Playnite issues

[Beginner Guide](Beginner-Guide) · [Advanced Guide](Advanced-Guide) · [Support](#support)

</div>

---

## About this page

Use this page when **Aniki ReMake**, **Aniki Helper**, or one of the supported integrations is not behaving as expected.

For normal installation and configuration instructions, use:

- the [Beginner Guide](Beginner-Guide) if you are new to Playnite or Aniki ReMake;
- the [Advanced Guide](Advanced-Guide) for custom assets, Steam features, achievements, music, splash screens, and the in-game overlay.

> [!IMPORTANT]
> Do not delete Playnite data, extension data, or theme folders as a first troubleshooting step. Update, restart, isolate the cause, and create a backup before reinstalling or resetting anything.

---

## Table of Contents

1. [Quick Checks](#1-quick-checks)
2. [The Theme Is Blocked at Startup](#2-the-theme-is-blocked-at-startup)
3. [Layout or Cover Configuration Warning](#3-layout-or-cover-configuration-warning)
4. [Games Are Missing or Not Imported](#4-games-are-missing-or-not-imported)
5. [Backgrounds Are Missing or the Main View Is Black](#5-backgrounds-are-missing-or-the-main-view-is-black)
6. [Game Logos Are Missing](#6-game-logos-are-missing)
7. [Trailers or Login Videos Do Not Play](#7-trailers-or-login-videos-do-not-play)
8. [Navigation Is Slow, Laggy, or Stuttering](#8-navigation-is-slow-laggy-or-stuttering)
9. [Graphical Glitches, Flicker, or UI Input Lag](#9-graphical-glitches-flicker-or-ui-input-lag)
10. [Controller Problems](#10-controller-problems)
11. [Focus or Secondary Window Problems](#11-focus-or-secondary-window-problems)
12. [Steam Features Are Empty or Authentication Fails](#12-steam-features-are-empty-or-authentication-fails)
13. [Achievements Are Missing or Incorrect](#13-achievements-are-missing-or-incorrect)
14. [UniPlaySong Music Problems](#14-uniplaysong-music-problems)
15. [Screenshots or Captures Are Missing](#15-screenshots-or-captures-are-missing)
16. [Dynamic Colors Are Missing or Outdated](#16-dynamic-colors-are-missing-or-outdated)
17. [Splash Screens Do Not Work](#17-splash-screens-do-not-work)
18. [In-Game Overlay Problems](#18-in-game-overlay-problems)
19. [Statistics, Monthly Tracking, or News Are Incorrect](#19-statistics-monthly-tracking-or-news-are-incorrect)
20. [HowLongToBeat Text Is Cut](#20-howlongtobeat-text-is-cut)
21. [A Game Does Not Launch or Playtime Is Not Tracked](#21-a-game-does-not-launch-or-playtime-is-not-tracked)
22. [Playnite Crashes or Does Not Start](#22-playnite-crashes-or-does-not-start)
23. [Problems After an Update](#23-problems-after-an-update)
24. [How to Report a Problem](#24-how-to-report-a-problem)
25. [Frequently Asked Questions](#25-frequently-asked-questions)

---

# 1. Quick Checks

Before changing advanced settings, complete these steps in order:

1. Close all Playnite windows.
2. Start Playnite in **Desktop mode**.
3. Open **F9 → Updates** and install all available updates.
4. Update **Playnite first**, then restart it before updating extensions or the theme.
5. Confirm that **Aniki Helper** is enabled under **F9 → Installed → Generic**.
6. Confirm that **Aniki ReMake** is selected in Fullscreen mode.
7. Restart Fullscreen mode.
8. Test the same action again.

If the problem started immediately after changing a setting, restore that setting before performing a reinstall.

## Identify where the problem comes from

A problem can originate from:

- Playnite itself;
- Aniki ReMake;
- Aniki Helper;
- another extension;
- a library integration;
- Windows media components;
- the GPU driver or another application injecting an overlay.

A useful isolation test is to temporarily select Playnite's default Fullscreen theme.

- If the problem also occurs with the default theme, it is probably not specific to Aniki ReMake.
- If it occurs only with Aniki ReMake, check Aniki Helper and the integrated plugins used by the affected feature.
- If Playnite cannot start normally, use **Safe Mode** as explained in [Playnite Crashes or Does Not Start](#22-playnite-crashes-or-does-not-start).

---

# 2. The Theme Is Blocked at Startup

If Aniki ReMake displays a full-screen compatibility message, Aniki Helper is usually:

- not installed;
- disabled;
- outdated;
- incompatible with an outdated Playnite installation.

<p align="center">
  <img src="https://raw.githubusercontent.com/Mike-Aniki/Aniki-ReMake/refs/heads/main/Images/AnikiHelperMissing.png" alt="Aniki Helper missing or outdated warning" width="45%" />
</p>

## Solution

1. Switch to **Desktop mode**.
2. Update Playnite to the latest stable version.
3. Restart Playnite.
4. Press **F9**.
5. Open **Browse → Generic** and install **Aniki Helper** if it is missing.
6. Open **Installed → Generic → Aniki Helper** and verify that it is enabled.
7. Open **Updates** and install every available Aniki Helper update.
8. Restart Playnite again.
9. Launch Fullscreen mode.

> [!NOTE]
> If Playnite is too old, the newest compatible Aniki Helper release may not appear in the Add-ons menu. Updating Playnite must come first.

---

# 3. Layout or Cover Configuration Warning

Aniki ReMake can display a blocking warning when the selected grid configuration is incompatible with the current layout.

<p align="center">
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/WrongSettings.png?raw=true" alt="Aniki ReMake layout warning" width="45%" />
</p>

## Solution

1. Read the column, row, and spacing values shown in the warning.
2. Apply those values in the appropriate Fullscreen layout settings.
3. Switch to **Desktop mode**.
4. Open **Settings → Appearance → Grid View**.
5. Select one of Playnite's built-in cover-ratio presets.
6. Return to Fullscreen mode and restart it.

Supported presets include formats such as Square, DVD, Steam Vertical, and Steam Banner, depending on the selected layout.

> [!WARNING]
> Avoid manually entering a custom cover ratio. A custom ratio can misalign covers, banners, focus borders, and information panels even when the column count looks correct.

<p align="center">
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/RatioCover.png?raw=true" alt="Playnite built-in cover ratio presets" width="60%" />
</p>

---

# 4. Games Are Missing or Not Imported

## Games are hidden by a filter

Before importing games again:

1. Open the Playnite Filter panel.
2. Clear all active filters.
3. Check the **Hidden** filter.
4. Search for the game by name.
5. If it is hidden, right-click it and select **Show in Library**.

## A library is empty

1. Open **F9 → Extension settings → Libraries**.
2. Select the affected library integration.
3. Confirm that the correct account is authenticated.
4. Enable importing uninstalled games if the integration provides that option.
5. Save the settings.
6. Press **F5** to update the game library.

## Duplicate games appear

Duplicates can be created when:

- the same game is imported by several integrations;
- a game was manually added and later imported automatically;
- multiple Playnite database folders were combined incorrectly;
- a duplicate-management plugin is configured incorrectly.

Do not delete large groups of games without first checking their **Source**, **Library**, and **Play Actions**.

---

# 5. Backgrounds Are Missing or the Main View Is Black

## No background on the main library view

1. Open Fullscreen mode.
2. Go to **Settings → Visuals**.
3. Enable **Show background image on main screen**.
4. Confirm that the selected game has a background in Playnite.
5. In Desktop mode, press **F3** on the game and open the **Media** tab.
6. Download or assign a background image if none is present.

<p align="center">
  <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/ShowBackground.png?raw=true" alt="Show background image option" width="45%" />
</p>

## Background is black only for some games

Check whether those games have valid local artwork. Re-download their metadata from another provider if the current image is missing, corrupted, inaccessible, or in an unsupported format for the affected feature.

## Background becomes black after using a trailer

1. Update Aniki ReMake and ExtraMetadataLoader.
2. Disable trailer streaming and use downloaded trailers.
3. Restart Fullscreen mode.
4. Test with the trailer-as-background option disabled.

---

# 6. Game Logos Are Missing

Game logos are supplied by **ExtraMetadataLoader**.

## Check the plugin

1. Open Playnite in Desktop mode.
2. Press **F9**.
3. Confirm that **ExtraMetadataLoader** and its Fullscreen helper are installed and enabled.
4. Open ExtraMetadataLoader settings.
5. Open **Logo Settings**.
6. Set the recommended maximum width to `600`.
7. Set the recommended maximum height to `320`.
8. Enable automatic logo downloading for newly added games if desired.

## Download a logo manually

1. Select the affected game in Desktop mode.
2. Right-click it.
3. Open **Extra Metadata → Logos**.
4. Choose SteamGridDB, Steam, Google, or a local file.
5. Change the selected game or restart Fullscreen mode to refresh the view.

If a logo exists but still does not appear:

- test another game to confirm whether the issue is global;
- disable ExtraMetadataLoader logo effects temporarily;
- reinstall only ExtraMetadataLoader if its files appear corrupted;
- verify that the selected Aniki layout actually displays logos in that position.

---

# 7. Trailers or Login Videos Do Not Play

## Check ExtraMetadataLoader

1. Confirm that ExtraMetadataLoader is installed and enabled.
2. Complete the media-component setup requested by ExtraMetadataLoader.
3. Download a trailer locally for one test game.
4. Confirm that the downloaded file plays in a normal Windows media player.
5. Test it again in Playnite.

## Prefer downloaded trailers

Streaming trailers can cause navigation freezes, delayed playback, or inconsistent behavior. Disable video streaming and download trailers locally whenever possible.

## Windows N editions and customized Windows builds

Video playback may fail when Windows media components are missing. This is common with:

- Windows 10/11 N;
- heavily debloated or custom Windows installations;
- systems where Windows media features were removed.

For Windows N:

1. Open **Windows Settings → Apps → Optional features**.
2. Select **View features**.
3. Search for **Media Feature Pack**.
4. Install it.
5. Restart Windows.

Official Microsoft instructions:

- [Media Feature Pack for Windows N](https://support.microsoft.com/en-us/windows/experience/platform-variants/media-feature-pack-for-windows-n)

Also confirm that the normal Windows media player components are present under Optional Features when applicable.

> [!IMPORTANT]
> Restart Windows after installing media components. Restarting only Playnite is not sufficient.

## Video works but has no sound

Check all three levels:

- Windows volume mixer;
- ExtraMetadataLoader trailer-audio settings;
- UniPlaySong interaction settings.

A trailer shown automatically on the main view may intentionally be muted, while a trailer opened from the Details view can use sound. This behavior depends on your current ExtraMetadataLoader and theme configuration.

---

# 8. Navigation Is Slow, Laggy, or Stuttering

Change one setting at a time and retest before continuing.

## 1. Disable trailer streaming

This is the first setting to test.

In ExtraMetadataLoader, disable video streaming and use downloaded trailers instead. Streaming can trigger work every time a game selection changes, even when the video is not immediately visible.

## 2. Disable background blur

In Fullscreen mode, set background blur to **Off / 0**. Blur is expensive in Playnite's current WPF interface, especially at 4K.

## 3. Enable asynchronous image loading

In Desktop mode, open Playnite's performance settings and enable **Asynchronous image loading**.

## 4. Disable logo effects

In ExtraMetadataLoader logo settings, disable:

- logo shadow effects;
- opacity animation.

## 5. Reduce theme effects

Temporarily reduce or disable:

- large shadows;
- blur;
- high-opacity animations;
- smooth scrolling;
- animated or video backgrounds.

## 6. Confirm which GPU Playnite uses

On laptops or systems with several GPUs, ensure that both:

- `Playnite.DesktopApp.exe`;
- `Playnite.FullscreenApp.exe`

use the dedicated GPU rather than the integrated GPU.

## 7. Test VRR disabled for Playnite

G-Sync, FreeSync, and other variable-refresh-rate systems can make Playnite's interface feel stuttery even when its frame rate is high.

Create a GPU-driver profile for both Playnite executables and disable VRR for Playnite only.

## 8. Test without third-party overlays

Temporarily exclude Playnite from software such as:

- RivaTuner Statistics Server;
- MSI Afterburner overlays;
- window-decoration tools;
- audio enhancement overlays;
- recording or monitoring software.

Official Playnite graphical troubleshooting:

- [Playnite Troubleshooting — Graphical and UI issues](https://api.playnite.link/docs/manual/gettingStarted/helpAndTroubleshooting/troubleshooting.html#graphical-and-ui-issues)

---

# 9. Graphical Glitches, Flicker, or UI Input Lag

Symptoms can include:

- corrupted panels;
- flickering backgrounds;
- black rectangles;
- mouse or controller input feeling delayed;
- the interface refreshing incorrectly.

## Steps

1. Update the GPU driver.
2. Restart Windows.
3. Disable VRR for both Playnite executables.
4. Exclude Playnite from overlay and window-customization tools.
5. Test with Playnite hardware acceleration disabled.

> [!NOTE]
> Disabling hardware acceleration is a diagnostic test, not the preferred permanent configuration. If it fixes the problem, the likely cause is the GPU driver, GPU selection, or another application affecting rendering.

If the problem also occurs with Playnite's default Fullscreen theme, report it as a Playnite or system-level issue rather than an Aniki ReMake issue.

---

# 10. Controller Problems

## Controller does not work in Fullscreen mode

1. Open Fullscreen settings using a keyboard.
2. Go to **Settings → Input**.
3. Confirm that controller support is enabled.
4. Confirm that the device is not disabled in Playnite's controller list.
5. Disconnect other controllers and virtual gamepads.
6. Reconnect the main controller before starting Fullscreen mode.
7. Test USB instead of Bluetooth, or Bluetooth instead of USB.

Playnite controller support is available in Fullscreen mode and uses SDL mappings. Some unusual devices may need a compatible SDL mapping.

Official controller documentation:

- [Playnite Fullscreen Mode — Controller Support](https://api.playnite.link/docs/manual/gettingStarted/playniteFullscreenMode.html#controller-support)

## Buttons are pressed twice or navigation skips items

The usual cause is that one physical controller is exposed to Windows more than once.

Check for:

- Steam Input creating a virtual controller;
- DS4Windows, DSX, reWASD, or another mapper;
- both DirectInput and XInput interfaces being visible;
- several connected controllers;
- a virtual gamepad driver.

Close the mapping tools one at a time and test again. Do not run several controller-mapping solutions simultaneously unless their device-hiding configuration is correct.

## Short press triggers a hold action

1. Update Aniki ReMake and Aniki Helper.
2. Avoid repeatedly pressing the same menu button while a window is opening.
3. Test with controller-mapping software disabled.
4. Confirm that the button is not physically sticking by using GamePad Tester.

## D-pad does not work until another button is pressed

Update Playnite, Aniki ReMake, and Aniki Helper first. Then test the default Fullscreen theme to determine whether the problem is caused by Playnite's controller initialization or the Aniki interface.

---

# 11. Focus or Secondary Window Problems

Symptoms include:

- a window is visible but no longer receives controller input;
- the view behind a dialog becomes active;
- a secondary window opens and immediately loses focus;
- several menus open after repeatedly pressing Start or Back.

## Steps

1. Install all available Aniki ReMake and Aniki Helper updates.
2. Close Fullscreen mode completely and reopen it.
3. Avoid repeatedly pressing the same shortcut while a window is loading.
4. Disable third-party overlays or window-management tools.
5. Test with a keyboard to determine whether the issue affects focus or only controller input.
6. Reproduce the issue with exact steps and note which window was open first.

When reporting this problem, include the full navigation sequence, for example:

```text
Main view → Quick Access → Settings → Help & Support → focus returns to the view behind the window
```

---

# 12. Steam Features Are Empty or Authentication Fails

A normal Playnite Steam library import does not automatically authenticate every Steam feature in Aniki Helper.

## Steam pages are empty

1. Open Aniki Helper settings in Desktop mode.
2. Open the Steam section.
3. Complete the Steam web login.
4. Save the settings.
5. Restart Playnite.
6. Open the affected page again and allow its first data load to complete.

Steam-dependent features can include:

- friends and presence;
- wishlist;
- personalized recommendations;
- owned-game information for friends;
- library events;
- some Store sections.

## Steam login shows a blank or white page

1. Check the internet connection.
2. Temporarily verify that the firewall or antivirus is not blocking Playnite.
3. Ensure that `Playnite.DesktopApp.exe` and `CefSharp.BrowserSubprocess.exe` are allowed to access the network.
4. Update the GPU driver.
5. Restart Playnite and try again.

## Steam API information is missing

Some functions can work through a web login, while others may require additional Steam API access depending on the current implementation and Steam's responses.

If Aniki Helper requests a Steam API key:

- enter it only in Aniki Helper's official settings;
- do not post it publicly;
- save and restart Playnite;
- retest the specific feature that required it.

## Friends or wishlist data suddenly stops updating

1. Reopen Aniki Helper's Steam settings.
2. Confirm that the login session is still valid.
3. Reauthenticate if necessary.
4. Clear only the relevant Steam cache if such an option is provided.
5. Do not reset unrelated Aniki Helper data.

> [!NOTE]
> Steam authentication and page availability can be affected by changes made by Steam. A function can temporarily stop working even when your local configuration has not changed.

---

# 13. Achievements Are Missing or Incorrect

## Nothing appears in achievement views

1. Confirm that **PlayniteAchievements** is installed and enabled.
2. Open its settings in Desktop mode.
3. Configure and authenticate the achievement providers you use.
4. Refresh the achievement data.
5. Verify that the affected game is correctly matched to the provider entry.
6. Restart Fullscreen mode.

## Only some games have achievements

Possible causes include:

- the platform is not supported or authenticated;
- the game is incorrectly matched;
- the game has no achievements on that platform;
- achievement refresh has not completed;
- the game or provider is excluded from summaries;
- the same title needs a provider override.

Open PlayniteAchievements' game options for the affected game and verify its provider association.

## Hidden achievements are not shown

Check both:

- the PlayniteAchievements setting for hidden achievements;
- the Aniki ReMake display option for the current view.

A theme cannot display data that the achievement plugin has not provided to it.

## Achievement notifications do not appear

1. Confirm that achievement notifications are enabled in the achievement plugin.
2. Confirm that the relevant Aniki notification option is enabled.
3. Launch the game from Playnite.
4. Keep Playnite and the achievement plugin running during the session.
5. Test with a newly unlocked achievement rather than an old cached unlock.

## Completion notification or current-game overlay view is missing

Some Aniki ReMake functions were announced as requiring **PlayniteAchievements 3.0**. The latest public PlayniteAchievements release may still be in the 2.x branch.

This means the normal achievement views can work while specific future integration features remain unavailable. Do not reinstall the theme repeatedly for a feature that requires an unreleased plugin version.

## Duplicated or conflicting achievement information

Avoid enabling several achievement providers or legacy Fullscreen companion plugins for the same purpose unless you understand their priority.

For the recommended modern setup, use **PlayniteAchievements** as the main achievement provider.

---

# 14. UniPlaySong Music Problems

## No music plays

1. Confirm that UniPlaySong is installed and enabled.
2. Open its settings and verify the selected audio output and volume.
3. Confirm that the current game has an assigned track.
4. Test the track from UniPlaySong in Desktop mode when possible.
5. Check the Windows volume mixer.
6. Restart Fullscreen mode.

## Music restarts when opening another theme window

1. Update Aniki ReMake, Aniki Helper, and UniPlaySong.
2. Confirm that you are not using both UniPlaySong and a legacy music plugin to control the same audio.
3. Review any view-specific `MediaElement` customization if you manually edited the theme.
4. Restore the original theme files to test whether the problem comes from a custom edit.

## Music continues over a trailer

The final behavior depends on:

- whether the trailer is automatically muted;
- whether the trailer was opened deliberately from the Details view;
- the ExtraMetadataLoader audio setting;
- UniPlaySong's pause behavior;
- Aniki ReMake's current view triggers.

Do not enable several independent “pause music during trailer” systems at the same time. Start with the recommended settings from the [Advanced Guide](Advanced-Guide#8-uniplaysong-integration), then adjust one option at a time.

## Music stops unexpectedly

Check whether:

- Night Mode or Mute was enabled;
- the Music Player was paused;
- a trailer or secondary media view took audio control;
- the output device changed;
- AudioSwitcher changed the Windows playback device.

## Old Playnite Sound Mod music is not detected

Use UniPlaySong's supported import or migration tools when available. Do not simply rename or move the complete old plugin data folder unless UniPlaySong documentation specifically instructs you to do so.

---

# 15. Screenshots or Captures Are Missing

Aniki Helper can use data from supported screenshot plugins, but those plugins must first know where your files are stored.

## Screenshot Visualizer

1. Open its settings in Desktop mode.
2. Configure the automatic launcher screenshot paths.
3. Configure a global path for manual captures if needed.
4. Use `{Name}` only where the plugin expects a game-name folder variable.
5. Associate additional folders with individual games when necessary.
6. Save and refresh the plugin data.

## Screenshot Utilities

1. Open its settings.
2. Confirm the capture folders and supported file types.
3. Confirm that captures are associated with the correct Playnite game.
4. Save and restart Playnite.

## Captures exist but do not appear in Aniki ReMake

1. Test the screenshot plugin's own view first.
2. If the captures do not appear there, fix the screenshot plugin before troubleshooting Aniki ReMake.
3. If they appear in the plugin but not in Aniki ReMake, update Aniki Helper and restart Fullscreen mode.
4. Confirm that you installed one supported screenshot plugin and did not leave a disabled or obsolete companion extension controlling the same view.

## Achievement screenshots are missing

Achievement screenshots or recordings depend on the achievement plugin's own capture settings and provider support. Confirm the capture exists on disk before troubleshooting its display in the theme.

---

# 16. Dynamic Colors Are Missing or Outdated

## Dynamic colors never activate

1. Open **Theme Customization**.
2. Confirm that a Dynamic Color mode is selected.
3. Open Aniki Helper settings.
4. Confirm that color extraction is enabled.
5. Verify that the game has a valid cover or background image.
6. Restart Fullscreen mode.

## Colors belong to an old background

1. Open Aniki Helper settings.
2. Reset the Dynamic Color cache.
3. Restart Fullscreen mode.
4. Allow Aniki Helper to rebuild the colors.

## Only some games use the default color

Check the affected game's artwork in Desktop mode:

1. Press **F3** on the game.
2. Open the **Media** tab.
3. Confirm that a real local cover or background is available.
4. Replace unusual, corrupted, or unsupported files with a normal PNG or JPG image.
5. Reset the color cache after changing many images.

## Pre-caching causes temporary stutter

Color pre-caching analyzes game artwork in advance. Let the process complete, or disable pre-caching on a low-end PC and allow colors to be generated only when needed.

---

# 17. Splash Screens Do Not Work

## No splash screen appears

1. Confirm that splash screens are enabled in Aniki Helper.
2. Open the Splash Screen Manager.
3. Confirm that the affected game has a valid assigned file or can use a global/source/platform splash.
4. Confirm that the game is launched from Playnite.
5. Save and restart Playnite.

## Wrong splash screen appears

Review the priority configuration in the Splash Screen Manager.

Aniki Helper can select splashes from several levels, such as:

- per game;
- source;
- platform;
- global.

A higher-priority assignment can override the file you expected to see.

Also check that the game's **Source** and **Platform** fields match the names used by the splash assignment.

## Video splash is black or silent

1. Test the video in Windows.
2. Check the Windows media components described in [Trailers or Login Videos Do Not Play](#7-trailers-or-login-videos-do-not-play).
3. Confirm that video sound is enabled in the splash settings.
4. Check the configured splash volume.
5. Test a common video format and codec.

## Splash closes too quickly

Increase the global minimum splash duration or set a custom minimum duration for the affected game.

## Random splash always shows the same file

Confirm that:

- several files are assigned to the same rule;
- random selection is enabled;
- one file has not been forced as the main splash.

---

# 18. In-Game Overlay Problems

## Overlay does not open

1. Confirm that Aniki Helper is enabled and updated.
2. Confirm that the Overlay feature is enabled in Theme Customization or Aniki Helper.
3. Check the configured controller shortcut.
4. Launch the game from Playnite.
5. Test the shortcut after the game has fully started.
6. Disable controller-mapping software temporarily.

## Overlay opens but cannot return to the game

1. Update Aniki Helper.
2. Confirm that the game is still running.
3. Test with game suspension disabled.
4. Check whether the game uses exclusive fullscreen and test borderless mode.
5. Disable third-party overlays temporarily.

## Return to Playnite does not work

Confirm that Playnite is still running and that it was not closed by another script or launcher action. Update Aniki Helper because overlay focus and minimized-Playnite behavior have received fixes in recent releases.

## Close Game does not close the correct process

Playnite must correctly track the running game. Review the game's Play Action and Tracking Mode as explained in [A Game Does Not Launch or Playtime Is Not Tracked](#21-a-game-does-not-launch-or-playtime-is-not-tracked).

## Game freezes or loses network connection when the overlay opens

Disable **Suspend game while overlay is open** for that game.

Some games, launchers, emulators, anti-cheat systems, or online titles do not tolerate process suspension correctly.

To exclude a game:

1. Open Playnite in Desktop mode.
2. Right-click the game.
3. Use the Aniki Helper option to exclude it from overlay suspension.

> [!WARNING]
> Suspension is optional and disabled by default in current Aniki Helper configurations. Do not enable it globally without testing the games you use most.

## Current-game achievements are missing in the overlay

Confirm that PlayniteAchievements is installed and has data for the running game. Some enhanced overlay achievement functions require a newer PlayniteAchievements integration than the current public release.

---

# 19. Statistics, Monthly Tracking, or News Are Incorrect

## Monthly playtime looks wrong

Aniki Helper calculates monthly activity from a stored snapshot.

Possible causes:

- the first snapshot was created after the month had started;
- store playtime was synchronized after the snapshot;
- game time was manually edited;
- a game was launched outside Playnite;
- games were hidden or excluded;
- the tracking data was reset.

To restart the current month:

1. Open Aniki Helper settings.
2. Find Monthly Tracking.
3. Select **Start fresh for this month**.
4. Restart Fullscreen mode.

> [!WARNING]
> Starting fresh replaces the current month's reference snapshot. Use it only when the current statistics are clearly incorrect.

## A game is missing from statistics

Check whether it is:

- hidden;
- excluded by a category or status setting;
- missing playtime;
- not launched through Playnite;
- duplicated under another library entry.

## Aniki News is empty

1. Open Aniki Helper settings.
2. Confirm that RSS scanning is enabled.
3. Remove the custom RSS URL temporarily to test the default feed.
4. Save the settings.
5. Clear the news cache.
6. Restart Fullscreen mode.

## A custom RSS feed does not work

The URL must point to a compatible RSS or Atom feed, not a normal webpage.

Test the feed in a browser or RSS reader. If the default Aniki feed works but the custom one does not, the custom source is incompatible or unavailable.

## Old news remains after changing the feed

Clear the news cache, save the settings, and reopen Fullscreen mode.

---

# 20. HowLongToBeat Text Is Cut

Long values that include hours and minutes can exceed the available space in some layouts.

Example:

```text
45h 48min
```

Use an hours-only format instead:

```text
46h
```

## Solution

1. Open Playnite in Desktop mode.
2. Open the HowLongToBeat settings.
3. Open the **Appearance** tab.
4. Enable the option to display time using hours only.
5. Restart Fullscreen mode.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5640afe4-ef14-4f0a-b5e9-17ad11bc1b55" alt="HowLongToBeat hours-only setting" width="50%" />
</p>

---

# 21. A Game Does Not Launch or Playtime Is Not Tracked

## Game launches outside Playnite but not from Playnite

1. Press **F3** on the game in Desktop mode.
2. Open the **Actions** tab.
3. Confirm that a valid action is marked as a **Play Action**.
4. Verify the executable path or URL.
5. Verify the arguments.
6. Set the Working Directory to the game's executable folder when the game requires it.

For library-managed games, confirm that the original store client is installed, updated, and authenticated.

## Game starts but Playnite immediately thinks it stopped

The Play Action's tracking configuration may not match the real game process.

Test another **Tracking Mode**:

- Default;
- Process;
- Original process;
- Folder;
- Process name.

Games that start through a launcher can require Folder or Process Name tracking because the original launcher process exits before the real game process starts.

Official documentation:

- [Playnite Game Actions and Tracking Modes](https://api.playnite.link/docs/manual/library/games/gameActions.html)
- [Playnite Games FAQ](https://api.playnite.link/docs/manual/library/games/faq.html)

## Playtime or game-stop features do not work

Launch the game from Playnite. Playnite does not normally detect games started directly from their executable or original launcher.

Incorrect running-game detection can also affect:

- playtime;
- game-start and game-stop scripts;
- Aniki splash screens;
- the in-game overlay;
- achievement-session functions;
- return-to-game and close-game actions.

---

# 22. Playnite Crashes or Does Not Start

## Start Playnite in Safe Mode

Safe Mode starts Playnite with third-party extensions disabled and the default theme.

Use one of these methods:

- **Main menu → Help → Restart in Safe Mode**;
- run `Safe Mode.bat` from Playnite's installation folder;
- start Playnite with the `--safestartup` argument.

## Interpret the result

- If Playnite works in Safe Mode, an extension or custom theme is probably causing the problem.
- If Playnite still crashes in Safe Mode, the problem may come from Playnite, damaged program files, Windows, the GPU driver, antivirus software, or another application.

## Find the conflicting add-on

1. Start normally in Desktop mode.
2. Disable recently installed or updated extensions.
3. Restart Playnite after each group of changes.
4. Re-enable extensions one at a time until the issue returns.
5. Test Aniki ReMake only after Aniki Helper and its essential dependencies are enabled.

## Reinstall Playnite program files

Reinstalling Playnite normally replaces the application files without deleting the user library data. However, create a backup first whenever Playnite can still start.

Official instructions:

- [Playnite Troubleshooting](https://api.playnite.link/docs/manual/gettingStarted/helpAndTroubleshooting/troubleshooting.html)
- [Playnite Safe Mode FAQ](https://api.playnite.link/docs/manual/gettingStarted/helpAndTroubleshooting/faq.html#what-is-safe-mode)

## Check third-party software

Applications known to cause conflicts can include:

- antivirus or security tools blocking Playnite files;
- GPU overlays;
- Nahimic or other audio-injection services;
- window-decoration tools;
- customized/debloated Windows installations;
- broken GPU drivers.

If Playnite closes without its own crash dialog, test after disabling these applications.

---

# 23. Problems After an Update

## Use the correct update order

1. Update Playnite.
2. Restart Playnite.
3. Update Aniki Helper and integrated plugins.
4. Restart Playnite.
5. Update Aniki ReMake.
6. Restart Fullscreen mode.

## Theme settings appear reset

Major releases can replace or migrate old settings systems. Check the release notes before restoring an old configuration file.

Do not copy old ThemeOptions data into the current Aniki Helper settings system.

## Custom icons, banners, sounds, or music disappeared

Files stored directly inside the installed theme folder can be overwritten by a theme update.

Use Aniki Helper's external custom folders whenever supported. Restore manually edited files only after confirming that their structure and filenames are still compatible with the new release.

## A view is broken after updating only one component

Check for a version mismatch between:

- Playnite;
- Aniki ReMake;
- Aniki Helper;
- ExtraMetadataLoader;
- PlayniteAchievements;
- UniPlaySong;
- screenshot plugins.

Install all pending updates and restart before reporting the issue.

## Clean reinstall of Aniki ReMake

Use a clean theme reinstall only when:

- theme files were manually edited;
- installation was interrupted;
- files are missing or corrupted;
- release notes specifically request it.

Steps:

1. Back up custom files.
2. Switch to another Fullscreen theme.
3. Uninstall Aniki ReMake from **F9 → Installed → Fullscreen Themes**.
4. Restart Playnite.
5. Install Aniki ReMake again from the Add-ons database.
6. Restart Playnite and select the theme.

Do not delete Aniki Helper data unless the issue has been specifically identified as corrupted plugin data.

---

# 24. Frequently Asked Questions

## Is Steam required to use Aniki ReMake?

No. Steam authentication is only required for Steam-dependent pages and features. You can browse and launch the rest of your Playnite library without connecting Steam to Aniki Helper.

## Is Aniki Helper optional?

No. Aniki Helper is the core companion plugin used by current Aniki ReMake versions.

## Are ExtraMetadataLoader and its Fullscreen helper required?

They are required for the complete logo and trailer experience. The exact result without them depends on the selected layout and enabled media options.

## Should I install Playnite Sound Mod?

It is no longer the recommended music solution for this guide. Use UniPlaySong for the current Aniki ReMake music integration. Aniki Helper provides the theme's interface sounds.

## Should I install Steam Friends Fullscreen?

Not for Aniki ReMake. Steam Friends functionality is integrated directly into current Aniki Helper versions. The standalone plugin may still be useful with other themes.

## Should I install both Screenshot Visualizer and Screenshot Utilities?

Usually no. Choose the screenshot plugin that best matches your capture workflow. Installing both is unnecessary unless you have a specific reason to maintain two separate capture systems.

## Can I edit files inside the theme folder?

Yes, but theme updates can overwrite them. Prefer external custom folders provided by Aniki Helper and keep a backup of every manual modification.

## Will reinstalling Playnite delete my library?

A normal reinstall of the Playnite application should not remove the separate user-data library, but you should still create a Playnite backup before reinstalling or moving data.

## Why does a feature work for another user but not for me?

Compare:

- Playnite version;
- Aniki ReMake and Aniki Helper versions;
- installed plugin versions;
- enabled providers;
- Steam authentication;
- the selected layout;
- game metadata and media;
- whether the feature requires a future plugin release.

## Why is the first navigation after an update slower?

Extensions may be rebuilding caches, scanning artwork, refreshing Steam information, loading achievements, or indexing screenshots. Let the initial operations finish, then restart Fullscreen mode and compare again.

## Where can I find the official Playnite troubleshooting documentation?

- [Playnite Troubleshooting](https://api.playnite.link/docs/manual/gettingStarted/helpAndTroubleshooting/troubleshooting.html)
- [Playnite FAQ](https://api.playnite.link/docs/manual/gettingStarted/helpAndTroubleshooting/faq.html)
- [Games FAQ](https://api.playnite.link/docs/manual/library/games/faq.html)

---

# Support

### [Playnite Discord](https://discord.gg/BrtABqe)

### [Aniki ReMake GitHub Issues](https://github.com/Mike-Aniki/Aniki-ReMake/issues)

### [Aniki Helper GitHub Issues](https://github.com/Mike-Aniki/AnikiHelper/issues)

### [Support Aniki ReMake on Ko-fi](https://ko-fi.com/W7W1Y9DRB)

---

### [Back to top](#aniki-remake--troubleshooting--faq)
