# Kiyoh Customer Reviews for PrestaShop

A comprehensive PrestaShop module for integrating with the Kiyoh/Klantenvertellen review platforms. Supports automated review invitations, multi-store configurations, and storefront display.

---

## Installation

To install the module:

1. Click the green **Code** button at the top right of this repository.
2. Select **Download ZIP**.
3. Extract the ZIP file.
4. Rename the extracted folder to `kiyohcustomerreviews` (if needed).
5. Upload the folder to your PrestaShop installation under `/modules/`.
6. Go to your PrestaShop back office → **Modules > Module Manager** and install the module.

---

## Configuration

After installation, go to  
**Modules > Module Manager > Kiyoh Customer Reviews > Configure** and set:

- **Server**: `kiyoh.com` or `klantenvertellen.nl` (based on your dashboard)
- **API Token & Location ID**: Found in your dashboard under *Invites → Extra options*
- **Invitation Delay**: Number of days after delivery to send the invite
- **Language**: e.g. `nl` or `en`
- **Widget Display**: Enable or disable the storefront rating widget

---

##  Features

- **Automated Review Invitations**: Triggered by order status changes
- **Multi-Store Support**: Each shop can use its own Kiyoh credentials and branding
- **Frontend Widget**: Displays shop rating with translation support
- **Logging**: Tracks invite status and API responses per order
- **Lightweight**: No Composer dependencies, simple ZIP-based install

---

##  Module Contents

- `kiyohcustomerreviews.php` – Main module logic
- `config.xml` – Module metadata
- `index.php` – Entry point
- `sql/` – Database setup scripts
- `translations/` – Language files
- `upgrade/` – Upgrade scripts
- `views/` – Frontend templates and assets

---

## Requirements

- PrestaShop 8.2.0 or 9.0.0  
- PHP 7.4 or higher  
- Valid Kiyoh/Klantenvertellen account with API access

---

## Notes

- Do **not** download individual files — the module requires the full folder structure to function correctly.
- This repository is production-ready and tested against PrestaShop 8.2.0 and 9.0.0.

---
### Changelog

### v1.0.0
- Initial stable release  
- Compatible with PrestaShop 8.2.0 and 9.0.0  
- Automatic review invitations  
- Multi-store support  
- Logging of API calls and responses

---

## 📄 License

MIT License. See `LICENSE` file for details.

