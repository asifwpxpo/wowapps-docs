# Maya’s Full Store Setup

Maya sells bags through her Shopify store. She wants customers to know when an order may arrive before they buy, without having to message her for every product.

In this fictional walkthrough, we’ll help her set up WowETA, follow a customer’s order, and handle the changes that come after launch. You can follow the same steps using your own products and delivery times.

## 1. Maya gathers her delivery details

Maya starts with two products supplied by two different teams:

| Product | Preparation | Courier delivery | Starting working days |
| --- | --- | --- | --- |
| Everyday Tote | 2–3 working days | 7–12 working days | Monday–Friday for both stages |
| Personalized Tote | 4–6 working days | 7–12 working days | Monday–Friday for both stages |

The Everyday Tote is already made, but its supplier still needs time to pick, pack and hand it over. The Personalized Tote takes longer because the second supplier adds the customer’s name before packing it.

Maya keeps preparation and courier time separate. She also confirms each supplier’s holidays and cutoff rather than working backward from an arrival date she hopes to offer.

**Your next step:** gather those details for one product. See [Preparation and Delivery Time](eta-rules/preparation-and-delivery.md).

## 2. She installs WowETA and starts with one product

Maya installs WowETA, opens **ETA Delivery Rules → Add Delivery Rule**, and names her first rule **Everyday Tote**.

She chooses **Specific Products**, selects the Everyday Tote and keeps the rule as **Draft**. Starting with one product makes it easier to spot a mistake before applying the setup more widely.

She enters 2–3 Days for preparation and 7–12 Days for delivery, with Monday–Friday selected for both. These are working-day inputs, not a promise that the bag will arrive a fixed number of calendar days from today.

**Follow along:** [Getting Started](getting-started.md) and [Create a Delivery Rule](eta-rules/create-rule.md).

## 3. She gives the personalized bag its own rule

Maya creates a second Draft rule called **Personalized Tote**. It selects only that product and uses 4–6 Days for preparation, followed by the same 7–12 Days for delivery.

Now the extra personalization time is included without slowing the estimate for the Everyday Tote. She checks that the two rules don’t accidentally select each other’s products.

**Follow along:** [Product Trigger](eta-rules/product-trigger.md#example-separate-suppliers-with-different-preparation-times).

## 4. She checks the clock, calendar and message

The Everyday Tote supplier’s order cutoff is 2 PM in the supplier’s local time zone. Maya chooses the matching named time zone in the rule and enters that cutoff. She checks the second supplier’s schedule separately.

In **Message Design**, she writes:

> Ready to ship: {prep_min_max}. Estimated delivery: {delivery_min_max}.

She chooses **Classic** and sets three timeline labels: Ordered, Ready to ship and Estimated delivery. Each label uses the matching date source. She chooses the fourth position’s visibility as needed.

For the store’s date style, she uses a format with the month written out. That helps customers avoid confusing the day and month.

Maya also considers a countdown to the order cutoff. Because she is setting up a new installation, she uses the rule’s countdown settings. She checks the message after the timer reaches zero before deciding to keep it.

**Follow along:** [Schedule](eta-rules/advanced/schedule.md), [Message Design](eta-rules/message-design.md), [Timeline Steps](eta-rules/timeline-and-appearance.md) and [Date Format](global-settings/date-format.md).

## 5. She adds WowETA to the product page

Maya opens **Global Settings → Add Block**, selects the product template and adds **WowETA Estimated Delivery** near the product details. She saves the theme and checks that App status is Enabled.

She returns to the first rule, changes it to Active and saves. Then she opens the Everyday Tote on a phone and a desktop. She reads the message and checks the dates against the supplier’s schedule.

She repeats the check for the Personalized Tote after activating its rule. If either result looks wrong, she returns that rule to Draft while she fixes it.

**Follow along:** [Product Page Placement](global-settings/product-placement.md).

## 6. Maya prepares for customers in Australia

Claire lives in Australia and is interested in both totes. Before showing country-specific estimates, Maya confirms that Australia is available in her Shopify shipping settings.

She adds a shared Australia adjustment of **5–10 Days** in Country Rules. Later, the Everyday Tote supplier confirms it needs only **2–4 extra days** on its Australia route.

Maya wants that supplier’s faster adjustment and French translations for her customers, so she reviews the paid plan and its terms before choosing Ultimate in this example.

In the Everyday Tote rule, she sets Australia to 2–4 extra days. This replaces the shared 5–10-day adjustment for that rule and country. The Personalized Tote continues to use the shared adjustment. Neither value replaces the product’s base delivery time.

She enables the country selector on both rules and checks Australia on each product page.

**Follow along:** [Country Rules](delivery-country.md), [Delivery Area](eta-rules/advanced/delivery-area.md#example-use-a-faster-country-adjustment-for-one-supplier) and [Plans and Usage](pricing-plans.md).

## 7. She checks whether any visibility limits are needed

Maya wants Claire to be able to read an estimate whenever she browses. She leaves country and time visibility restrictions off for these two rules. A warehouse being closed at night is a calendar issue, not a reason to hide the message at night.

She also leaves postcode conditions off because this setup is for her general shipping service. If she later offers a message for a limited delivery area, she can use included and excluded postcodes in a separate rule.

**Learn when to use them:** [Visibility](eta-rules/advanced/visibility.md) and [Delivery by postcode](eta-rules/advanced/delivery-area.md#delivery-by-postcode).

## 8. Claire browses in French

Claire prefers to read the store in French. Maya publishes French in Shopify, then writes the corresponding WowETA translations for each rule and the global notices she uses.

She translates the words around **{delivery_min_max}** and leaves the shortcode unchanged. She also translates the available timeline labels, saves and activates the language.

After adding the collection embed and product-card snippet, Maya checks a short delivery message on her collection cards. She checks collection wording separately because the current translation editor has no dedicated field for it.

Claire can browse the collection, open a tote, choose Australia and read the translated product message. The country choice changes the destination used for the estimate; the language choice changes the words she reads.

**Follow along:** [Translation](translation.md) and [Collection Page ETA](global-settings/collection-eta.md).

## 9. Claire adds both bags to her cart

Claire chooses an Everyday Tote for herself and a Personalized Tote as a gift. The bags have different preparation times, so Maya checks the message beneath each item.

Maya has enabled the shared Delivery Updates Message and written **Estimated delivery: {delivery_min_max}**. If she uses a separate cart message on either rule, she checks that message instead because it takes priority.

She tests the cart drawer, full cart and any quick-add options her theme provides. She checks the cart wording separately from the main French message because the translation editor has no dedicated rule cart-message fields.

The item estimates are saved when the products are added to the cart. Maya doesn’t present the earlier date as a promise that both bags will arrive together.

**Follow along:** [Cart messages](eta-rules/message-design.md#cart-and-checkout-message) and [Checking a mixed cart](global-settings/delivery-updates.md#validate-a-cart-with-different-supplier-groups).

## 10. Maya checks checkout and the confirmation email

Before relying on the setup for Claire’s order, Maya places a test order. She checks the actual checkout, thank-you and order-status pages separately.

For the confirmation email, she backs up the Shopify notification template and adds the snippet supplied by WowETA inside the correct order-item section. She checks that the snippet’s label matches the delivery information saved with each item.

She then reads the test order’s email. Each bag should have its own saved delivery information beneath it. If a label or message is missing, she fixes the setup and checks again.

That completes Claire’s path from browsing a product to reviewing her order. WowETA has shown estimates along the way; it hasn’t become a live parcel tracker.

**Follow along:** [Delivery Updates and Email](global-settings/delivery-updates.md).

## 11. Maya handles changes after launch

### The courier adds Saturday deliveries

The Everyday Tote courier later starts delivering on Saturdays. Its supplier still packs Monday–Friday, so Maya changes only that rule’s delivery weekdays to Monday–Saturday. The Personalized Tote keeps its original schedule.

### A holiday closure is coming

The Everyday Tote supplier closes from 24 to 26 December. Maya updates its preparation holiday list, including every other closure that stage needs. If a closure applies across the store, she uses global holidays and checks which rule stages still use the shared list.

For a closure affecting the whole store, she can also show a vacation notice. The notice explains the delay; the calendar handles the dates.

### The navy Everyday Tote runs out

Maya’s supplier confirms a restocking allowance of three extra days for the navy variant. If Shopify allows customers to keep ordering it, she uses **When selling continues out of stock → Show the ETA** and adds 3 Extra days.

If a sold-out variant can’t be ordered, she uses a stock notice instead. If she doesn’t know when more stock will arrive, she hides the backorder ETA rather than guessing.

**Follow along:** [Working days and holidays](eta-rules/preparation-and-delivery.md#example-handle-weekends-and-a-warehouse-holiday), [Vacation Mode](global-settings/vacation-mode.md), [Inventory](eta-rules/advanced/inventory.md) and [Out of Stock Notification](global-settings/out-of-stock.md).

## 12. She reviews the setup and knows where to get help

After the store has been running, Maya reviews Analytics. She records counts before and after a message change so she can compare activity over a known period. Views and clicks help her investigate; they don’t prove a sales increase or tell her how the courier performed.

She also checks her plan and usage before a sale. When a date looks wrong, she gathers the product, rule, country, time zone and calendar settings and contacts support with the expected and actual result.

Maya now has a repeatable routine: check a supplier’s timing, update the right rule, save it, and read the result as Claire would. She repeats that check when products, destinations or working days change.

**Continue with:** [Analytics](analytics.md), [FAQ](faq.md) and [Get Support](support.md).
