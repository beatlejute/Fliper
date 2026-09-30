# Fliper

<p align="center">
  <img src="icon.ico" alt="Fliper Logo" width="128" height="128">
</p>

<p align="center">
  <strong>A lightweight Windows utility that fixes text typed in the wrong keyboard layout or with Caps Lock on</strong>
</p>

<p align="center">
  Universal keyboard layout & case converter supporting 37 languages • Version 1.2.1
</p>

---

## ✨ Features

- 🌍 **37 keyboard layouts** — Supports Latin, Cyrillic, Greek, Arabic, Hebrew, Georgian scripts
- 🔄 **Auto-detection** — Automatically detects conversion direction based on text content
- 🔠 **Case flip** — Fixes text typed with Caps Lock on (`pRIVET` → `Privet`) and switches Caps Lock off
- ⌨️ **Customizable hotkeys** — Defaults: `Ctrl+Home` (layout), `Ctrl+Alt+Home` (case), fully configurable
- 📋 **Clipboard preservation** — Your clipboard content remains intact after conversion
- 🚀 **Start with Windows** — Optional autorun at system startup
- ⚙️ **System tray integration** — Simple settings interface accessible from tray icon
- 🌐 **Multilingual UI** — Interface available in 40 languages
- 🪶 **Lightweight** — Minimal resource usage, runs silently in the background

## 📸 Screenshots

<p align="center">
  <img src="screenshots/settings.jpg" alt="Fliper Settings Window" width="240">
  &nbsp;&nbsp;&nbsp;
  <img src="screenshots/about.jpg" alt="Fliper About Window" width="240">
</p>

<p align="center">
  <em>Settings window</em> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <em>About window</em>
</p>

## 🎯 Use Case

Ever typed a whole sentence only to realize your keyboard was in the wrong layout — or that Caps Lock was on?

```
Ghbdtn vbh!  →  Привет мир!     (Ctrl+Home)
Руддщ цщкдв! →  Hello world!    (Ctrl+Home)

пРИВЕТ МИР!  →  Привет мир!     (Ctrl+Alt+Home)
hELLO WORLD! →  Hello world!    (Ctrl+Alt+Home)
```

Fliper fixes this instantly — just select the text and press the hotkey.

## 📦 Installation

### Option 1: Run the Script (requires AutoHotkey v2)

1. Install [AutoHotkey v2](https://www.autohotkey.com/)
2. Run `Fliper.ahk`

### Option 2: Use Pre-compiled Executable

1. Download `Fliper.exe` from [Releases](../../releases)
2. Run `Fliper.exe`

### Option 3: Compile from Source

```cmd
"C:\Program Files\AutoHotkey\Compiler\Ahk2Exe.exe" /in Fliper.ahk /out Fliper.exe
```

## 🚀 Usage

1. **Select** the text typed in the wrong layout or with Caps Lock on
2. **Press** the hotkey — `Ctrl+Home` to convert the layout, `Ctrl+Alt+Home` to flip the case
3. **Done!** — Text is automatically converted and replaced

The case hotkey inverts every letter (`hELLO` → `Hello`), so pressing it again restores the original. If Caps Lock was on, Fliper switches it off so you can keep typing normally.

## ⚙️ Configuration

Access settings by:
- **Double-clicking** the tray icon, or
- **Right-clicking** the tray icon → "Settings"

### Available Settings

| Setting | Description |
|---------|-------------|
| **Layout hotkey** | Keyboard shortcut for layout conversion |
| **Case hotkey** | Keyboard shortcut for case flipping |
| **Autorun** | Enable/disable automatic startup with Windows |
| **Language** | Select interface language (40 languages available) |

Settings are stored in `%AppData%\Fliper\settings.ini`

## 📁 Project Structure

```
Fliper/
├── Fliper.ahk       # Main script (AutoHotkey v2)
├── Fliper.exe       # Compiled executable
├── icon.ico         # Application icon
├── screenshots/     # Application screenshots
│   ├── settings.jpg # Settings window
│   └── about.jpg    # About window
└── README.md        # Documentation
```

## 💻 System Requirements

- **OS:** Windows 10 / 11
- **Runtime:** [AutoHotkey v2](https://www.autohotkey.com/) (only required for running `.ahk` file)

## 🌍 Supported Keyboard Layouts

Fliper supports **37 keyboard layouts** across 6 writing systems:

### Latin (23 layouts)
| Language | Code | Layout |
|----------|------|--------|
| English (US) | `en` | QWERTY |
| English (UK) | `en-gb` | QWERTY |
| French | `fr` | AZERTY |
| German | `de` | QWERTZ |
| Italian | `it` | QWERTY |
| Spanish | `es` | QWERTY |
| Portuguese (Brazil) | `pt-br` | QWERTY (ABNT2) |
| Portuguese (European) | `pt` | QWERTY |
| Dutch | `nl` | QWERTY |
| Polish | `pl` | Programmers |
| Czech | `cs` | QWERTZ |
| Slovak | `sk` | QWERTZ |
| Slovenian | `sl` | QWERTZ |
| Hungarian | `hu` | QWERTZ |
| Romanian | `ro` | Standard |
| Croatian | `hr` | QWERTZ |
| Finnish | `fi` | QWERTY |
| Swedish | `sv` | QWERTY |
| Norwegian | `no` | QWERTY |
| Danish | `da` | QWERTY |
| Icelandic | `is` | QWERTY |
| Turkish | `tr` | Q |

### Cyrillic (10 layouts)
| Language | Code | Script |
|----------|------|--------|
| Russian | `ru` | ЙЦУКЕН |
| Ukrainian | `uk` | Cyrillic |
| Belarusian | `be` | Cyrillic |
| Kazakh | `kk` | Cyrillic |
| Kyrgyz | `ky` | Cyrillic |
| Tajik | `tg` | Cyrillic |
| Uzbek | `uz` | Cyrillic |
| Serbian | `sr` | Cyrillic |
| Bulgarian | `bg` | Phonetic |
| Macedonian | `mk` | Cyrillic |

### Greek (1 layout)
| Language | Code |
|----------|------|
| Greek | `el` |

### Arabic Script (2 layouts)
| Language | Code |
|----------|------|
| Arabic | `ar` |
| Persian (Farsi) | `fa` |

### Hebrew (1 layout)
| Language | Code |
|----------|------|
| Hebrew | `he` |

### Georgian (1 layout)
| Language | Code |
|----------|------|
| Georgian | `ka` |

> **Note:** Fliper automatically detects installed keyboard layouts in your Windows system and enables conversion only between those you have configured.

## 🌐 Interface Languages

The application interface is available in **40 languages**:

| Category | Languages |
|----------|-----------|
| **Western European** | English, German, French, Spanish, Portuguese, Italian, Dutch |
| **Nordic** | Swedish, Norwegian, Danish, Finnish, Icelandic |
| **Central European** | Polish, Czech, Slovak, Slovenian, Hungarian, Romanian, Croatian |
| **Slavic (Cyrillic)** | Russian, Ukrainian, Belarusian, Bulgarian, Serbian, Macedonian |
| **Central Asian** | Kazakh, Kyrgyz, Tajik, Uzbek |
| **Other** | Turkish, Greek, Arabic, Hebrew, Persian, Georgian |
| **East Asian** | Japanese, Korean, Chinese |
| **Southeast Asian** | Thai, Vietnamese |

## 🔧 How It Works

1. Captures selected text via clipboard
2. Analyzes character composition to detect current layout (Latin, Cyrillic, Greek, Arabic, etc.)
3. Maps each character using positional keyboard correspondence tables — or inverts its case for the case hotkey
4. Replaces the selection with converted text
5. Restores original clipboard content

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  Made with ❤️ for multilingual typists worldwide
</p>