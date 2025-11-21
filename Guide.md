<div align="center">


<p align="center">
	<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Aniki.png?raw=true" alt="Aniki Logo" width="5%" />	
</p>

# **ANIKI REMAKE GUIDE**

 <p><strong>Support my work with a coffee</strong></p>
  <p>
    <a href="https://ko-fi.com/W7W1Y9DRB" target="_blank">
      <img src="https://storage.ko-fi.com/cdn/kofi5.png?v=3" alt="Buy me a coffee" width="150">
    </a>
  </p>

</div>

---

### Table of Contents
- [Installation & Setup](#installation--setup)
- [Add-ons Required by the Theme](#add-ons-required--by-the-theme)
- [Theme Configuration](#theme-configuration)
- [Media Setup (Logos, Trailers, Wallpapers)](#media-setup)
- [Plugin Configurations](#plugin-configurations)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Additional Resources](#additional-resources)
- [Support](#support)


<div align="center">

# **Installation & Setup**
</div>

### **First-Time Installation**
1. Open **Playnite** in desktop mode.  
2. Go to **Add-ons** > **Browse/Fullscreen**.  
3. Search for the **Aniki Remake** theme and click **Install**.

### **Updating from Older Versions**
If you're on a version older than **1.5.8**:  
1. Uninstall the current theme version.  
2. Reinstall the last version of the theme to ensure proper updates.



## **Add-ons required  by the theme**

To fully enjoy the theme, make sure you've installed the following add-ons(desktop mode)


### **Required Add-ons**
> - **[Theme Options](https://playnite.link/addons.html#ThemeOptions_904cbf3b-573f-48f8-9642-0a09d05c64ef)** *Provides additional customization options for the theme*  
> - **[Aniki Helper](https://playnite.link/addons.html#AnikiHelper_96a983a3-3f13-4dce-a474-4052b718bb52)** *Provides additional features and integrations for the theme*  
> - **[ExtraMetadataLoader](https://playnite.link/addons.html#ExtraMetadataLoader_705fdbca-e1fc-4004-b839-1d040b8b4429)** *Displays game trailers, logos, backgrounds, and more*  
> - **[ExtraMetadataLoader Fullscreen Helper](https://playnite.link/addons.html#Extra_Metadata_tools_2e0349ed-6da2-4095-9457-4c9fb544551e)** *Ensures full compatibility with ExtraMetadataLoader in fullscreen mode*

### **Recommended & Supported Add-ons**
> - **[SuccessStory](https://playnite.link/addons.html#playnite-successstory-plugin)** *Displays your game achievements*  
> - **[SuccessStoryFullscreenHelper](https://playnite.link/addons.html#SuccessStoryFullscreenHelper)** *Works with SuccessStory to display global achievement statistics — instead of per-game only*  
> - **[PlayniteSound Mod](https://playnite.link/addons.html#Playnite.Sounds.Mod.baf1744c-72f6-4bc1-92cc-474403b279fb)** *Custom game sounds and trailer playback management*  
> - **[NowPlaying](https://playnite.link/addons.html#NowPlaying_db4e7ade-57fb-426c-8392-60e2347a0209)** *Quickly return to or exit games directly from the Playnite interface*  
> - **[BackgroundChanger](https://playnite.link/addons.html#playnite-backgroundchanger-plugin)** *Randomizes covers and wallpapers*  
> - **[CheckDLC](https://playnite.link/addons.html#playnite-checkdlc-plugin)** *Displays information about available DLCs for each game*  
> - **[Screenshot Visualizer](https://playnite.link/addons.html#playnite-screenshotsvisualizer-plugin)** *Displays your screenshots and video captures*  
> - **[CustomFadeAnim](https://playnite.link/addons.html#CustomFadeAnim_155b27bc-6c8c-47dc-ae41-e74568b2fe9f)** *Custom Fade In/Out animations for background image in Playnite*

### **Metadata Sources recommended**
>- Use **IGN** or **Universal PSN Metadata** for square covers and character-themed wallpapers.

<div align="center">

# **Theme Configuration**

</div>

### **Theme Options**
To change aspects like the theme color, avatar, and username, you'll need the Theme Options add-on. This allows for easy customization without manually editing theme files. Follow these steps to get started:
>- Install the **Theme Options** add-on.  
>- Navigate to Playnite settings > **Theme Options** to access customization settings.
<p align="center">
	<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/ThemeOption01.png?raw=true" alt="Theme Options settings" width="40%" />
</p>

---

### **How to Access the Theme Folder**:
If you need to edit or explore the files of Aniki ReMake, here is the correct way to access the installation folder.

>- Open Playnite in Desktop Mode.
>- Press F9, or go to Main Menu → Add-ons.
>- Navigate to Installed → Fullscreen Theme → Aniki ReMake.
>- On the right panel, click the “Installation Folder” button.

This will open the directory where all theme files are stored.
**Note**: Every time the theme is updated, modified files are overwritten.
Make sure to keep a backup of any custom changes you make.

<p align="center">
	<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/InstallationFolder.png?raw=true" alt="Installation Folder" width="40%" />
</p>

---

### **Filter Icons / Source Icons / Platform Banners**:

**Filter Icons:**
Icons allow you to visually differentiate between various filters like "My Games" or "Favorites." Here’s how you can change them :
>- Go to the theme folder: **Icons/Filter**.
>- Replace `.png` files with your custom icons.  
>- Match the file names to the filters (e.g., `My Games.png`).
<p align="center">
	<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Filter.png?raw=true" alt="Filter icons" width="40%" />
</p>

**Source Icons**:
Source icons represent platforms like Steam or Epic Games. Here's how to update them:
>- Navigate to **Icons/Source** in the theme folder.  
>- Replace platform icons (e.g., `Steam.png`) with custom images.
<p align="center">
	<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Sourcesetting.png?raw=true" alt="Source icons" width="40%" />
</p>

**Platform Banners**  
The banners for the platforms are based on the source and the platform configured for a game. The display priority is as follows: first, it looks for a .png file for the source. If no .png is found, it will display the platform banner instead.

The linking is done using only the first source/platform listed. In other words, if a game has multiple platforms, only the first one in the list will be taken into account.

As for the source and filter icons, the platform must match the name used by the .png. the banner folder can be found here : **ThemeFolder/Icons/Banner**

---

### **Avatars**
The theme includes 38 default avatars, but you can freely use your own.

1. **Using your own avatar (recommended)**
This method keeps your avatar persistent across theme updates — you won’t lose it.

To set a custom avatar:

> Open Playnite in Desktop Mode
> Click the Playnite icon (Main menu) → Extensions → Extra Metadata → Themes → Set profile picture (first option)
> Select your .png file from your PC

If a profile picture is set through Extra Metadata, the theme will always use that one.
_This is the best method — nothing gets overwritten when you update the theme._

2. Replacing the theme’s built-in avatars (optional)
If you prefer replacing one of the 38 included avatars:

> Navigate to **Themes Option/3.Avatar** in the theme folder.
> Replace any .png file with your own (rename your file to match the avatar you want to overwrite).

_You will need to redo this after every theme update, since Playnite overwrites theme files._

**Priority rule**

If an avatar is set via Extra Metadata → Set profile picture, that avatar is displayed.
If not, the theme uses the avatar selected in Theme Options.

---

### **Navigation Sounds**
You can replace or disable the navigation sounds for a more personalized experience :
>- Open the theme folder: **Audio**.  
>- Replace existing audio files by renaming your files to match, or delete them to remove the sounds entirely.

---

### **Login Screen Background Music**
You can replace or disable background music on the login screen :
>- Open the Theme folder, and navigate to **Audio**.  
>- Rename your **.mp3** file **“AcceuilOST”** and replace the **AcceuilOST.mp3** file in the folder, or delete it to remove the music completely.

---

### **Game Status Customization**  
>- In desktop mode, click on playnite's icone in the top left-hand corner, then on Library/Library Manager (or with CTRL+W).  
>- In the list that appears, choose "completion statuses".
>- Here you can add or modify game statuses; if you don't want to display any statuses, simply delete all the statuses.
>- I advise you to create your own status, then you can modify the status of a game from fullscreen.

---
<div align="center">

# Media Setup

</div>

### **Games Backgrounds and covers:**

I recommend using square covers for games, combined with PlayStation Network (PSN) metadata. PlayStation screen backgrounds often place characters on the right, and this theme is designed around that layout.

Here’s how to set it up:

**In Desktop Mode:**

>- Open **Settings** from the Playnite icon at the top left.
>- Go to the **Metadata** tab and select **PSN Store** for both the **Cover** and **Background Image** options.
>- If you use multiple metadata sources, ensure PSN is at the top to prioritize it.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingMetadata.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingMetadata.png?raw=true" alt="Setting Metadata" width="40%">
  </a>
</p>

**Convert game covers to square format:**

>- Go to **Settings > Appearance > Grid View**.
>- Set the **Target Aspect Ratio** to **1:1** for square covers.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SquareCover.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SquareCover.png?raw=true" alt="Square Cover" width="40%">
  </a>
</p>


**Update metadata for all games:**

If you want to update all existing games with new metadata:

>- Open the Playnite menu and go to **Library > Download Metadata** (or use **CTRL+D**).
>- In the window that appears, select **All Games From Database** and uncheck **Only Missing Metadata**.
>- Click **Next**, and follow the prompts to download metadata from your chosen sources.


<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Allmetadata.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Allmetadata.png?raw=true" alt="Allmetadata" width="40%">
<a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/AllMetadata2.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/AllMetadata2.png?raw=true" alt="Allmetadata2" width="40%">
  </a>
</p>


---

### **Games Logos:**

Logos are an important part of the theme design. To set them up correctly:

>- Go to **Add-ons > Generic > Extra Metadata Loader > Logo Settings**.
>- Set the maximum width to **600** and the maximum height to **320**.
>- Check option "Download logos of newly added games on library update".

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingLogo.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SettingLogo.png?raw=true" alt="Setting Logo" width="40%">
  </a>
</p>

Note: To ensure that game logos work, you will need the ExtraMetadata Loader add-on.

**How to download logos :**

>- On Playnite desktop mode, select the games you want to download videos for via standard ways (Single right click, Ctrl+Click, Ctrl+A, Shift+Click), right click and select the menu item as shown in the image below.
>- Follow the instructions and wait for the logo to download.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SearchLogo.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/SearchLogo.png?raw=true" alt="Search Logo" width="40%">
  </a>
</p>

---

### **Games trailers:**
**Setup ExtraMetadata Loader**

>- On Playnite Desktop Mode, go to the extension settings page. It is located in MainMenu -> Add-ons... -> Extensions settings -> Generic -> Extra Metadata Loader.
>- Download the required files by clicking the buttons in the screenshot. The numbers indicate which button you have to click to download the file that contains the required file.
>- Extract the files in any location and click the "Browse..." buttons of each of the required files and select the file it asks you.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-Lite/blob/main/Images/extrametadata.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-Lite/blob/main/Images/extrametadata.png?raw=true" alt="extrametadata" width="40%">
  </a>
</p>

**How to download trailers :**

>- On Playnite desktop mode, select the games you want to download videos, right click and select the menu item as shown in the image below.
>- Follow the instructions and wait for the videos to download.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-Lite/blob/main/Images/DownloadVideo.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-Lite/blob/main/Images/DownloadVideo.png?raw=true" alt="extrametadata" width="40%">
  </a>
</p>

**Mute game trailers by default:**

To automatically mute trailers:

>- In desktop mode, go to **Add-ons > Extra Metadata Loader > Video Settings** and tick **Play videos initially without sound**.


**Ensure the trailer button works smoothly:**

>- In **Add-ons > Extra Metadata Loader > Video settings**, uncheck **Show video preview when video is not playing** to prevent playback issues.

**Important Settings for the Theme**  

Disable the “Pause music during video trailer” option in the plugin settings to avoid conflicts.

<p align="center">
  <a href="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/PlayniteSoundMod.png?raw=true">
    <img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/PlayniteSoundMod.png?raw=true" alt="PlayniteSoundMod" width="40%">
  </a>
</p>


<div align="center">

# **Plugin Configurations**
</div>

### **Playnite Sounds Mod:**

 _If you want to integrate game music into the theme, it’s essential to download "Playnite Sound Mod" instead of "Playnite Sound".
 Playnite Sound Mod by Artem Shpynov has replaced the older version with many improvements :_

>- YouTube search integration: You can now search for and download music directly from YouTube.
>- Music preview: Listen to music before downloading to make sure it’s what you want.
>- Batch downloading: No need to download music tracks one by one; you can download them in batches.
>- Automatic pause control: Music will automatically pause if a video, like a trailer, starts playing.
>- Additional advanced features for a much smoother and more enjoyable user experience.

**Important Setting for Using Playnite Sound Mod with Aniki Remake**

For Playnite Sound Mod to work perfectly with my theme, you need to disable the “Pause music during video trailer” option in the plugin settings. When enabled, this option can mistake certain videos, such as intros and background videos, as trailers and mute the music. My theme already uses its own triggers to handle music pausing, so this plugin setting is unnecessary and can cause conflicts.

Instructions :

>- Go to the settings for Playnite Sound Mod.
>- Disable the option “Pause music during video trailer.”

<p align="Center">
	<img align="top" src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/PlayniteSoundMod.png?raw=true" alt="Sublime's custom image" width="40%" />	
</p>

### **How to Install FFMPEG NORMALIZE For PlayniteSoundsMod**

_This automatically adjusts the sound level of the music to the same level for all song, to avoid one tune being too low and the next too high._

>- Install the latest python release from python.org
>- Open the Python installation folder and open "Scripts" folder (default path is C:\User\UserName\AppData\Local\Programs\Python\Python312\Scripts).
>- In the file explorer address bar, type "PowerShell".
>- In the window that opens, type ".\pip3 install ffmpeg-normalize" This will install ffmpeg_normalizer.exe in this folder.
>- Now in Playnite, PlayniteSoundMod Settings enter the path to ffmpeg-normalize.exe.
>- Check "Automatically normalize music when downloading".
>- Your ears will thank you

---

### **ScreenshotsVisualizer:**

 _Configure Screenshot Folders :_

>- In the plugin settings, click on the small buttons (1) to let the plugin automatically configure the screenshot folders for each launcher.
>- In Global screenshot path (2), specify the folder on your PC where your manual screenshots are stored. By adding {Name} at the end of the path, the plugin will search for folders named after each game.
>- You can also add multiple folders for a single game. Press the Add button (3) to open a window with a list of your games in Playnite.
>- Select your game, and it will appear in the main window. Then, click on Add Folder (4) as many times as needed and enter the path for each folder.

<p align="Center">
	<img align="top" src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/ScreenshotsVisualizer.png?raw=true" alt="Sublime's custom image" width="40%" />	
</p>

<div align="center">

# **Troubleshooting & FAQ**

</div>

### Theme blocked on startup (ThemeOptions Required)

If you launch Playnite in fullscreen and a full-screen message appears saying the theme can’t start, it means the **Theme Options** add-on is not installed.

<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Themeoptionmissing.png?raw=true" alt="ThemeOptions Missing Message" width="40%" />	

**How to fix**
1. Switch Playnite to **Desktop Mode**  
2. Go to **Add-ons → Browse → Generic**  
3. Search for **Theme Options** and click **Install**
4. Restart Playnite and relaunch the fullscreen mode

> The theme cannot function without this plugin, as it provides configuration data for colors, layout, and display logic.

---

### **Error message when launching the theme**

<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/WrongSettings.png?raw=true" alt="WrongSettings" width="40%" />	

If your layout settings are incorrect, the theme will **display a blocking message** asking you to adjust them.  
Simply follow the on-screen instructions to set the correct parameters — once applied, the theme will load normally. 
>- Adjust **Columns** and **Rows** according to the values shown on screen  
>- Make sure the **spacing** is not set too low (recommended: **30 or more**)

### **If you still get the error message even with the correct settings**

The theme only supports **Playnite’s built-in aspect ratio presets** in desktop mode:
> Square — DVD — Steam Vertical — Steam Banner — etc.

Custom or manually set ratios are **not supported** and may cause display issues.

<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/RatioCover.png?raw=true" alt="RatioCover" width="40%" />	

---

### **No background is showing on the main view**

If no background is showing on the main view, make sure you have enabled the "show background image on main screen" option_
>- Go to **Settings/Visual** in fullscreen mode
>- Enabled option "show background image on main screen"

<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/ShowBackground.png?raw=true" alt="ShowBackground" width="40%" />	

---

### **Video not working (No background on login screen)**

If your login screen or trailer videos do not play in Playnite, it’s usually because your Windows system does **not include the Media Foundation codecs** required by Playnite’s video player. This is common on **Windows “N” editions** or **Lite/custom builds** where Windows Media Player components were removed.

**How to install the Media Feature Pack** 
> 1. Open **Windows Settings** 
> 2. Go to **System → Optional features** 
> 3. Click **View features** (or *Add a feature*) 
> 4. In the search box, type **Media Feature Pack** 
> 5. Select it, click **Install**, then **Restart your PC** 

Without restarting, Playnite will still not detect the new media components. 

**Notes** : 
- If you’re using a **Lite** Windows version, it may require reinstalling the **Media Foundation framework** manually. 
- Once installed, video playback (login backgrounds, trailers, etc.) should work normally in Playnite. 

[Media Feature Pack for Windows N versions (Microsoft Support)](https://support.microsoft.com/en-us/topic/media-feature-pack-for-windows-n-editions-1e4e5f2b-e3d6-0a55-2b66-c26c1c6b7f26)

---

### **Logos not showing up**

If your game logos aren’t appearing, it usually means that the **ExtraMetadata Loader** plugin isn’t properly configured or the logo files are missing.

1. In Desktop Mode, go to  
   **Main Menu → Add-ons → Generic → Extra Metadata Loader → Logo Settings**
2. Check the option  
   **“Download logos of newly added games on library update”**
3. Set the **maximum width** to `600` and the **maximum height** to `320`
4. Logos should be saved in  
   `...\Playnite\ExtraMetadata\games\<GameID>\Logo.png`

New game logos will now be downloaded automatically.
If a logo wasn’t downloaded automatically, right-click the game → ExtraMetadata → Logos to download it manually.

<img src="https://github.com/Mike-Aniki/Aniki-ReMake/blob/main/Images/Extrametadalogo.png?raw=true" alt="Extrametada Logo" width="40%" />	

---

### **Dynamic Colors not working**

The **Dynamic Colors** feature uses each game’s `background.png` (or `cover.png` if no background is available) to extract the dominant color — while ignoring skin tones and overly bright areas.  
If no `.png` file is present, the color will not update.

**How it works**
- The Aniki Helper plugin scans the game’s **ExtraMetadata** folder:  
  `...\Playnite\ExtraMetadata\games\<GameID>\background.png`
- If no `.png` or `.jpg` is found, the theme falls back to the default color.
- Currently, only **.png** and **.jpg** are supported — other formats (like `.webp`) are ignored.

**Known issue with Xbox Metadata**
The **Xbox Store** metadata scraper sometimes downloads unknown or GUID-named files instead of `.png/.jpg`, preventing color detection.

**How to fix**
1. In **Desktop Mode**, edit a game → **Media tab** → click **Open folder**  
2. Check that the background image is a `.png` or `.jpg`
3. If it’s not, delete the incorrect file and re-download metadata from another source (e.g., **IGDB**, **Steam**, or **PlayStation Store**)

> If your metadata files have strange names like `GUID.GUID` and no extension, they come from the Xbox Store scraper.  
> These files prevent the Dynamic Color engine from detecting the image format.

<div align="center">

# **Additional Resources**

</div>

- [**Filters**](https://api.playnite.link/docs/manual/features/filtersAndFiltersPresets.html)
- [**Extensions**](https://api.playnite.link/docs/manual/features/extensionsSupport/installingExtensions.html)
- [**Adding games**](https://api.playnite.link/docs/manual/library/games/addingGames.html)
- [**Removing games**](https://api.playnite.link/docs/manual/library/games/removingGames.html)
- [**Metadata**](https://api.playnite.link/docs/manual/library/games/metadata.html#updating-game-metadata)
- [**Library manager**](https://api.playnite.link/docs/manual/library/libraryManager.html)
- [**Backup**](https://api.playnite.link/docs/manual/library/backup.html)
- [**FAQ**](https://api.playnite.link/docs/manual/library/games/faq.html)

---
<div align="center">

# **Support**

</div>

### [**Support me on Ko-fi**](https://ko-fi.com/W7W1Y9DRB)


### [**Discord**](https://discord.gg/vgwVCxZf)



### [Back to top](#aniki-remake-guide)
