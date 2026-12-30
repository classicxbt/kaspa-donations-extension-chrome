# Kaspa Donations

**Kaspa donations made easy!**

Kaspa Donations is a free, open-source browser extension for Chromium-based browsers that makes it easy to donate Kaspa (KAS) directly to participating websites, content creators, and authors.

Simple, lightweight, and direct!

<div align="center">

<img src="https://raw.githubusercontent.com/classicxbt/kaspa-donations-extension-chrome/refs/heads/main/images/thumbnail.webp" alt="Kaspa Donations Extension" title="Kaspa Donations Extension"/>

</div>

## Features

- Easy Kaspa donations
- Automatic detection of website donation addresses
- QR code generation
- Custom donation messages
- Support for website-wide, page-specific, and author-specific donations
- Lightweight and privacy-friendly
- Fully open source
- Compatible with Chrome, Brave, Edge, Opera, and other Chromium-based browsers

## Accepting Kaspa Donations

To enable Kaspa donations on your website, simply add the following meta tags to the `<head>` section of your HTML:

```html
<meta name="kaspa:wallet" content="YOUR_KASPA_WALLET_ADDRESS_HERE" />
<meta name="kaspa:title" content="YOUR_MESSAGE_HERE" />
```

| Meta tag | Description | Required |
| --- | --- | --- |
| `kaspa:wallet` | Your Kaspa wallet address | Yes |
| `kaspa:title` | A custom donation message | No |

The extension automatically detects these meta tags and displays your donation information to users.

You can use a single Kaspa address across your entire website, assign different addresses to individual pages, or allow each article author to receive donations directly.

No additional scripts or server-side integration required.

## What is Kaspa?

Kaspa (KAS) is a decentralized, open-source, proof-of-work cryptocurrency that utilizes BlockDAG technology and the kHeavyHash mining algorithm to achieve fast transactions, high throughput, and scalability while maintaining decentralization.

## Privacy

Kaspa Donations is lightweight, fully open source, and runs locally on your device. Anyone can review the source code available in this repository.

## Contributing

Contributions, suggestions, and bug reports are welcome! Feel free to open an issue or submit a pull request.

## Credits

### jQuery

jQuery v3.6.3

Copyright (c) OpenJS Foundation and other contributors.

[License](https://jquery.org/license/)

### jQuery.qrcode

The MIT License (MIT)

Copyright (c) 2020 Lars Jung ([larsjung.de](https://larsjung.de/))
