# HideMusic

A Symbian S60 application for managing music folder visibility to improve Music Player startup performance.

## Background

The built-in Music Player on Symbian S60 devices (particularly the original Nokia N-Gage) would scan every folder in the MMC (memory card) for music files during startup. This scanning process was extremely slow and could take several minutes to complete.

HideMusic solves this problem by allowing you to selectively hide music folders from the file system. This way, the Music Player only scans the folders containing music you want to listen to at a given moment, resulting in much faster startup times.

## How It Works

The application:
1. Scans the `E:\Music\` directory on your device
2. Displays all subdirectories in a list with checkboxes
3. Lets you select which folders should remain visible
4. Hides (using the hidden file attribute) all unselected folders

When you open the Music Player after using HideMusic, it will only scan the visible folders, starting up much more quickly.

## Features

- **Mark/Unmark All**: Quickly select or deselect all music folders
- **Invert Selection**: Flip the current selection
- **Apply**: Hide all unmarked folders with a single action
- Automatic application of changes on exit

## Usage

1. Launch HideMusic on your Symbian S60 device
2. You'll see a list of all folders in `E:\Music\`
3. Check the folders you want to keep visible (and scanned by Music Player)
4. Use the menu options:
   - **Mark All**: Select all folders
   - **Unmark All**: Deselect all folders
   - **Invert Selection**: Reverse current selection
   - **Apply**: Hide unmarked folders
5. Exit the application - changes are automatically applied

## Screenshots

![HideMusic Main Screen](screenshots/screenshot1.jpg)
*Main screen showing folder selection*

![HideMusic Menu](screenshots/screenshot2.jpg)
*Application menu with options*

> **Note**: Screenshot files are not yet included in this repository. To add them:
> - Download from: https://1drv.ms/i/c/7a27777ba51b6978/IQB4aRule3cnIIB6LiUAAAAAAalI-HxYR-KUjUUkiPoEXu4?e=eMHlsc
> - Download from: https://1drv.ms/i/c/7a27777ba51b6978/IQB4aRule3cnIIB6LSUAAAAAAXEPLAOJO8HhJ4lDuVk-uQ0?e=bHglOW
> - Save them to the `screenshots/` directory as `screenshot1.jpg` and `screenshot2.jpg`

## Building from Source

### Prerequisites

This application was built for Symbian S60 (Series 60) platform, version 0.9, which was used on early Nokia devices like the N-Gage.

To build this application, you would need:

1. **Symbian S60 SDK**: The original Nokia/Symbian S60 SDK (version 0.9 or compatible)
   - Note: These SDKs are no longer officially available from Nokia/Symbian
   - Historical SDKs might be found through archive sources or developer communities

2. **Development Environment**:
   - Windows-based development environment (Symbian development was Windows-only)
   - Metrowerks CodeWarrior or similar IDE that supported Symbian development
   - Alternatively, command-line build tools that came with the SDK

### Build Instructions

If you have the Symbian S60 SDK installed:

1. Navigate to the `group` directory:
   ```
   cd group
   ```

2. Build the project using the build system:
   ```
   bldmake bldfiles
   abld build armi urel
   ```

3. Create the installation package:
   ```
   makesis Hidemusic.pkg
   ```

This will create a `.sis` installation file that can be transferred to your Symbian device.

### Project Structure

```
HideMusic/
├── inc/              # Header files
│   ├── HideMusicApp.h
│   ├── HideMusicAppUi.h
│   ├── HideMusicContainer.h
│   └── HideMusicDocument.h
├── src/              # Source files
│   ├── HideMusicApp.cpp
│   ├── HideMusicAppUi.cpp
│   ├── HideMusicContainer.cpp
│   └── HideMusicDocument.cpp
├── group/            # Build configuration
│   ├── HideMusic.mmp
│   ├── Hidemusic.pkg
│   ├── bld.inf
│   └── ABLD.BAT
├── data/             # Resource files
│   ├── HideMusic.rss
│   └── HideMusic_caption.rss
├── aif/              # Application icon resources
│   └── HideMusicaif.rss
└── install/          # Installation package definition
    └── HideMusic.pkg
```

## Technical Details

- **Target Platform**: Symbian S60 v0.9
- **Programming Language**: C++ (Symbian C++)
- **Target Path**: `\system\apps\HideMusic`
- **UID**: `0x0481A49D`
- **Music Folder**: Hard-coded to scan `E:\Music\` directory

## Limitations

- Only works with folders in `E:\Music\` directory
- Maximum of 255 folders supported
- Requires manual re-selection of folders if you want to change what's visible

## Historical Context

This application was created on April 4, 2005, during the era of Symbian OS and Nokia's dominance in the mobile phone market. The original Nokia N-Gage, released in 2003, was one of the devices that would benefit from this application.

Building and running this application today would require:
- Access to historical Symbian SDKs (no longer officially distributed)
- A compatible Symbian device or emulator
- Knowledge of the legacy Symbian development ecosystem

## Credits

Created by Sergio Padrino Recio (sergiou87)  
Special thanks to chili_fi!

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
