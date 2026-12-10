# Snowline: a Shopify theme for a snowboard shop

Snowline is an Online Store 2.0 theme for a fictional snowboard and gear shop. It started from Shopify's [Skeleton theme](https://github.com/Shopify/skeleton-theme) and was built against Shopify's sample snowboard catalogue.

It's the first of two portfolio themes. The second, [Calibre](https://github.com/codeswind/calibre-shopify-theme), is a luxury watch boutique built with the same approach and pushed further.

![Homepage with falling snow, mountain layers and a live-looking snow report](docs/screenshots/home.jpg)

## Highlights

**Board size finder.** Riders set their height, weight, riding style and ability, and the finder recommends a board length range with a one-line reason ("You're heavier than average for your height, so a slightly longer board…"). The result is announced to screen readers.

![Board size finder on a phone, recommending 172–176 cm](docs/screenshots/board-finder-mobile.jpg)

**Spec sheet riders already understand.** Ability uses trail-sign markers (green circle, blue square, black diamond), flex is a 1–10 meter, and profile, terrain and shape sit in a grid. Every spec can be connected to a product metafield in the theme editor, so each board shows its own values.

![Product page with ability, flex, profile, terrain and shape](docs/screenshots/product.jpg)

**A cart drawer that sells.** A free-shipping meter, recommended add-ons from Shopify's Product Recommendations API (products already in the cart are filtered out), quantity steppers, and a discount code field that explains when a code doesn't apply.

![Cart drawer with free-shipping meter, two boards and a "Complete your setup" suggestion](docs/screenshots/cart-drawer.jpg)

**Shopping extras.**
- Quick view: a product's buy form opens in a dialog without leaving the collection.
- Predictive search: results appear as you type.
- A sticky buy bar on the product page.
- Filters and sorting from Shopify's storefront filtering, updated without a page reload.
- Cross-page View Transitions.
- Merchant-editable colour schemes.

## How it's built

- **Liquid sections and blocks** with schemas, so merchants can rearrange and edit every page in the theme editor.
- **Web Components, no framework or build step.** Interactive pieces are small custom elements, such as `board-finder`, `cart-drawer`, `cart-upsell`, `cart-discount`, `predictive-search`, `facet-results`, `sticky-buy-bar` and `snow-fall`. Shared cart behaviour lives in `assets/theme.js`, and section-specific code sits next to its Liquid in `{% javascript %}` tags.
- **Section Rendering API.** Quick view, cart upsells and filter results fetch server-rendered HTML (`?section_id=`), so markup is defined once in Liquid.
- **Progressive enhancement.** Filters work as a plain GET form, and the custom elements upgrade them to AJAX updates with `history.pushState`.
- **Fully translatable.** Every string goes through `locales/en.default.json`, and editor labels through `en.default.schema.json`.
- **Quality checks.** `shopify theme check` passes with no offences.

Two Shopify quirks came up while building it:

- **Discount codes.** In some cases Liquid's `cart.discount_codes` came back empty while `/cart/update.js` listed the codes, so the discount list is rendered from the Cart API response.
- **Translations used in JavaScript.** The `t` filter HTML-escapes any key that doesn't end in `_html`, so strings passed to JavaScript use `_html` keys.

## Run it

```sh
shopify theme dev --store <your-store>.myshopify.com
```

The theme expects a catalogue like Shopify's sample snowboard data. Board specs come from the product page's "Board specs" block, which you can connect to metafields.

## Credits

- Starting point: Shopify [Skeleton theme](https://github.com/Shopify/skeleton-theme), see `LICENSE.md`.
- Product images: Shopify's sample snowboard catalogue.
