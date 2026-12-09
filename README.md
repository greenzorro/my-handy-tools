# my-handy-tools

Automated software deployment toolkit for Windows (winget) and macOS (Homebrew). Manages app lists, generates docs, and provides smart package control.

For Windows users: Press Win+R, type "powershell", then copy-paste commands of chosen apps to install.

For Mac users: Press Command+Space, type "Terminal", hit Enter, paste this command in Terminal to install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`, then copy-paste commands of chosen apps to install.

For advanced users: Fork this repo, consult AI about notes.md to understand advanced scripts.

## Windows

### OS Enhancements

**DiskGenius**

Disk management and recovery tool.

```powershell
winget install Eassos.DiskGenius
```

**QuickLook**

File preview by pressing spacebar, bringing macOS QuickLook functionality to Windows.

```powershell
winget install QL-Win.QuickLook
```

**Everything**

File search tool.

```powershell
winget install voidtools.Everything
```

**Ueli**

Launcher that requires some habit change, but becomes a productivity powerhouse once accustomed.

```powershell
winget install OliverSchwendener.ueli
```

### File & Software Management

**Geek Uninstaller**

Uninstaller and cleanup tool.

```powershell
winget install GeekUninstaller.GeekUninstaller
```

**Google Drive**

Cloud drive and sync tool.

```powershell
winget install Google.GoogleDrive
```

**Resilio Sync**

P2P sync tool, no cloud storage.

> Manual install: [https://www.resilio.com/sync/](https://www.resilio.com/sync/)

**7-Zip**

File compression and extraction tool.

```powershell
winget install 7zip.7zip
```

**aria2**

CLI download manager with multi-connection acceleration and BitTorrent support.

```powershell
winget install aria2.aria2
```

### Daily Use

**Google Antigravity**

AI agent.

```powershell
winget install Google.Antigravity
```

**Google Chrome**

Browser.

```powershell
winget install Google.Chrome.EXE
```

**agent-browser**

Browser automation CLI for AI agents.

> Manual install: [https://agent-browser.dev/introduction](https://agent-browser.dev/introduction)

**Obsidian**

Notes and personal library.

```powershell
winget install Obsidian.Obsidian
```

**Wechat Input Method**

Input Method

```powershell
winget install Tencent.WeType
```

**Kuaitie**

Clipboard sync tool with mobile device support.

> Manual install: [https://kuaitie.cloud/](https://kuaitie.cloud/)

**ShareX**

Screenshot and screen recording tool with extensive shortcuts, supports scrolling capture, local highlighting, step annotation. Includes utilities: image stitching, splitting, adding borders to screenshots.

```powershell
winget install ShareX.ShareX
```

**Baimiao**

Screenshot OCR tool with high accuracy for Chinese text recognition.

```powershell
winget install Uzero.ScanScan
```

**VLC Media Player**

Local multimedia player supporting a wide range of formats.

```powershell
winget install VideoLAN.VLC
```

**Calibre**

E-book management tool.

```powershell
winget install calibre.calibre
```

**Eudic Dictionary**

Dictionary software.

```powershell
winget install EuSoft.Eudic
```

**WeChat**

Dominant Chinese IM.

```powershell
winget install Tencent.WeChat
```

### Production Tools

**Sublime Text**

Text editor.

```powershell
winget install SublimeHQ.SublimeText.4
```

**LibreOffice**

Free and open-source office suite, alternative to Microsoft Office.

```powershell
winget install TheDocumentFoundation.LibreOffice
```

**GIMP 3.0**

Lightweight image processing, free alternative to Photoshop. Complete basic features, fast startup, convenient for quick tasks like resizing. Can change tool shortcuts to Photoshop style.

```powershell
winget install GIMP.GIMP.3
```

**Inkscape**

Vector graphics tool, free alternative to Illustrator. Opens .ai files with good fidelity, sufficient for downloading assets and saving as images.

```powershell
winget install Inkscape.Inkscape
```

**CaesiumCLT**

CLI image compression tool.

```powershell
winget install SaeraSoft.CaesiumCLT
```

**Collagelt**

Collage tool for quickly creating photo walls and mood boards. Free version has watermark.

> Manual install: [https://www.collageitfree.com/](https://www.collageitfree.com/)

**FFmpeg**

CLI multimedia framework for audio and video processing.

```powershell
winget install Gyan.FFmpeg
```


## Mac

App Store entries install through `mas`; install the CLI once:

```bash
brew install mas
```

### OS Enhancements

**hiddenbar**

Menu bar icon management tool that hides infrequently used icons.

```bash
brew install --cask hiddenbar
```

**hyperswitch**

Task switcher more flexible and accurate than macOS built-in switching.

> Manual install: [https://bahoom.com/hyperswitch](https://bahoom.com/hyperswitch)

**raycast**

Launcher that requires some habit change, but becomes a productivity powerhouse once accustomed.

```bash
brew install --cask raycast
```

### File & Software Management

**appcleaner**

Uninstaller and cleanup tool.

```bash
brew install --cask appcleaner
```

**google-drive**

Cloud drive and sync tool.

```bash
brew install --cask google-drive
```

**resilio-sync**

P2P sync tool, no cloud storage.

```bash
brew install --cask resilio-sync
```

**aria2**

CLI download manager with multi-connection acceleration and BitTorrent support.

```bash
brew install aria2
```

### Daily Use

**antigravity**

AI agent.

```bash
brew install --cask antigravity
```

**google-chrome**

Browser.

```bash
brew install --cask google-chrome
```

**agent-browser**

Browser automation CLI for AI agents.

```bash
brew install agent-browser
```

**obsidian**

Notes and personal library.

```bash
brew install --cask obsidian
```

**wetype**

Input Method.

```bash
brew install --cask wetype
```

**kuaitie**

Clipboard sync tool with mobile device support.

```bash
brew install --cask kuaitie
```

**Xnip**

Screenshot tool supporting scrolling capture, local highlighting, step annotation.

```bash
mas install 1221250572
```

**baimiao**

Screenshot OCR tool with high accuracy for Chinese text recognition.

> Manual install: [https://baimiao.uzero.cn/](https://baimiao.uzero.cn/)

**vlc**

Local multimedia player supporting a wide range of formats.

```bash
brew install --cask vlc
```

**calibre**

E-book management tool.

```bash
brew install --cask calibre
```

**eudic**

Dictionary software.

```bash
brew install --cask eudic
```

**wechat**

Dominant Chinese IM.

```bash
brew install --cask wechat
```

**Friendly Streaming**

borderless, shadowless - you can imagine what it's used for

```bash
mas install 553245401
```

### Production Tools

**sublime-text**

Text editor.

```bash
brew install --cask sublime-text
```

**libreoffice**

Free and open-source office suite, alternative to Microsoft Office.

```bash
brew install --cask libreoffice
```

**gimp**

Lightweight image processing, free alternative to Photoshop. Complete basic features, fast startup, convenient for quick tasks like resizing. Can change tool shortcuts to Photoshop style.

```bash
brew install --cask gimp
```

**inkscape**

Vector graphics tool, free alternative to Illustrator. Opens .ai files with good fidelity, sufficient for downloading assets and saving as images.

```bash
brew install --cask inkscape
```

**caesiumclt**

CLI image compression tool.

```bash
brew install caesiumclt
```

**拼贴精灵3 精简版**

CollageIt 3 Free - Collage tool for quickly creating photo walls and mood boards. Free version has watermark.

```bash
mas install 675540049
```

**ffmpeg**

CLI multimedia framework for audio and video processing.

```bash
brew install ffmpeg
```


---

Created by [Victor42](https://victor42.work/) & [Agent Vik](https://github.com/agent-vik/about-me)
