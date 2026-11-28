<div align="center">

<a href="https://ratlabs.tech"><img src="https://raw.githubusercontent.com/labrat-0/RatScale/main/.github/ratlabs-banner.svg?v=202611281514" alt="RatLabs · RatScale" width="100%"></a>

![javascript](https://img.shields.io/badge/javascript-extension-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b&logo=javascript&logoColor=7aa2f7)
![sizes](https://img.shields.io/badge/sizes-16_to_1024_px-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)
![license](https://img.shields.io/badge/license-MIT-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)
[![ratlabs](https://img.shields.io/badge/ratlabs-lab-24283b?style=for-the-badge&labelColor=1a1b26&color=24283b)](https://ratlabs.tech)

</div>

# >>
## Take it and pick apart :)


<div align="center">
  
![RatScale Screenshot](https://github.com/labrat-0/RatScale_1.1.0/blob/main/icons/icon_120x120.png)
</div>
<div align="center">
  


A modern browser extension for developers, designers, and app creators to quickly generate complete icon sets for their applications, extensions, and websites.


## 🚀 Features

- ⚡ **Instant Icon Generation**: Resize images into 14 standard icon sizes from 16×16 to 1024×1024
- 📦 **One-Click Export**: Package all sizes as a ready-to-use ZIP file
- 🎨 **Modern UI**: Clean, intuitive interface with smooth animations
- 💻 **Cross-Browser Compatible**: Works on Chrome, Edge, and other Chromium-based browsers
- 🎯 **Platform Targeting**: Generate icons specifically for Android, iOS, Windows, macOS, Chrome, Firefox, and PWA platforms

## 📋 Included Icon Sizes

RatScale automatically generates the following icon sizes for comprehensive platform coverage:

- 16×16 - Favicons, browser tabs
- 32×32 - Windows desktop icons
- 48×48 - Application icons
- 64×64 - Windows/macOS dock icons
- 72×72 - Android launcher icons
- 96×96 - Google TV icons
- 128×128 - macOS app icons
- 144×144 - Android/Microsoft Store icons
- 152×152 - iOS/iPad touch icons
- 192×192 - Progressive Web App icons
- 256×256 - Windows high-res icons
- 384×384 - Android splash screens
- 512×512 - Play Store listing icons
- 1024×1024 - App Store submission

## 🔧 Installation

### Chrome Web Store (Recommended)

1. Visit the [Chrome Web Store page](https://chrome.google.com/webstore/detail/ratscale-by-ratlabs/coming-soon)
2. Click "Add to Chrome"
3. The extension icon will appear in your browser toolbar

### Microsoft Edge Add-ons

1. Visit the [Edge Add-on page](https://microsoftedge.microsoft.com/addons/detail/ratscale/poeedkdmkapaclcknemkphbfjoicpdjn)
2. Click "Get" to install
3. The extension will be available in your browser toolbar

### Manual Installation (Developer Mode)

1. Download or clone this repository:
   ```bash
   git clone https://github.com/labrat-0/RatScale_1.1.0.git
   ```
2. Open your browser's extension management page:
   - Chrome: `chrome://extensions`
   - Edge: `edge://extensions`
3. Enable "Developer mode" (toggle in top-right corner)
4. Click "Load unpacked" and select the downloaded directory
5. The extension icon will appear in your browser toolbar

## 💻 How to Use

1. Click the RatScale icon in your browser toolbar
2. Drag and drop an image onto the interface (or click to select)
3. Select your target platforms (Android, iOS, Windows, macOS, Chrome, Firefox, PWA)
4. Click "Download" to process the image
5. Save the ZIP file when prompted
6. Use the generated icons in your project

## ✨ After Processing

After creating your icon pack, you can:

- **Process Another Image**: Start over with a new source image
- **Access ZIP File**: The download contains all icon sizes in PNG format, organized by platform

## 🌐 Browser Compatibility

- Google Chrome (v88+)
- Microsoft Edge (v88+)
- Opera, Brave, Vivaldi, and other Chromium-based browsers

## 🛠️ Development

### Project Structure

```
RatScale/
├── icons/              # Extension icons
├── platform_icons/     # Platform-specific icons
├── background.js       # Background service worker
├── full_page.html      # Main extension UI
├── minimal_full_page.html # Minimal UI version
├── full_page.js        # Core functionality
├── ratscale.css        # Styling
├── animations.js       # Animation effects
├── jszip.min.js        # ZIP file creation library
├── manifest.json       # Extension manifest
├── PRIVACY.md          # Privacy policy
├── LICENSE             # MIT License
└── README.md           # This file
```

### Building and Testing

The extension can be loaded directly in developer mode without a build step. For testing:

1. Make your code changes
2. Navigate to `chrome://extensions` or `edge://extensions`
3. Click the refresh button on the extension card
4. Test the updated functionality

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Mick Donahue (labrat)**

- GitHub: [@labrat-0](https://github.com/labrat-0)
- Repository: [RatScale_1.1.0](https://github.com/labrat-0/RatScale_1.1.0)


## 🔒 Privacy

RatScale respects your privacy. All image processing happens locally in your browser, and no data is sent to external servers. See [PRIVACY.md](PRIVACY.md) for our complete privacy policy.

---

<div align="center">
  <p>Made with ❤️ by labrat</p>
  
  <div style="display: flex; justify-content: center; align-items: center; gap: 20px;">
    <a href="https://github.com/labrat-0" title="GitHub">
      <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="30" height="30" alt="GitHub">
    </a>
    <a href="https://buymeacoffee.com/labrat" title="Buy Me A Coffee">
      <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" width="130" alt="Buy Me A Coffee">
    </a>
  </div>
</div>

---

<div align="center">

<a href="https://github.com/labrat-0"><img src="https://raw.githubusercontent.com/labrat-0/RatScale/main/.github/ratlabs-footer.svg?v=202611281514" alt="The soul becomes dyed with the color of its thoughts. Marcus Aurelius" width="100%"></a>

<sub>Built by <a href="https://github.com/labrat-0">Mick Donahue</a> at <a href="https://ratlabs.tech">RatLabs</a> · <a href="https://mickdonahue.io">write-ups</a></sub>

</div>
