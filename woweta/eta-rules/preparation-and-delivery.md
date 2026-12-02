# Preparation and Delivery Time

The Everyday Tote is already made, but Maya’s supplier still needs 2–3 working days to pick and pack it. The courier then needs 7–12 working days. WowETA keeps these stages separate so Maya can include both in the estimate.

Open your rule from **WowETA → ETA Delivery Rules**, then select **Timing**.

## Set preparation and delivery

### Preparation time

Enter the shortest preparation time in **From** and the longest in **To**, then choose **Days** or **Hours**. Select the weekdays when you or your supplier prepare orders.

For example, if packing takes between two and three working days, enter **From 2**, **To 3** and **Days**.

### Delivery time

Scroll down to delivery and enter the courier’s **From**, **To** and **Unit**. Select the days the courier delivers. These can differ from your preparation days.

Use whole numbers of zero or more, and keep **To** equal to or greater than **From**. If you enter an invalid value, the app may change it, so check the fields before saving.

![Timing tab with preparation times, working days and holidays highlighted](../docs/woweta-timing.svg)

*Preparation and delivery each have their own times, units and working days.*

Save the rule, reopen it and check the product page. If you have country delivery settings, select the destination you want to check.

## Example: Build a dropshipping delivery estimate

Maya starts with the Everyday Tote, which its supplier sends directly to the customer. Preparation takes 2–3 working days, followed by 7–12 working days with the courier. Both initially work Monday–Friday.

Here’s how Maya sets up the Everyday Tote rule:

1. Create a **Draft** rule named **Everyday Tote** and select that product.
2. Set preparation to **From 2**, **To 3**, **Days**. Select Monday–Friday.
3. Set delivery to **From 7**, **To 12**, **Days**. Select Monday–Friday.
4. Review the holidays, time zone and cutoff time.
5. In **Message Design**, enter **Estimated delivery: {delivery_min_max}**.
6. Save, then activate the rule when you’re ready to check its product page.

When Claire opens the Everyday Tote, its estimate includes both stages. Use your supplier’s actual timings, and check an order date that crosses a weekend or holiday too.

## Understanding the calculation

WowETA uses your preparation time, delivery time, working days, business hours, cutoff, holidays and time zone. Country adjustments can add time as well. That means “three days” won’t always mean three calendar days from today.

In the current calculation, delivery starts from the **latest preparation date** when preparation is enabled. With a preparation range of 2–3 days, don’t calculate the earliest arrival by adding the courier’s minimum to the two-day preparation time.

Hourly timings can carry into the next working day. Country adjustments are entered in Days, and combining them with Hours can produce a much longer range than you expect. Check that combination on the saved product page and [contact support](../support.md) if the result doesn’t make sense.

When checking the dates, select the destination yourself and compare the result around cutoff, weekends and holidays. If the editor preview and product page disagree, send both results and your settings to support.

## Rule working days and holidays

Preparation and delivery each have a holiday list in **Timing**. To add a closure:

1. Under the stage you want to change, select **Add holiday**.
2. Choose **Dates** and enter a **Name**.
3. Select **Every year** only if the closure repeats each year.
4. Click **Add**, then save the rule.

Leave a stage’s holiday list empty to use [Global Holidays](../global-settings/holidays.md). Once you add a holiday to that stage, it uses its own list instead. Include all the holidays that stage needs, including any from the global list.

A rule can also use the shared working calendar until you give it its own schedule. Changing its weekdays or enabling its cutoff can make it use a separate calendar. Reopen the rule after saving to check the days and hours.

For time zone and cutoff, go to [Advanced settings → Schedule](advanced/schedule.md).

## Example: Handle weekends and a warehouse holiday

Later, the Everyday Tote courier adds Saturday deliveries. Its supplier still packs Monday–Friday and has a planned closure from 24 to 26 December. Maya updates this rule without changing the Personalized Tote’s calendar.

Maya keeps preparation at Monday–Friday and changes delivery to Monday–Saturday. She then checks which stage the closure affects:

- If both the warehouse and courier close, add the date to **Global Holidays** and leave both rule holiday lists empty.
- If only the warehouse closes, add the date to the preparation holiday list. Include every other holiday the warehouse needs to observe in that list too.

Save the rule and compare estimates around Friday, Saturday and the holiday. Check both ends of the delivery range.

A [visibility schedule](advanced/visibility.md#visibility-schedule) only changes when the message appears. Use the working calendar to change which days count toward preparation and delivery.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
