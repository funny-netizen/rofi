# Rofi Dotfiles - 2K Resolution Fork

> **Original:** [adi1090x/rofi](https://github.com/adi1090x/rofi)

A fork of [adi1090x/rofi](https://github.com/adi1090x/rofi) optimized for **2K resolution** displays.

## 📋 Overview

This is a personal fork of the original Rofi theme collection, adapted for **2K resolution** (2560x1440 or similar) displays. The original repository is designed for **1080p** (1920x1080) resolution.

## 🎯 Purpose

The original themes work on 1080p displays, but may appear too small or cramped on 2K monitors. This fork allows you to:

- **Adjust DPI** settings for better scaling
- **Modify margins and padding** to fit 2K resolution
- **Customize font sizes** for higher resolution displays
- **Fine-tune window dimensions** for larger screens

## 📁 Structure

```
.
├── .config/rofi/
│   ├── applets/          # Widget applets (battery, volume, etc.)
│   ├── colors/           # Color schemes (16 themes)
│   ├── images/           # Background images
│   ├── launchers/        # Launcher themes (7 types, 15 styles each)
│   ├── powermenu/        # Power menu themes (6 types, 10 styles each)
│   ├── scripts/          # Quick access scripts
│   └── config.rasi       # Main configuration
├── README.md
└── .git
```

## 🛠️ Customization for 2K Resolution

### 1. Adjust DPI in `config.rasi`

Edit `~/.config/rofi/config.rasi`:

```rasi
dpi: 144;  # Default is 120, increase for 2K (144-192 recommended)
```

### 2. Modify Launcher Window Size

Edit `~/.config/rofi/launchers/type-X/launcher.sh`:

```bash
# Change window width for 2K displays
rofi \
    -width 800 \  # Increase from 400 (1080p) to 800 (2K)
    -theme ${dir}/${theme}.rasi
```

### 3. Adjust Margins in Style Files

Edit `~/.config/rofi/launchers/type-X/style-X.rasi`:

```rasi
// Increase margins for 2K
window {
    width: 900px;      // Increase from 480px
    height: 600px;     // Increase from 320px
    margin: 20px;      // Increase from 0px
}
```

### 4. Font Size Scaling

To scale all fonts by 1.33x for 2K:

```rasi
// In style files, find font.pixelSize and multiply by 1.33
font {
    family: "JetBrains Mono Nerd Font";
    pixel_size: 18 * 1.33;  // e.g., 24px instead of 18px
}
```

## 🎨 Usage

### Launchers

- **Type 1-7**: Different layouts for applications
- **Styles 1-15**: Various visual themes per type

### Applets

- **Apps**: Application launcher
- **Battery**: Battery status
- **Brightness**: Screen brightness control
- **Volume**: Audio volume control
- **MPD**: Music player control
- **Powermenu**: System power options
- **Quicklinks**: Website bookmarks
- **Screenshot**: Screenshot tool

### Powermenus

- **Type 1-6**: Different power menu layouts
- **Styles 1-10**: Various visual themes

## 🚀 Installation

```bash
# Clone or copy this repository
cp -r /path/to/rofi ~/.config/

# Adjust DPI for 2K resolution
echo "dpi: 144;" >> ~/.config/rofi/config.rasi

# Adjust launcher width
# Edit ~/.config/rofi/launchers/type-1/launcher.sh
# Change -width 400 to -width 800
```

## 📝 Tips for 2K Resolution

1. **DPI Scaling**: Set `dpi: 144` in `config.rasi` for 2K (2560x1440)
2. **Window Width**: Increase launcher width from 400px to 800px
3. **Font Sizes**: Multiply font sizes by 1.33x
4. **Margins**: Add 20-40px margins to prevent content touching edges
5. **Test**: Try different styles and adjust until it looks good

## 🙏 Credits

- **Original Author**: [Aditya Shakya (adi1090x)](https://github.com/adi1090x)
- **Fork Purpose**: Adapted for 2K resolution displays
- **License**: See LICENSE file

## 📄 License

GPL-3.0-or-later

This fork is licensed under the GNU General Public License v3.0 or later.

---

**Note**: This is a personal fork for 2K resolution. Feel free to fork and modify it further for your specific display needs!
