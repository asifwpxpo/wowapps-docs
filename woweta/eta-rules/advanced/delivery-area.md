# Delivery Area

Maya learns that the Everyday Tote supplier needs fewer extra days to reach Australia than the Personalized Tote supplier. Delivery Area lets her change that country adjustment for one rule. It also has postcode conditions for rules limited to a smaller area.

Open your rule and go to **Advanced settings → Delivery area**. These settings need **Ultimate or an eligible older plan**.

## Extra days by country

Use this when one supplier needs different country delivery times from the rest of your store. For shared country times, use [Country Rules](../../delivery-country.md).

1. Enable **Extra days by country**.
2. Search **Add a country** and select the country.
3. Enter **Min days** and **Max days**. New rows start at 0 and 0.
4. Keep Max days equal to or greater than Min days, then save.
5. Open a matching product and select that country to check its dates.

A country entry here replaces the shared extra days for that country on this rule. It then adds to the rule’s base delivery time. Countries without their own entry can still use the shared country values.

![Rule country settings with Australia and extra days highlighted](../../docs/woweta-rule-country-days.svg)

*Australia has 2 minimum and 4 maximum extra days in this example.*

## Example: Use a faster country adjustment for one supplier

Maya’s shared Australia setting adds 5–10 days. The Everyday Tote supplier confirms that its route needs only 2–4 extra days beyond the usual 7–12-working-day courier range. The Personalized Tote still needs the shared adjustment.

Maya opens the **Everyday Tote** rule, enables **Extra days by country**, adds **Australia** and enters **Min days 2** and **Max days 4**. She saves, then selects Australia on the product page, just as Claire will.

That rule now uses the 2–4-day adjustment for Australia. Other rules can still use the shared 5–10-day adjustment. WowETA doesn’t add both country adjustments together, and the new value doesn’t replace the whole preparation and delivery estimate.

Check the dates against the rule’s working days and holidays. If your base timing uses Hours, also read the [calculation guidance](../preparation-and-delivery.md#understanding-the-calculation) before combining it with country Days.

## Delivery by postcode

Maya leaves this off for her general tote rules. If she later creates a separate message for a limited delivery area, postcodes can control where that message appears. The codes below illustrate that optional setup; they aren’t restrictions on Claire’s current order.

1. Enable **Delivery by postcode**.
2. Add the allowed codes or ranges in **Include**.
3. Add any exceptions in **Exclude**.
4. Press Enter or leave the field to finish each entry. You can also paste comma-separated entries.
5. Save the rule.

![Postcode settings with Include and Exclude fields highlighted](../../docs/woweta-postcode.svg)

*The example includes 2000, 2001 and 2002. The Exclude field shows 2002 being typed; finish the entry before saving.*

### Codes and ranges

You can enter exact codes or ranges such as `3000-3999` or `3000:3999`. Both endpoints are included. Codes and range endpoints can have up to 15 characters. The lists support up to 1,000 Include entries and 200 Exclude entries.

At least one Include entry must match. Exclude takes priority: if you include `3000-3999` and exclude `3500`, the message can appear for that range except 3500. An Exclude-only list won’t mean “everywhere except these codes.”

Matching ignores spaces at the start and end, reduces repeated spaces inside a code, and compares letters in uppercase. Use exact codes for letter-and-number postcodes unless you’ve checked the range you need. Wildcard matching isn’t documented.

### Check it on your store

Customers enter a postcode and select **Check**. They can use **Change zipcode** to try another one. The store remembers the last checked code during the session, so change or reset it between checks.

Try an included code, an excluded code, a code outside the range and an empty field. These settings control the message; keep the actual delivery areas and shipping rates up to date in Shopify.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../../support.md) for what to include.
