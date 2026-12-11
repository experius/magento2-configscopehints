# experius/magento2-configscopehints

Magento 2 admin module (`EW_ConfigScopeHints`) that augments **Stores → Configuration** with scope override hints. For each configuration field, it shows when the value differs at a more specific scope (website or store view), lists those scopes with links back to the same configuration section, and lets you expand each row to see the overridden value and when it was last saved.

## Requirements

| Dependency | Constraint (from `composer.json` / `module.xml`) |
|------------|--------------------------------------------------|
| PHP | Not specified in `composer.json` |
| Magento Framework | `magento/framework: *` |
| Magento Config | `magento/module-config: *` |
| Module load order | `Magento_Config` (`etc/module.xml` sequence) |

## Installation

Run from the Magento 2 application root.

```bash
composer require experius/magento2-configscopehints
php bin/magento module:enable EW_ConfigScopeHints
php bin/magento setup:upgrade
php bin/magento cache:flush
```

If the package is not on Packagist for your project, add the Experius Git repository to `composer.json` (as in the [Experius package index](https://github.com/experius/magento2-configscopehints)) before `composer require`.

### Manual installation

Clone or copy this module into `app/code/EW/ConfigScopeHints`, then run the same `module:enable`, `setup:upgrade`, and `cache:flush` commands as above.

## Configuration

This module defines **no** own settings: there is no `etc/adminhtml/system.xml` or `etc/config.xml`. After installation it is active on the standard system configuration UI:

**Stores → Settings → Configuration** (`adminhtml_system_config_edit`).

Behavior is automatic for configuration fields rendered through the standard `Magento\Framework\Data\Form\Element\Fieldset` form flow.

## Features and usage

When you open a configuration section at **Default Config**, **Website**, or **Store View** scope:

1. **Updated timestamp** — Below each eligible field, the module queries `core_config_data` and shows either `Updated at: <timestamp>` or `This is a system value`.
2. **Override detection** — If child scopes use a different value than the scope you are editing, an orange admin notice icon and the message *“This config field is overridden at the following scope(s):”* appear in the field comment area.
3. **Scope links** — Overriding **website** or **store view** entries link to the same configuration **section** at that scope (website or store parameter).
4. **Value preview** — Click a scope row (`.override-scope`) to expand and show human-readable option labels where the config structure provides options (select/multiselect), the raw value otherwise, plus the `updated_at` hint for that scope.

**Which overrides are shown**

- At **default** scope: websites and store views whose values differ from the default (store views that only inherit the website value are not listed separately from the website).
- At **website** scope: store views under that website whose values differ from the website value.
- At **store view** scope: no child overrides are listed (there is no lower scope).

![Screenshot of system config scope hints module](https://ericisaweso.me/images/magento2-configscopehints-v3.1.png)

### Known limitations

**Magento core — MAGETWO-62648**

On some Magento 2.1.x versions, viewing **website** scope can show false positives: if a value is overridden at the website, store views set to “Use Website” may still appear as overridden. See [magento/magento2#7943](https://github.com/magento/magento2/issues/7943).

**Non-standard fieldset renderers**

Groups that do not use the standard fieldset `addField` pipeline are skipped. Among core configuration, this includes:

- **Advanced → Advanced → Disable Modules Output**
- **Sales → Payment Methods**

## Technical reference

### Plugins (`etc/di.xml`)

| Plugin name | Type | Method | Implementation |
|-------------|------|--------|----------------|
| `ew_configscopehints` | `Magento\Framework\Data\Form\Element\Fieldset` | `aroundAddField` | `EW\ConfigScopeHints\Plugin\Framework\Data\Form\Element\Fieldset` (sort order `100`) |

The plugin appends HTML to each field’s `comment` when `field_config.path`, `field_config.id`, `scope`, and `scope_id` are present in the field config.

### Helper

`EW\ConfigScopeHints\Helper\Data` — builds the website/store tree, compares scope config values, resolves display labels from the config structure, reads `updated_at` from `core_config_data`, and formats override hint markup.

### Admin UI assets

| Asset | Purpose |
|-------|---------|
| `view/adminhtml/layout/adminhtml_system_config_edit.xml` | Loads CSS and JS on the system config edit page |
| `view/adminhtml/web/css/configscopehints.less` | Styles for hints, accordion rows, and timestamps |
| `view/adminhtml/web/js/configscopehints.js` | Toggles `.override-value` visibility when clicking `.override-scope` |

### Database

No new tables or schema patches. The module **reads** existing rows in `core_config_data` (`path`, `scope`, `scope_id`, `updated_at`).

### Not provided by this module

- Console CLI commands
- Cron jobs
- Event observers
- Class preferences
- REST/GraphQL Web API
- ACL resources beyond default admin access to Configuration

## Uninstall

```bash
php bin/magento module:disable EW_ConfigScopeHints
php bin/magento setup:upgrade
composer remove experius/magento2-configscopehints
```

Remove `app/code/EW/ConfigScopeHints` instead if you installed manually. The module does not persist its own configuration entries in `core_config_data`.

## Changelog

Release history is in [CHANGELOG.md](CHANGELOG.md).