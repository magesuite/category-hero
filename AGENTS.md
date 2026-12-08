# MageSuite_CategoryHero

## Overview

- Module: `MageSuite_CategoryHero`
- Namespace: `MageSuite\CategoryHero`
- Package: `creativestyle/magesuite-category-hero`
- GitLab repo: `magesuite/category-hero`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Eav`, `Magento_Catalog`: category attribute and `ListProduct` block

## Summary

Adds the store-scoped category attribute `enable_hero_product` ("Enable Hero Product" toggle in Display Settings) and exposes it on the frontend product list block as `is_hero_enabled`, so a template can render the first product of a category as a larger hero tile. No template or other package in this project reads the flag.

## Features

### 1. Hero product flag on category listing

- Entry: `Plugin/Block/Catalog/Product/ListProductPlugin.php`, `aroundGetData` on `Magento\Catalog\Block\Product\ListProduct`, `etc/frontend/di.xml`, plugin `category_hero_product_list_plugin`, no sort order
- DB: category attribute `enable_hero_product` (int, boolean, store scope), installed by `Setup/InstallData.php`; added to `etc/catalog_attributes.xml` group `catalog_category`; toggle in `category_form.xml` and `catalogstaging_category_update_form.xml`
- Logic:
  - `getData('is_hero_enabled')` / `getIsHeroEnabled()` returns the attribute of the registry `current_category`, false without one
  - every other `getData()` key passes through
- Gotchas:
  - `around` plugin on `getData()` runs on every data read of the block
  - the current category is memoised in the plugin instance, so it is fixed for the rest of the request
  - no consumer of `is_hero_enabled` / `enable_hero_product` found in `vendor/creativestyle`, `app/code` or `app/design`; a project template must use it

## Known inaccuracies

- `ListProductPluginTest::categoryProvider()` expects `false` for all categories, although the fixture enables the hero for categories 4, 6 and 8; the true branch is not tested (unclear whether the fixture attribute is saved)

## Tests

- `Test/Integration/Plugin/Block/Catalog/Product/ListProductPluginTest.php`: plugin registered in frontend only, false without category
- `Test/Integration/ExtensionSetupTest.php`, `Test/Unit/...`: module registration / instantiation only
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-category-hero/Test/Integration/` (run as in `mgs-cli`)
