# Getting Started

Maya wants to add a delivery estimate to the Everyday Tote before setting up the rest of her bag shop. Its supplier needs **2–3 working days** to prepare an order, and the courier needs **7–12 working days**. Both initially work Monday–Friday.

We’ll use that first product here. For the rest of her journey, including the Personalized Tote and Claire’s order from Australia, see [Maya’s Full Store Setup](choose-a-workflow.md).

## Step 1: Install WowETA

Maya opens the [WowETA listing in the Shopify App Store](https://apps.shopify.com/estimated-delivery-date-eta), chooses her store and completes the installation. She then goes to **Shopify admin → Apps → WowETA**.

If you already have WowETA installed, start with the next step.

## Step 2: Create the Everyday Tote rule

Maya opens **ETA Delivery Rules → Add Delivery Rule**, enters **Everyday Tote** as the name, and chooses **Specific Products** to select that product.

She sets preparation to **From 2**, **To 3**, **Days**, and delivery to **From 7**, **To 12**, **Days**. She selects Monday–Friday for each stage.

In **Message Design**, she writes:

> Estimated delivery: {delivery_min_max}

WowETA replaces **{delivery_min_max}** with the delivery date range. Maya saves the rule as **Draft** while she finishes the theme setup.

Use your own supplier’s times for your first rule. See [Create a Delivery Rule](eta-rules/create-rule.md) for the full steps.

## Step 3: Add the message to the product page

Maya goes to **Global Settings → Add Block**. In the theme editor, she opens the template used by the Everyday Tote and adds **WowETA Estimated Delivery** near the product details. She saves the theme.

If your theme needs a manual setup, follow [Product Page Placement](global-settings/product-placement.md).

## Step 4: Turn on the rule and check it

Maya checks that **App status** in Global Settings is **Enabled**. She returns to the rule, changes it to **Active** and saves.

She opens the Everyday Tote on desktop and mobile. The dates should reflect both packing and courier time, and the message should be easy to read. She also opens the Personalized Tote to make sure it hasn’t picked up this first rule.

If anything needs adjusting, Maya returns the rule to Draft while she works.

## Next: Set up the second product

The Personalized Tote needs **4–6 working days** of preparation. Maya creates a separate rule so customers don’t see the shorter preparation time for that bag.

Continue with [Product Trigger](eta-rules/product-trigger.md#example-separate-suppliers-with-different-preparation-times), or follow the [full store setup](choose-a-workflow.md) through to the customer’s order email.
