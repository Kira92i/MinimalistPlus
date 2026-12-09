# Minimalist +

A lightweight, responsive app store for minimalist Android tools.

**Live website:** https://kira92i.github.io/MinimalistPlus/

## About

Minimalist + is a static, mobile-first web catalog for Android apps created by Minimalist +. It presents app details, screenshots, versions, download links, privacy information, and support options in an animated, responsive interface.

The store supports English and Arabic, including right-to-left layouts, with dark and light themes.

## Features

- Mobile-first responsive app store interface
- English and Arabic localization
- Dark and light themes
- App search and category filtering
- APK download and external app links
- Full-screen app screenshots
- App version, size, platform, and requirements
- Data safety and privacy information
- Configurable app catalog through `data.json`
- No build step or framework required

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- JSON
- GitHub Pages

## Project Structure

```text
MinimalistPlus/
├── data.json       # Store content, apps, categories, and translations
├── index.html      # Main application and interface
├── privacy.html    # Privacy policy page
├── icons/          # App icons
├── shots/          # App screenshots
├── updates/        # Update assets
└── .github/        # Repository automation and configuration
```

## Getting Started

The project is static and can be served by any web server.

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Kira92i/MinimalistPlus.git
   cd MinimalistPlus
   ```

2. Start a local server:

   ```bash
   python3 -m http.server 8080
   ```

3. Open http://localhost:8080 in your browser.

## Updating the App Catalog

App information is stored in `data.json`. Add or modify entries in the `apps` array using the existing structure:

- `id`: Unique route and lookup identifier
- `name`: English and Arabic names
- `cat`: Category key
- `soon`: Whether the app is coming soon
- `size`: Download size
- `ver`: App version
- `upd`: Last update date
- `age`: Recommended age rating
- `url`: Optional external website or store link
- `apk`: Optional direct APK download URL
- `icon`: Icon path or inline SVG
- `desc`: English and Arabic descriptions
- `tags`: App tags
- `shots`: Screenshot paths
- `plat`: Supported platform
- `req`: Minimum requirements

The `shots` paths are resolved relative to `imgBase`, which is set to `shots/` in `data.json`.

## Privacy

Privacy details are available on the [Privacy Policy page](https://kira92i.github.io/MinimalistPlus/privacy.html).

## Contact

- Email: MinimalistPlus@hotmail.com
- Discord: https://discord.gg/SwDpfzqU4K

## License

No license has been specified for this repository yet.

## Contributing

Contributions are welcome. You can open an issue or submit a pull request with improvements, bug fixes, or app additions.
