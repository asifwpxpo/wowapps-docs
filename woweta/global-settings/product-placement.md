# Product Page Placement

Maya has saved her Everyday Tote rule as Draft. Next, she needs a place for its message on the product page. She adds WowETA near the product details so Claire can read the estimate before choosing Add to cart.

Open **WowETA → Global Settings**.

![Global Settings with App status and product installation controls highlighted](../docs/woweta-integration.svg)

*Use App status to turn on WowETA, then choose the installation option for your theme.*

## Enable WowETA

If **App status** is Disabled, click **Enable** and check for the **Enabled** badge. This change saves immediately.

You’ll still need to save any changes you make in Shopify’s theme editor.

## Add a product app block

Use an app block if your theme’s product section supports it.

1. Click **Add Block** in Global Settings, or open the product template in Shopify’s theme editor.
2. Choose the template assigned to your product.
3. Add **WowETA Estimated Delivery** to a supported product-information section.
4. Move the block to the position you want and save the theme.
5. Open a product with an Active rule and check the message on desktop and mobile.

Use WowETA to edit the message and dates. Use the theme editor to move the block. A working app block doesn’t need a second manual placeholder in the same place.

## Use the product embed and a manual placeholder

Some themes or page builders need you to add the display location manually. Make a backup copy of the theme before editing its code.

1. In Global Settings, click **Embed App**.
2. In the theme’s **App embeds** panel, enable **WowETA Estimated Delivery** and save the theme.
3. Return to **Global Settings → Embed App Manually** and copy the product placeholder.
4. Paste it into the product template’s Liquid code or a supported Custom Liquid block, then save.
5. Check that App status is Enabled and your rule is Active, then open the product.

The product placeholder is:

```html
<div class="woweta-delivery-template"></div>
```

This marks where the message should appear. The enabled product app embed loads the widget and calculates its dates; the placeholder alone won’t do that.

The **WowETA Collection ETA** embed is for collection cards. Follow [Collection Page ETA](collection-eta.md) for that setup.

## Check the placement

Check a long date range, the country selector if you use it, and the layout on a phone.

If the message is missing, make sure you edited the theme and template the product actually uses. If it appears twice, look for an app block and a manual placeholder showing it in the same area.

The [FAQ checklist](../faq.md#why-is-the-eta-widget-missing) covers other reasons a message may not appear.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
