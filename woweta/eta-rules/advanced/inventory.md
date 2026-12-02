# Inventory

The navy Everyday Tote has run out. Before changing the message, Maya checks whether customers can still order that variant. Inventory settings handle both cases: sold-out items that can’t be bought and backorders that can.

Open your rule and go to **Advanced settings → Inventory**.

## When sold out

Use **When sold out** for a variant that customers can’t order.

Choose **Show the ETA**, or choose **Show a message instead** on a paid plan and enter your text. For example:

> This item is currently unavailable.

Save the rule and open that exact variant on your store. If you also use a [global stock notice](../../global-settings/out-of-stock.md), check which message appears.

## When selling continues out of stock

Use this setting when a variant has no stock but Shopify still lets customers buy it. The variant must have **Continue selling when out of stock** enabled in Shopify.

On Free, you can choose **Hide the ETA** or **Show the ETA**. On **Ultimate or an eligible older plan**, Show ETA also lets you add **Extra days** for restocking. A value of zero adds no restocking delay.

![Inventory settings with Show the ETA and 3 Extra days highlighted](../../docs/woweta-inventory.svg)

*This example keeps the ETA visible and adds three days for restocking.*

## Example: Account for a short restocking delay

The navy Everyday Tote sells out. Its supplier confirms that allowing three extra days covers the restocking delay. Maya wants to keep taking orders for that variant and include the extra wait in its estimate.

1. Maya confirms that Shopify allows continued sales for the navy Everyday Tote variant.
2. She opens **When selling continues out of stock** in the Everyday Tote rule.
3. Choose **Show the ETA** and, on a supported plan, enter **3 Extra days**.
4. Review your normal preparation and courier times, then save.

With Days-based delivery, those extra days extend the delivery range using the delivery calendar. They aren’t a separate restocking stage with its own schedule.

Check an in-stock variant, the backorder variant and a sold-out variant that can’t be purchased. Each should show the message intended for that case.

Use the three-day example only if it matches your restocking time. If you don’t know when stock will arrive, choose **Hide the ETA** until you have a useful estimate.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../../support.md) for what to include.
