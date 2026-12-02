# Global Delivery Updates and Email

Claire adds an Everyday Tote for herself and a Personalized Tote as a gift. Maya wants the cart and confirmation email to show the right delivery information beneath each bag. Delivery Updates provides the shared item message and email setup.

Go to **WowETA → Global Settings → Delivery Updates Message**.

## Set the shared message

1. Enable **Delivery Updates Message**.
2. Fill in **Label (shown in cart)** and **Enter delivery update message**.
3. Save Global Settings.
4. Add a matching product to the cart and check the estimate beneath that item.

For example, use **Delivery estimate** as the label and **Estimated delivery: {delivery_min_max}** as the message. Both fields are plain text. Keep the date shortcode unchanged.

![Global Settings with Delivery Updates Message and other notice switches highlighted](../docs/woweta-global-stock.svg)

*Enable Delivery Updates Message to open the shared label and message fields.*

If a rule has its own enabled, filled-in [Cart & checkout message](../eta-rules/message-design.md#cart-and-checkout-message), that message takes priority. The global message is used when the rule doesn’t supply one.

## Validate a cart with different supplier groups

Claire adds an Everyday Tote for herself and a Personalized Tote as a gift. Their preparation times differ, and each rule has its own Australia adjustment. Maya checks each item so the earlier estimate doesn’t look like a promise for both bags.

1. Add the Everyday Tote and Personalized Tote from their own product pages, with Australia selected.
2. Compare each item’s message in the cart drawer and full cart with the estimate on its product page, using the same destination.
3. Try any quick-add, bundle, multi-item add or **Buy Now** options your store offers.
4. Check the wording again after a date or cutoff changes.
5. Use a test order to check checkout, order pages and email.

The message is saved with the item when it’s added to the cart. It isn’t a delivery date that keeps updating for the whole order. Multi-item add flows need care because several items can receive the message calculated at that moment.

## Check checkout and order pages

Check the actual checkout, thank-you page and order-status page your customers use. A message working in the cart doesn’t confirm it appears in all those places.

Available setup can depend on the Shopify plan and theme. Use a test order to follow the customer’s path; a theme editor’s sample checkout won’t show the whole journey.

## Add delivery information to the order confirmation email

The email setup reads the delivery information saved with each order item. Turning on the global message doesn’t add this to your email template automatically.

1. Save the shared Delivery Updates Message, then find **Integrate Delivery Updates in Email**.
2. Click **Copy Code** to copy the snippet for your delivery label.
3. Open the order-confirmation-template link. You can also go to **Shopify Settings → Notifications → Customer notifications → Order confirmation → Edit code**.
4. Make a backup copy of the existing email template.
5. Find the item description section named `order-list__product-description-cell` in the app instructions. Place the snippet where the current item is available as `line`, before the `expand_bundles` block if that block is present.
6. Preview the layout, then save.
7. Check the email from a test order with a matching product. The estimate should appear beneath the correct item.

Shopify’s preview or test email may use sample data without a WowETA estimate. Use the test order to check the actual saved information.

### Match the delivery label

The snippet reads `line.properties` and looks for a matching label. If your rule’s **Heading** differs from the global **Label**, check that the snippet looks for the label saved on that order item. A mismatch can leave the email estimate empty.

Some templates have several item sections for bundles or delivery groups. If you can’t find the named section or the `line` variable, ask support where to place the snippet. Also check that the template doesn’t already show the same delivery information, which could make it appear twice.

See [Shopify’s notification customization guide](https://help.shopify.com/en/manual/fulfillment/setup/notifications/customizing-notification-template) for help with the template editor.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
