# Product Trigger

Maya needs the Everyday Tote rule to apply only to that bag. The Personalized Tote takes longer to prepare and will have its own rule. Product Trigger lets her choose which products belong to each one.

Open a rule from **WowETA → ETA Delivery Rules**, then go to **Timing → Trigger**.

## Choose where the rule applies

- **All Products:** use the rule across your store.
- **Specific Collections:** use it for products in the collections you choose.
- **Specific Products:** select individual products.

For example, if all your made-to-order items belong to one collection, select that collection instead of picking each product separately.

## Select products or collections

1. Choose **Specific Products** or **Specific Collections**.
2. Click **Select Products** or **Select Collections**. If you already have items selected, use **Add More Products** or **Add More Collections**.
3. Search for the items you want and select them.
4. Click **Select**, then review the items shown in the rule.
5. Save your changes.

![Shopify product picker with the search and selection area highlighted](../docs/woweta-product-picker.svg)

*Search for your products, select them and click Select to add them to the rule.*

Changing the trigger type can clear your earlier selection. For example, switching from products to collections can remove the products you picked. Choose one trigger type per rule; there isn’t a combined product-and-collection option.

## When a product matches more than one rule

The current storefront checks matching product rules first, then collection rules, then an all-products rule. A rule must also meet its country, time and postcode conditions before it can appear.

Check any product that matches several rules, especially rules of the same type. The most recently created rule won’t necessarily be the one shown.

## Example: Separate suppliers with different preparation times

Maya’s Everyday Tote supplier packs orders in 2–3 working days. Her Personalized Tote supplier needs 4–6 working days to add the customer’s name and pack the bag. Both couriers initially take 7–12 working days, Monday–Friday.

If you put both suppliers under the same preparation time, the slower supplier’s products could show an estimate that is too early. Give each supplier a rule:

1. Create two Draft rules named **Everyday Tote** and **Personalized Tote**.
2. Choose **Specific Products** in each rule and select the matching tote.
3. Set preparation to **2–3 Days** for the first rule and **4–6 Days** for the second.
4. Set delivery to **7–12 Days** in both, then select the actual working days for each supplier and courier.
5. Save the rules and activate them when you’re ready to check the products.

Maya opens the Everyday Tote and Personalized Tote and compares their estimates. Check a product outside both groups too, particularly if you also have an all-products rule.

Use your suppliers’ own timings when you set this up. Selecting their products here controls the estimate; it doesn’t send orders to a supplier automatically.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
