# Translation

Claire lives in Australia and prefers to shop in French. Maya publishes French in Shopify, then uses WowETA Translation to write the delivery messages Claire will read. The country choice and language choice remain separate.

Maya translates **Estimated delivery: {delivery_min_max}** as **Livraison estimée : {delivery_min_max}**. Claire reads the French words, while WowETA supplies the dates.

Open **WowETA → Translation**. You may find it under **View more**. This feature needs a **paid subscription**.

The Language selector at the top of a rule editor changes the admin interface. Use Translation for the text customers see.

## Add the language in Shopify

First, open Shopify’s language and market settings. Add the language, make it available for the right storefront or market, and publish it. Check that you can open your store in that language, then return to WowETA.

A URL path such as `/fr/` belongs to the storefront language setup. It isn’t a WowETA shortcode. The customer’s language and delivery country are separate choices.

## What you can translate

| Content | Where to translate it |
| --- | --- |
| Main rule message | Template Message for that rule |
| First three timeline positions | The rule’s step-label fields |
| Vacation notice | Vacation Message |
| Global stock notice | Out of Stock Message |
| Global delivery updates | Delivery Updates Message |

The current editor doesn’t have fields for the fourth timeline position, global delivery label, rule Cart & checkout Heading or Message, collection message, or rule-specific stock replacement text.

Translating the main message won’t translate every other field. Check the places you use and ask support about any text without a translation field.

## Add or edit a language

1. Check your default language. Use **Change default** only if you want to change the base editing language.
2. Choose **Manage languages → Add a language**, or click the pencil beside an existing language.
3. Select the language you published in Shopify.
4. Keep **Status** as **Inactive** while you write the translations.
5. Save with **Add Language** or **Save Translation**, as shown.

![Translation page with language management controls highlighted](docs/woweta-translation-list.svg)

*Add a language or open an existing one to write its translations.*

When you’re ready, return to the language’s main screen, set **Status** to **Active** and save. If you’re inside a rule translation, use the back arrow to return to the language screen first.

Inactive translations use the default content. Deleting a language is a separate action.

## Translate individual rules

1. Open the language and choose **Translate Rules**.
2. Click **Add** or **Edit** beside the rule you want.
3. Translate **Template Message**, keeping its shortcodes unchanged.
4. Translate the available step labels.
5. Click **Save Translation**, then use the back arrow to choose another rule.

![Rule translation editor with the French message field highlighted](docs/woweta-translation-rules.svg)

*The default message is on the left. Write the translation in the field on the right.*

In Maya’s French message, the words change but **{delivery_min_max}** stays exactly the same, including its braces. Keep country and timer shortcodes unchanged too.

![Rule translation editor with the first three timeline labels highlighted](docs/woweta-translation-steps.svg)

*Translate the labels used in your rule. This example shows Ordered, Shipped and Delivered.*

## Translate global content

Open **Translate Global Settings** for the language. Fill in the notices your store uses, then save.

### Vacation Message

Translate the closure notice and use the same reopening dates as the original.

![Global translation editor with Vacation Message highlighted](docs/woweta-translation-global.svg)

*Write the translated vacation notice on the right.*

### Out of Stock Message

Translate the shared notice for unavailable products. Check it on the sold-out variant you intend to use. Products that can still be ordered use separate backorder settings.

![Global translation editor with Out of Stock Message highlighted](docs/woweta-translation-global-stock.svg)

*Use the default stock notice on the left as your reference.*

### Delivery Updates Message

Translate the shared delivery message and leave shortcodes such as **{delivery_min_max}** unchanged.

![Global translation editor with Delivery Updates Message highlighted](docs/woweta-translation-global-mini.svg)

*Translate the words around the shortcode. A rule’s cart message is a separate field.*

## Verify the localized storefront

Save and activate the language, then open your published store in that language. Use a product with the translated Active rule.

Read the main message, timeline labels and any global notices. Make sure the shortcodes have become dates or country information, and check the layout on a phone.

Compare the default language and any missing or inactive translations too. The rule preview has no language picker, so changing the admin language won’t show you the translated customer page.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](support.md) for what to include.
