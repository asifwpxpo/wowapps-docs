# Create a Delivery Rule

Maya starts with the Everyday Tote. She needs a rule that selects that product, includes its supplier’s packing and courier time, and shows a clear message before a customer buys.

Her Personalized Tote needs longer preparation, so she’ll create its rule next. For now, follow the Everyday Tote setup and use your own product’s timings.

## Before you start

Have your preparation time, courier delivery time and working days ready. Include any planned closures. Start with one product so you can check the result before adding more.

## Set up the rule

Open **WowETA → ETA Delivery Rules** and select **Add Delivery Rule**.

![ETA Delivery Rules list with Add Delivery Rule and rule actions highlighted](../docs/woweta-rules-list.svg)

*Start a new rule with Add Delivery Rule. Use the row menu to edit, duplicate or delete an existing one.*

### Step 1: Name your rule and choose the products

Enter **Everyday Tote** as the name for Maya’s example and keep the status as **Draft**. The name helps you find the rule later. If the name field only shows sample text, type your own name before saving.

In **Timing → Trigger**, choose **Specific Products** and select the Everyday Tote, or your own first product. You can also choose a collection or all products. See [Product Trigger](product-trigger.md) for those options.

### Step 2: Enter preparation and delivery times

Maya sets preparation to **From 2**, **To 3**, **Days**, then delivery to **From 7**, **To 12**, **Days**. Both stages initially use Monday–Friday. Enter the matching details for your product.

Preparation is the time before you hand over an order. Delivery is the time the courier needs after that. If you pack orders Monday–Friday but your courier also delivers on Saturday, choose different working days for the two stages.

![Timing tab with the rule name, preparation time and working days highlighted](../docs/woweta-timing.svg)

*Set preparation first, then scroll down to delivery. Use your own timings in place of the sample values.*

Review the holidays under each stage. Cutoff time and time zone are under **Advanced settings → Schedule**. The [timing guide](preparation-and-delivery.md) explains how these settings work together.

### Step 3: Write the message

Open **Message Design** and choose **Classic** for a timeline or **Minimal** for a message alone. A useful first message is:

> Estimated delivery: {delivery_min_max}

The shortcode adds the calculated date range. If you use timeline steps, choose the right date for each label. “Ready to ship,” for example, should use a preparation date.

### Step 4: Save and add the message to your theme

Save the rule as **Draft**, then reopen it to check your products, timings and message. If you use country delivery times, select a country in the preview too.

Follow [Product Page Placement](../global-settings/product-placement.md) to add WowETA to the product’s theme template. A Draft rule won’t appear on the store yet.

### Step 5: Activate the rule

Check that **Global Settings → App status** is **Enabled**. Change the rule to **Active** and save.

Open the product page and check the dates, message and layout on desktop and mobile. Open a product outside the rule as well. If something needs more work, return the rule to Draft while you adjust it.

## Ready to publish

Before you use the rule for more products, compare its dates with your working days, cutoff and holidays. The [calculation guide](preparation-and-delivery.md#understanding-the-calculation) covers common surprises, including country days used with hourly timings.

If you also want a cart message or an order email, follow [Delivery Updates and Email](../global-settings/delivery-updates.md) and check each place separately.

## Manage existing rules

Use the rule list to search, filter by status, edit or duplicate a rule. A Draft rule may appear as **Inactive** in this list.

To pause a rule, change it to Draft. **Delete** permanently removes it. If you use a bulk status action, check the selected rules before applying the change.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
