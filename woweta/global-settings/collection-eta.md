# Collection Page ETA

Claire first finds the bags on a collection page. Maya wants a short estimate on each card so Claire can check delivery information before opening a product. Collection Page ETA adds that message.

This feature needs **Ultimate or an eligible older plan**. You’ll also need to add the collection embed and snippet to your theme.

Go to **WowETA → Global Settings → Collection Page ETA Message**.

## Write the collection message

Keep the message short so it fits on a product card. For example:

> Estimated delivery: {delivery_min_max}

Supported variables include `{delivery_min}`, `{delivery_max}`, `{delivery_min_max}`, `{minDays}` and `{maxDays}`.

Save Global Settings after editing the message.

![Collection Page ETA Message settings highlighted](../docs/woweta-collection.svg)

*Write the card message here, then complete the theme setup below.*

## Add it to your theme

1. Open the theme’s **App embeds** panel.
2. Enable **WowETA Collection ETA** and save.
3. Follow the app’s instructions to place the collection placeholder inside your product-card snippet.
4. Save the theme changes and open a collection page.

The placeholder is:

```liquid
<div class="woweta-collection-eta"
  data-product-id="{{ card_product.id }}"
  data-product-available="{{ card_product.available }}"></div>
```

Your theme may call the product **card_product** or **product**. Use the variable available in the snippet you’re editing. If you’re unsure which one to use, ask support before adding it.

## Check the product cards

Open a collection with several products, including available and sold-out items. Check the dates and text on desktop and mobile, where the cards are narrower.

New rules use the global collection message. An older rule may still have a separate collection message if it was already enabled. Not seeing that older setting on a new rule doesn’t mean your upgrade failed.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
