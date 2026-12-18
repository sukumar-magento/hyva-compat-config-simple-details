# Mage2Expert Configurable Simple Details – Hyvä Compatibility

Makes [Mage2Expert Configurable Simple Details](https://magentoexpert.co.in/extensions/config-simple-details.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: the per-option data it adds to the configurable product
JSON, admin settings, attribute list, URL and preselect rules. On Hyvä the base module's RequireJS mixins for
the Luma swatch and dropdown widgets never load, so choosing options does not change any details. This module
adds a small plain JavaScript script (no RequireJS, no jQuery) that reads the same data from the Hyvä
configurable options component and updates the Hyvä product page.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Configurable Simple Details](https://magentoexpert.co.in/extensions/config-simple-details.html) (`mage2expert/module-config-simple-details`) 1.x
- Hyvä Theme 1.3 or later with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-config-simple-details
bin/magento setup:upgrade
bin/magento cache:flush
```

## What it supports on Hyvä

When a shopper picks options (swatches or dropdowns), the selected simple product's details are shown:

- name (desktop and mobile title), SKU, short description and description
- images, in "Replace" or "Prepend" mode, or the parent gallery kept when images are switched off
- the attributes from the admin list in the "More Information" table and in the product info card
- available quantity next to the stock status
- page title and meta tags
- the URL: option hash (`#color=green&size=m`) or the simple product's own URL, and preselecting options from it
- preselecting the first available option, and falling back to the parent's values for empty fields

Hyvä starts the product options component only when it scrolls into view. When the URL holds an option
selection, this module starts it straight away so the chosen product is shown on load.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
