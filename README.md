![Config Scope Hints](docs/images/banner.svg)

# experius/magento2-configscopehints

Magento 2 admin module (`EW_ConfigScopeHints`) that augments **Stores → Configuration** with scope override hints. For each configuration field, it shows when the value differs at a more specific scope (website or store view), lists those scopes with links back to the same configuration section, and lets you expand each row to see the overridden value and when it was last saved.

## Business value / Commercial overview

### Problem and audience

Magento stores configuration at **default**, **website**, and **store view** scope. In multi-store setups it is easy to lose track of which scopes override a value, when it was last changed, and what the effective value is elsewhere. This module addresses that **only in the Magento Admin**, on the standard system configuration screens.

| Audience | Relevance |
|----------|-----------|
| **Shop owners / merchants** (B2C or B2B) | Fewer accidental misconfigurations across websites and store views when admins can see overrides before changing global settings. |
| **Admin users / integrators** | Faster audits: see child-scope overrides, jump to the same config section on another scope, and preview values without switching scope for every field. |
| **Developers / agencies** | Less time tracing `core_config_data` for “why does store X behave differently?” when hints appear on the field being edited. |
| **Storefront customers** | Not affected; this module does not change the storefront. |
| **Content editors** | Not targeted unless their role includes **Stores → Configuration**; there is no CMS or catalog UI integration. |

### Key benefits (from shipped behavior)

- Surfaces **where** a config field is overridden at lower scopes (website / store view), with **links** to open the same configuration section at that scope.
- Shows **when** a value was last stored in `core_config_data`, or labels it as a **system (inherited) value**.
- Allows **expanding** a scope row to preview the **overridden value** (including select/multiselect labels when Magento’s config structure provides options).

### Example scenarios

1. **Default-scope change** — An admin opens **General** at **Default Config** and plans to change a shipping or tax setting. Hints list which websites or store views already use a different value, so they can avoid breaking a single store unintentionally.
2. **Website troubleshooting** — A merchant manager edits config at **website** scope and sees which **store views** under that website diverge from the website value.
3. **Handover / audit** — An agency reviews a section before go-live and uses scope links to walk each overriding scope without manually re-selecting scope in the header for every check.
4. **Value check without scope switch** — An admin expands a hint row to read the stored value at a child scope while staying on the current scope selector.

### Where it appears (roles and surfaces)

| Surface | Used? | Notes |
|---------|-------|--------|
| **Storefront** (Luma, Hyvä, or any theme) | No | No `view/frontend` assets, layouts, blocks, or templates. Theme choice is irrelevant to this module. |
| **Admin** | Yes | **Stores → Settings → Configuration** — layout handle `adminhtml_system_config_edit`. Requires an admin account that can open system configuration (standard Magento ACL for Configuration; this module adds no ACL resources). |
| **CLI** | No | No console commands. |
| **REST / GraphQL API** | No | No `webapi.xml` or API implementations. |

### Related dependencies (merchant-facing)

Installation requires only core Magento packages declared in `composer.json`:

- `magento/framework`
- `magento/module-config`

There are **no** hard dependencies on other Experius modules in this package. It is an optional admin UX enhancement on top of native Magento configuration.

### What this module does **not** do

- Does not change configuration values, inheritance rules, or scope permissions.
- Does not add merchant-facing settings, cron jobs, emails, or reports.
- Does not cover every admin configuration field (groups with **non-standard fieldset renderers** are skipped; see [Known limitations](#known-limitations)).
- Does not list child overrides when you are already at **store view** scope (no scope exists below store view).
- Does not guarantee accurate override detection on all Magento versions (see **MAGETWO-62648** under known limitations).

No pricing, licensing beyond the project [LICENSE](LICENSE), client references, or usage statistics are defined in this repository.

## Requirements

| Dependency | Constraint (from `composer.json` / `module.xml`) |
|------------|--------------------------------------------------|
| PHP | Not specified in `composer.json` |
| Magento Framework | `magento/framework: *` |
| Magento Config | `magento/module-config: *` |
| Module name / sequence | `EW_ConfigScopeHints`; loads after `Magento_Config` (`etc/module.xml`) |

**Compatibility notes (from repository metadata only)**

- `composer.json` does not pin a Magento or PHP version.
- There is **no** storefront integration; **Hyvä vs Luma** does not apply.
- Admin UI uses standard Magento admin form rendering plus module CSS/JS on the config edit page.
- Historical README note (pre-rewrite): older releases were discussed in relation to Magento 2.0.x / 2.1.x; refer to [CHANGELOG.md](CHANGELOG.md) for release-era changes, not for a supported-version matrix unless your integrator validates on your project.

## Installation

Run from the Magento 2 application root.

```bash
composer require experius/magento2-configscopehints
php bin/magento module:enable EW_ConfigScopeHints
php bin/magento setup:upgrade
php bin/magento cache:flush
```

If the package is not on Packagist for your project, add the Experius Git repository to `composer.json` (as in the [GitHub repository](https://github.com/experius/magento2-configscopehints)) before `composer require`.

### Manual installation

Clone or copy this module into `app/code/EW/ConfigScopeHints`, then run the same `module:enable`, `setup:upgrade`, and `cache:flush` commands as above.

## Configuration

### Module-owned settings

This module defines **no** merchant configuration:

| File | Present? |
|------|----------|
| `etc/adminhtml/system.xml` | No |
| `etc/config.xml` | No |
| `etc/adminhtml/config.xml` | No |

There are **no** `config path` keys (for example `ew_configscopehints/*`) and **no** default values or scope flags introduced by this module.

### Where it runs

After installation, behavior is automatic wherever standard system configuration fields are built through `Magento\Framework\Data\Form\Element\Fieldset::addField`:

- **Admin path:** **Stores → Settings → Configuration**
- **Layout handle:** `adminhtml_system_config_edit` (`view/adminhtml/layout/adminhtml_system_config_edit.xml`)

## Features and usage

When you open a configuration section at **Default Config**, **Website**, or **Store View** scope:

1. **Updated timestamp** — The module queries `core_config_data` for the field’s `path` and shows either `Updated at: <timestamp>` or `This is a system value` in the field comment area.
2. **Override detection** — If child scopes use a different effective value than the scope you are editing, an orange admin notice icon and the message *“This config field is overridden at the following scope(s):”* appear in the field comment area.
3. **Scope links** — Overriding **website** or **store view** entries link to the same configuration **section** at that scope (`website` or `store` query parameters on the config edit URL).
4. **Value preview** — Click a scope row (`.override-scope`) to expand and show human-readable option labels where the config structure provides options (select/multiselect), the raw value otherwise, plus the `updated_at` hint for that scope.

**Which overrides are shown**

- At **default** scope: websites and store views whose values differ from the default (store views that only mirror the website value are not listed separately from the website when they match the website value).
- At **website** scope: store views under that website whose values differ from the website value.
- At **store view** scope: no child overrides are listed (there is no lower scope).

![Screenshot of system config scope hints module](https://ericisaweso.me/images/magento2-configscopehints-v3.1.png)

### Known limitations

**Magento core — MAGETWO-62648**

On some Magento 2.1.x versions, viewing **website** scope can show false positives: if a value is overridden at the website, store views set to “Use Website” may still appear as overridden. See [magento/magento2#7943](https://github.com/magento/magento2/issues/7943).

**Non-standard fieldset renderers**

Groups that do not use the standard fieldset `addField` pipeline are skipped (the plugin’s `aroundAddField` never runs meaningfully for those fields). Among core configuration, this includes:

- **Advanced → Advanced → Disable Modules Output**
- **Sales → Payment Methods**

**Array / complex field values**

If a resolved display value is an array, the UI shows *“Please change scope to see store specific values”* instead of rendering the array inline (`Helper\Data::getFormattedValueLabels`).

## Technical reference

### Module registration and package

| Item | Value |
|------|--------|
| Composer package | `experius/magento2-configscopehints` |
| Magento module name | `EW_ConfigScopeHints` |
| PHP namespace | `EW\ConfigScopeHints\` (PSR-4, package root) |
| Registration | `registration.php` |

### Admin screens and grids

| Admin UI | Provided by module? |
|----------|---------------------|
| System configuration edit | Yes — assets on `adminhtml_system_config_edit` only |
| Custom menu entries | No |
| Grids (UI components / collections) | No |
| Custom controllers | No |

### Layout handles, templates, and static assets

**Admin (`view/adminhtml`)**

| Handle / asset | Path | Role |
|----------------|------|------|
| Layout update | `view/adminhtml/layout/adminhtml_system_config_edit.xml` | Adds CSS and JS to the config edit page `<head>` |
| Stylesheet source | `view/adminhtml/web/css/configscopehints.less` | Loaded as `EW_ConfigScopeHints::css/configscopehints.css` (Magento LESS pipeline) |
| JavaScript | `view/adminhtml/web/js/configscopehints.js` | jQuery: click `.override-scope` toggles `.open` on the row and `.visible` on the following `.override-value` |

**Storefront (`view/frontend`)**

Not present — no layout handles, `.phtml` templates, blocks, or frontend RequireJS modules.

**HTML markup**

Hint markup is generated in PHP (`EW\ConfigScopeHints\Helper\Data::formatOverriddenScopes` and related methods), not via Knockout/UI Component templates.

### Plugins (`etc/di.xml`)

| Plugin name | Subject type | Method | Plugin class | Sort order |
|-------------|--------------|--------|--------------|------------|
| `ew_configscopehints` | `Magento\Framework\Data\Form\Element\Fieldset` | `aroundAddField` | `EW\ConfigScopeHints\Plugin\Framework\Data\Form\Element\Fieldset` | `100` |

Behavior when `field_config.path`, `field_config.id`, `scope`, and `scope_id` exist on the field config:

1. Appends `getConfigUpdatedAtLabel()` output to `comment`.
2. If `getOverriddenLevels()` returns rows, appends `formatOverriddenScopes()` HTML using the current request `section` parameter.

### Observers, events, preferences

| Mechanism | Defined in module? |
|-----------|-------------------|
| `etc/events.xml` | No |
| Observers | No |
| `<preference>` replacements | No |

### Cron and CLI

| Mechanism | Defined in module? |
|-----------|-------------------|
| `etc/crontab.xml` | No |
| `Command` classes / `etc/di.xml` CLI | No |

### Database and schema

| Item | Detail |
|------|--------|
| `etc/db_schema.xml` / InstallSchema | No |
| Data patches / recurring patches | No |
| Tables created | None |
| Tables read | `core_config_data` — columns used in SQL: `updated_at`, filtered by `path`, `scope`, `scope_id` |
| Tables written | None |

Scope codes normalized in queries: `store` → `stores`, `website` → `websites` (`Helper\Data::getConfigUpdatedAtLabel`).

### Web API

| Item | Present? |
|------|----------|
| `etc/webapi.xml` | No |
| REST / SOAP endpoints | No |

### ACL

| Item | Present? |
|------|----------|
| `etc/acl.xml` | No |
| Module-specific resources | No — access follows existing Magento permissions to open **Stores → Configuration**. |

### Translations

| Item | Present? |
|------|----------|
| `i18n/*.csv` | No |
| Translatable strings in code | Yes — Magento `__()` in `Helper\Data.php`, including: *“Please change scope to see store specific values”*, *“This config field is overridden at the following scope(s):”*, *“Click to see overridden value”*, *“Website …”*, *“Store view …”* (with interpolated names/URLs). Static labels *“Updated at:”* / *“This is a system value”* are built in PHP without `__()` in the current code. |

### Helper and plugin classes (logic map)

| Class | Responsibility |
|-------|----------------|
| `EW\ConfigScopeHints\Helper\Data` | Website/store tree; compare scoped config values; option label resolution via `Magento\Config\Model\Config\Structure\SearchInterface`; `core_config_data` `updated_at`; HTML for hints |
| `EW\ConfigScopeHints\Plugin\Framework\Data\Form\Element\Fieldset` | Intercept field creation on system config forms; inject comment HTML |

### Config structure dependency

Override display values for selects/multiselects use `Magento\Config\Model\Config\Structure\SearchInterface::getElement($path)` and field options (including `Magento\Framework\Phrase` option labels).

### Not provided by this module (summary)

Console commands, cron jobs, event observers, class preferences, new DB tables, Web API, custom ACL resources, storefront/theme integration, admin grids beyond native configuration, and module-owned `system.xml` settings.

## Uninstall

```bash
php bin/magento module:disable EW_ConfigScopeHints
php bin/magento setup:upgrade
composer remove experius/magento2-configscopehints
```

Remove `app/code/EW/ConfigScopeHints` instead if you installed manually. The module does not persist its own rows in `core_config_data`.

## Changelog

Release history is in [CHANGELOG.md](CHANGELOG.md).