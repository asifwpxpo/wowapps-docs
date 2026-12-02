# Message Design

Maya has entered the delivery times. Now she needs to explain them to Claire. Message Design lets her show when a bag should be ready to ship and when it may arrive, either as a short message or with a timeline.

Open your rule from **WowETA → ETA Delivery Rules** and select **Message Design**.

## Templates and message text

Choose a template, then pick the layout that suits your product page:

- **Classic — With steps:** show a message and a timeline.
- **Minimal — Message only:** show a compact message without the timeline.

In Classic, you can show or hide the message bar separately from the timeline. Hiding the bar can leave the steps visible. Minimal keeps the message bar on.

Maya writes a message that explains both stages to Claire:

> Ready to ship: {prep_min_max}. Estimated delivery: {delivery_min_max}.

The words explain what the dates mean, and the shortcodes fill in the dates. Replace any sample promises, such as free shipping or same-day dispatch, with wording that matches your service.

Use the toolbar to adjust font size, bold, italic, underline, colors, lists and alignment. You can also add emoji and shortcodes. Save the rule and check how the message wraps on a phone.

## Country selector

The country selector lets shoppers choose a destination and see its estimate. This is useful when delivery takes longer to some countries than others.

First, add at least one country entry in [Country Rules](../delivery-country.md) or the rule’s [Extra days by country](advanced/delivery-area.md#extra-days-by-country). Then:

1. Turn on **Show country selector** in Message Design.
2. Save the rule and open a matching product.
3. Select a country and check its name and delivery dates.
4. Try another country and check the message before any selection is made.

Turning on the selector doesn’t create country entries or change where Shopify allows you to ship.

## Shortcodes

A shortcode is a small piece of text that WowETA replaces with a date, country or timer. Place your cursor in the message and use **Shortcode** to insert one.

| Shortcode | What it shows |
| --- | --- |
| `{today}` | Today’s date in the time zone used for the calculation |
| `{prep_min}` | Earliest preparation date |
| `{prep_max}` | Latest preparation date |
| `{prep_min_max}` | Preparation date range |
| `{delivery_min}` | Earliest delivery date |
| `{delivery_max}` | Latest delivery date |
| `{delivery_min_max}` | Delivery date range |
| `{flag}` | Country flag |
| `{country}` | Country name |
| `{timer}` | Countdown |

Keep the spelling, lowercase letters and braces exactly as shown.

Here are a few messages you can adapt:

- Estimated delivery: {delivery_min_max}
- Ready to ship: {prep_min_max}. Estimated delivery: {delivery_min_max}.
- Estimated delivery to {country}: {delivery_min_max}.

If you include a country name, check the country selected when the page first opens. It may not be the destination your customer wants.

## Message icons

You can add a bundled icon beside the message text on **Ultimate or an eligible older plan**. These are separate from the built-in timeline icons.

1. Place the cursor where you want the icon in the message.
2. Click the icon button beside the emoji button.
3. Choose an icon, then save the rule.
4. Check its size and position on desktop and mobile.

![Message editor with the bundled icon button and picker highlighted](../docs/woweta-custom-icons.svg)

*Use the highlighted toolbar button to add an icon inside the message. If the thumbnails are blank, check that the picker has loaded before choosing one.*

For icons beside timeline steps, see [Timeline Steps and Appearance](timeline-and-appearance.md).

## Cart and checkout message

Claire may want to check the dates again after adding both totes to her cart. Maya can use **Cart & checkout** in Message Design if either rule needs a different message from the shared one.

1. Enable **Cart & checkout**.
2. Enter a **Heading** and **Message**, keeping any date shortcodes unchanged.
3. Save the rule.
4. Add the product to the cart and check the message beneath the correct item, in both the cart drawer and full cart.

Heading and Message are plain text fields. The rich-text toolbar is for the main product message.

When this rule message is enabled and filled in, WowETA uses it before the [global Delivery Updates Message](../global-settings/delivery-updates.md). Check checkout, order pages and email separately; the email needs its own setup.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
