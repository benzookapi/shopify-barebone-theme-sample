# Overview
This is an _unofficial_ sample code for scratch building [Shopify theme](https://shopify.dev/docs/storefronts/themes) _without_ [cloning Dawn](https://github.com/Shopify/dawn) for understanding the [theme architecture](https://shopify.dev/docs/storefronts/themes/architecture) with simpler and fewer [Liquid](https://shopify.dev/docs/api/liquid) code.

If you are a theme beginner and feel it tough to grab the high volume source code of Dawn, this basic theme may work as a tutorial, but you are expected to be familiar with basic HTML / JavaScript / CSS.

Follow the six illustrated lessons in the [Theme field guide (English)](https://benzookapi.github.io/shopify-barebone-theme-sample/) or [日本語版](https://benzookapi.github.io/shopify-barebone-theme-sample/ja/). The guide covers common mistakes and links each exercise to its source. To try the actual storefront, use the CLI preview below.

# Code structure
This sample follows the standard [Shopify theme structure](https://shopify.dev/docs/storefronts/themes/architecture).

Start with these core theme concepts:

| Concept | Where it lives in this repo | Role |
|---|---|---|
| [Layouts](https://shopify.dev/docs/storefronts/themes/architecture/layouts) | `layout/*.liquid` | Theme shell files. `layout/theme.liquid` wraps storefront pages and loads global assets. |
| [Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates) | `templates/*.json`, `templates/*.liquid` | Page definitions that choose which sections render for each template type. Most templates are JSON; gift cards use Liquid. |
| [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections) | `sections/*.liquid`, `sections/*.json` | Merchant-configurable page modules written with HTML, JavaScript, CSS, and Liquid. JSON files here are section groups, not templates. |
| [Section blocks](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema#blocks) | Block schemas inside `sections/*.liquid` | Section-specific repeated content defined inside a section schema. |
| [Theme blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks) | `blocks/*.liquid` | Reusable components rendered in a fixed position or as reorderable children of a section or block. |
| [App blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/app-blocks) | Allowed from section schemas | Extension points for rendering [theme app extensions](https://shopify.dev/docs/apps/online-store/theme-app-extensions). |
| [Section groups](https://shopify.dev/docs/storefronts/themes/architecture/section-groups) | `sections/*_group*.json` | Persistent groups such as header and footer. They split the theme editor navigation and can support [contextual section groups](https://shopify.dev/docs/storefronts/themes/architecture/section-groups#contextual-section-groups). |
| [Dynamic sources](https://shopify.dev/docs/storefronts/themes/architecture/settings/dynamic-sources) | Theme editor setting connections | Theme editor feature for connecting store data instances to Liquid objects. |

Supporting folders in this sample:

| Folder | Purpose |
|---|---|
| `assets/` | Theme CSS, JavaScript, fonts, and other static assets. `.liquid` assets can use Liquid before Shopify serves them. |
| `config/` | Theme settings schema and saved setting data. |
| `docs/` | Feature setup guides for examples in this repo. |
| `locales/` | Translation files for storefront content and theme editor labels. |
| `snippets/` | Reusable Liquid partials included by layouts, sections, or blocks. |

Compare [the two product templates](#theme-blocks) to see when to use section blocks and when to use theme blocks.

# How to run
Just for running this theme on your store, simply download this as a zip to upload to your store. However, most of this theme users must be developers who want to modify the code to apply the change immediately, which can be done by [Shopify CLI](https://shopify.dev/docs/storefronts/themes/tools/cli) with the following steps.

1. [Install the CLI](https://shopify.dev/docs/api/shopify-cli).

2. Clone this GitHub repo. or download as a ZIP to extract in your PC.

3. Go to the directory of this theme above to run [shopify theme dev](https://shopify.dev/docs/api/shopify-cli/theme/theme-dev) in your terminal.

4. If you're asked to login, follow the steps and copy and paste the two URLs shown on the CLI output for theme editor and storefront to your browser address bars.

# How to install

**Before publishing**, check the store’s customer account settings. This theme uses [Shopify’s account component](https://shopify.dev/docs/storefronts/themes/customer-engagement/account-component) when sign-in links are enabled. Publishing a theme without [legacy customer templates](https://shopify.dev/docs/storefronts/themes/architecture/templates#legacy-customer-account-templates) automatically upgrades stores still using legacy accounts.

The steps above use a temporary development theme. To install the theme to your store permanently, run [shopify theme push --unpublished](https://shopify.dev/docs/api/shopify-cli/theme/theme-push) to create a new unpublished theme. For later updates, specify the target theme with `--theme <theme-id-or-name>` or choose the target from the CLI prompt. Use `shopify theme publish` only when you intentionally want to publish an uploaded theme as the live theme.

# Sample list
Watch the [demo videos in the guide](https://shopify-apac-ts.github.io/shopify-barebone-theme-sample/#demos) or open the [Wiki](../../wiki) for the source code and Shopify documentation accompanying each recording.

The [TS site](https://shopify-apac-ts.github.io/shopify-barebone-theme-sample/) and the [personal site](https://benzookapi.github.io/shopify-barebone-theme-sample/) both publish the guide from `main`. For each guide update, push the same commit to `origin` and `ts` and verify both published sites.

# Common Implementation Examples

## Breadcrumb Navigation

Add the Breadcrumbs section to the header group to show a trail on pages other than the home page.
Resolves hierarchy from Shopify standard taxonomy, a metafield, or a navigation menu — in that priority order.
JSON-LD `BreadcrumbList` structured data is injected automatically.

→ See [docs/breadcrumbs.md](docs/breadcrumbs.md) for setup instructions.

## Customer-Filtered Storefront

The optional collection and search sections display matching product cards using customer and product access-code metafields. Direct product pages and checkout have separate enforcement requirements.

→ See [docs/customer-filtered-storefront.md](docs/customer-filtered-storefront.md) for setup instructions.

## Theme Blocks

In the theme editor, preview the same product under **Products → Default product** and **Products → blocks**. You can compare both without changing the product’s template assignment.

| Template | What to try |
|---|---|
| [product.json](templates/product.json) | Move Quantity above Variants. The [section](sections/product.liquid) defines and renders each local block. |
| [product.blocks.json](templates/product.blocks.json) | Open **Product form** and move Inventory above Quantity. The [section](sections/product_blocks.liquid) fixes the form’s position. The [form block](blocks/_product_form.liquid) renders its children in the saved order. |

The [static form](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/static-blocks) has `static: true`. Its ID stays out of the section’s `block_order`. The form has its own `block_order` for Quantity and Inventory.

Use the default template for line item properties and recommendations. Add the Selling plans block there to show optional subscriptions. Both templates show required plans automatically.

Both templates use the same [option picker](snippets/product_options.liquid). Changing an option reloads the page with `option_values` so Shopify resolves the selection even for [products with more than 250 variants](https://shopify.dev/docs/storefronts/themes/product-merchandising/variants/support-high-variant-products). Choose options before entering quantity or other form values, which reset on reload.

For a simpler example, edit either link card in the [home page grid](sections/home_theme_blocks.liquid). The [inventory block](blocks/inventory_block.liquid) also works in the [standalone inventory section](sections/product_inventory.liquid).

## B2B market

The [header override](sections/header_group.context.b2b.json) assumes a market handle of `b2b`. For a different handle, use the theme editor to enable **Show company info** in that market’s header and use the [contextual section group](https://shopify.dev/docs/storefronts/themes/architecture/section-groups#contextual-section-groups) Shopify generates. The [company section](sections/company.liquid) displays details only for signed-in B2B customers.

# Trouble shooting 
- If your changes to files are not applied to the theme editor or storefront, make sure the `dev` output of CLI shows `Synced` without errors. Even if you have no errors but the editor or storefront doesn't reflect the change, shut down the CLI with `Ctrl + C` to relaunch `shopify theme dev` (this sometimes happens when you modify the JSON template or section schema).

# TIPS
- Shopify Liquid has [the powerful internationalization features](https://shopify.dev/docs/storefronts/themes/markets/multiple-currencies-languages), and your liquid object doesn't need to change the code for translation and currencies.
For example, once you access the language path like `/ja` in your storefront URL, liquid objects return Japanese translated data such as product titles if they have the translation. Also once you pass the currency and country parameters like `currency=JPY&country=JP`, liquid objects return the price in the specified currency with country. 
   ```
     {{ product.title }} returns 'Test product' in `/` in English (when English is the default language), 
     does 'テスト商品' in `/ja` in Japanese without accepting any language parameters.

     {{ product.price | money_with_currency }} returns $5.00 USD after passing `currency=USD&country=US`,
     does ¥700 JPY with `currency=JPY&country=JP` without reading those parameters in code.
   ```
   If you want to check the behaviors above, try [the translation API](https://shopify.dev/docs/apps/markets/translate-content) or use [translation apps](https://apps.shopify.com/translate-and-adapt), and try [the local currency settings](https://help.shopify.com/en/manual/markets/pricing/set-up-local-currencies).
- [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections) (`*.liquid`) do NOT need their corresponding [templates](https://shopify.dev/docs/storefronts/themes/architecture/templates) (`*.json`) always. For example, [the recommendation Ajax API](https://shopify.dev/docs/api/ajax/reference/product-recommendations) returns the result as the specified section without its template, and also you can render each section in JavaScript dynamically using [the section rendering API](https://shopify.dev/docs/api/section-rendering).
- Give a section a preset to offer it in **Add section**. Use `enabled_on` or `disabled_on` when placement should be restricted. For example, the [theme block examples section](sections/home_theme_blocks.liquid) allows one instance on the home template.
- Some global JavaScript objects like [window.Shopify](https://shopify.dev/docs/api/consent-tracking) are given by Shopify's generated code with [{{ content_for_header }}](https://shopify.dev/docs/storefronts/themes/architecture/layouts#content_for_header), and  global JS and CSS files are accessible with [the hosted file filters](https://shopify.dev/docs/api/liquid/filters/shopify_asset_url).
- [Gift card template](https://shopify.dev/docs/storefronts/themes/architecture/templates/gift-card-liquid) has the specific implementation with its own layout to work with checkout.
- [Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates) used by the theme editor have naming rules to detect [each type](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types). For example, if you want to have multiple product templates, their names need to be `product.json` (default), `product.test1.json`, `product.test2.json`, .... etc. You can check it creating a new template from [the code editor](https://shopify.dev/docs/storefronts/themes/tools/code-editor).
- Note that if you connect your theme in the store to its GitHub repo., **Shopify bot automatically updates your GitHub code** which sometimes conflicts with your local change.

# Best Practices

- Start with the theme editor. If a merchant needs a new component, add a separately named section or block in a duplicate theme. Place it in the editor and hide the original to preserve its settings. Preview both the component and saved content again after a theme update.
- Expose editable text, images, and resource references through schema settings. Connect compatible dynamic sources for product-specific values. Check that a merchant can select, reorder, edit, and save the component in the editor.
- Keep custom font files in `assets/` and load them with `@font-face` and `asset_url`. This sample uses the `use_font` theme setting to toggle its [font stylesheet](assets/my_font.css.liquid).

See the [visual guide to theme customization](https://benzookapi.github.io/shopify-barebone-theme-sample/#best-practices) for a before-and-after example and handoff checks.

# Disclaimer
- This code is fully _unofficial_ and NOT guaranteed to pass [the public theme review](https://shopify.dev/docs/storefronts/themes/store/review-process/submit-theme) for Shopify theme store. The official requirements are described [here](https://shopify.dev/docs/storefronts/themes/store/requirements).
- If you use this code for your production, **all responsibilities are owned by you**.
