# Lazy Lions Auction Manager Website

This repository contains the public product and support website for **Lazy Lions Auction Manager**, a Windows desktop application for managing in-person auctions.

The site is built with static HTML and CSS. It does not require a build process, package manager, database, or JavaScript framework.

## Website Pages

| File | Purpose |
| --- | --- |
| `index.html` | Product overview, key features, intended users, and support links |
| `helppage.html` | Detailed operating guide covering setup through final auction closeout |
| `privacy.html` | Privacy policy describing local storage, synchronization, exports, backups, and security |
| `release.html` | Current release information and packaging notes |
| `technology.html` | Development stack, architecture, database, networking, security, and release tooling |
| `screenshots.html` | Application screenshot gallery covering the primary auction workflow |

## Product Overview

Lazy Lions Auction Manager supports:

- Auction event setup and dashboard tracking
- Consignor, bidder, and lot management
- Live auction result entry
- Buyer checkout, payments, refunds, and receipts
- Consignor settlements and payout tracking
- Cash-drawer reconciliation
- Local-network synchronization between workstations
- Staff accounts, roles, PINs, and audit history
- CSV, Excel, and PDF reporting
- Data import, verified backups, and final closeout packages
- Barcode and QR scanning, receipt printers, and supported cash drawers

## Previewing the Website

Because the site is static, `index.html` can be opened directly in a browser.

For the most accurate local preview, serve the repository folder with any static web server. For example, if Python is installed:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

## Editing the Site

Each page contains its own CSS in the document `<head>`. Keep the shared navigation, colors, branding, and footer consistent when making changes.

The current shared color palette is:

- Background: `#0f172a`
- Dark surface: `#111827`
- Card surface: `#1f2937`
- Primary accent: `#45e3a6`
- Secondary accent: `#078bc7`
- Main text: `#f8fafc`
- Muted text: `#cbd5e1`

Product details should be kept consistent with the Lazy Lions Auction Manager desktop application source and its packaged release artifacts.

## Current Release

- Product: Lazy Lions Auction Manager
- Version: `1.0.0`
- Platform: Windows x64
- Release date: July 27, 2026
- Customer installer: `LazyLionsAuctionManagerSetup.exe`
- Managed/automatic update package: `LazyLionsAuctionManager.msi`

## Deployment

The repository can be hosted by any static website provider, including GitHub Pages. The deployment root should point to the folder containing `index.html`.

Before publishing:

1. Verify `screenshots.html` and its image assets against the current application release.
2. Test every navigation and internal page link.
3. Review product version and release date against the packaged installer.
4. Review the privacy policy whenever data handling or network features change.
5. Check the site at desktop and mobile widths.

## Support

For support, questions, or feedback, contact:

[mthomps19692003@outlook.com](mailto:mthomps19692003@outlook.com)

## Copyright

Copyright © 2026 CoreNucApps. All rights reserved.
