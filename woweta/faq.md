# FAQ

As Maya checks her store, she may find a missing message, an unexpected date or a difference between the product page and cart. These answers explain what to check, with links to the full guides.

## Setup and visibility

### Why is the ETA widget missing?

Check that **App status** is Enabled and the rule is Active. Then check these settings:

1. The product or collection is selected in the rule.
2. The product uses the theme template you edited.
3. The app block is in place, or the product embed is enabled and its placeholder has been added.
4. Country, time, postcode and stock settings allow the message to appear.
5. Your plan and remaining usage cover the settings you’re using.

Open the product again after each change. See [Product Page Placement](global-settings/product-placement.md).

### Which rule wins when targets overlap?

The current storefront checks matching product rules first, then collection rules, then an all-products rule. The rule must also meet its visibility conditions.

Check products that match several rules of the same type. The newest rule won’t necessarily appear. See [Product Trigger](eta-rules/product-trigger.md).

### Why is a paid control missing after upgrade?

Check both your plan and where the setting now lives. New rules use the global collection message, and newer installations can have different timer controls. Icons inside the message are also separate from timeline icons.

See [Plans and Usage](pricing-plans.md).

### Can I recover a deleted rule?

The Delete warning says the action can’t be undone. To pause a rule while keeping its settings, change it to **Draft** instead.

## Country and timing

### How do I show country specific dates?

Add the destination in Shopify’s shipping settings, enter its extra days in **Country Rules**, then turn on **Show country selector** in the rule’s Message Design. Select the country on a product page to check its dates.

Country days don’t create shipping rates. See [Country Rules](delivery-country.md).

### How does a country adjustment affect the date?

It adjusts the rule’s delivery time. If the rule has extra days for that country, they replace the shared country adjustment. Preparation, working days, cutoff and holidays still affect the estimate.

See [Delivery Area](eta-rules/advanced/delivery-area.md).

### Does the earliest delivery date use minimum preparation?

Not necessarily. The current calculation starts delivery from the latest preparation date when preparation is enabled. Check the dates shown on the saved product page rather than adding the two minimum values together.

See [Understanding the calculation](eta-rules/preparation-and-delivery.md#understanding-the-calculation).

### Can I combine rule Hours with country Days?

The app allows it, but the combination can produce a much longer delivery range than you expect. Check the saved product page and ask support if the dates don’t make sense.

### How do holidays affect dates?

A preparation or delivery stage uses global holidays when its own list is empty. Once you add a holiday to that stage, its own list replaces the global list.

Include every closure that stage needs and check the dates around the holiday. See [Global Holidays](global-settings/holidays.md).

### Why does Delivered show a preparation date?

The step label and its date are separate settings. Open the step in Message Design and check **Time value**. Use a delivery date for “Delivered,” or rename a preparation step to something like “Ready to ship.”

See [Timeline Steps](eta-rules/timeline-and-appearance.md).

### Why do dates differ from my expectation?

Check the times and units, selected country, time zone, working days, business hours, cutoff and holidays. Also look for rule settings that differ from the global ones.

Save and compare the editor preview with the product page. Send the expected and actual dates to [support](support.md) if they still look wrong.

### Why does cutoff appear enabled after I turned it off?

A rule with weekdays different from the global calendar can keep its own schedule. When you reopen it, cutoff can appear enabled again.

Check the saved weekdays and hours. See [Rule Schedule](eta-rules/advanced/schedule.md#cut-off-time).

### Why does the countdown vanish but its words remain?

**Hide at zero** can remove **{timer}** while leaving the surrounding words. Read the whole message after the timer ends and adjust the text if needed.

Check the timer used by that rule; global expiry choices don’t automatically replace the rule’s settings. See [Countdown timer](eta-rules/advanced/schedule.md#countdown-timer).

## Cart and order messages

### Is cart messaging available on Free?

Yes. Write the rule’s **Cart & checkout** message or use the global **Delivery Updates Message**, then add a product to the cart to check it.

See [Message Design](eta-rules/message-design.md#cart-and-checkout-message).

### Does working cart output confirm checkout and email?

No. Check checkout, thank-you, order-status and email separately. Email needs a notification-template setup. The available options can also depend on the Shopify plan and where you want the message.

See [Delivery Updates and Email](global-settings/delivery-updates.md).

### Can one ETA represent a mixed supplier cart?

Check each item’s message. A product that is ready to ship may arrive before one that is made to order.

Delivery information is saved when the item is added to the cart; it isn’t a constantly updated promise for the whole order. Check quick-add, bundle and bulk-add options too. See the [cart example](global-settings/delivery-updates.md#validate-a-cart-with-different-supplier-groups).

### What happens when the Free allowance runs out?

Free includes four rules and 5,000 monthly views. Check usage in the app and ask support how reaching the limit affects display before a busy sales period.

See [Plans and Usage](pricing-plans.md).

## Languages and operating limits

### Do I provide the translations myself?

Yes. Publish the language in Shopify, then enter your text in WowETA Translation. Keep shortcodes unchanged.

The rule editor’s Language selector changes the admin interface, not the customer’s message. See [Translation](translation.md).

### Does Vacation Mode stop sales or change dates?

Vacation Mode shows a notice. Update holidays, working days and timing separately if the closure affects your estimates. Don’t rely on the notice to block checkout.

See [Vacation Mode](global-settings/vacation-mode.md).

### Does a rule follow a shipping rate or supplier automatically?

No. You select the products or collections yourself. Naming a rule “Express” doesn’t connect it to an Express rate at checkout.

Use timings for the service you intend to describe and maintain the shipping options separately in Shopify.

### Can a countdown set a preorder release date?

A countdown shows time left until a deadline. It doesn’t set a fixed release date for the delivery calculation. Preparation ranges move with the order date.

### Does the timeline track parcels?

No. It shows estimated stages. Analytics records message views and interactions, rather than updates from a courier.

### What should I send to support?

Include the rule name, product or variant, theme and template, country, language, time zone and timing settings. Explain what you expected and what happened, with the steps and screenshots needed to see the issue.

See [Get Support](support.md).
