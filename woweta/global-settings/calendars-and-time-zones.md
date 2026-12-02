# Storewide Calendars and Time Zone

Maya starts with Monday–Friday for preparation and delivery. Later, the Everyday Tote courier adds Saturday deliveries while its supplier still packs only on weekdays. Keeping the calendars separate lets her reflect that change.

Go to **WowETA → Global Settings** and find **Timezone** and **Workdays and Cut-Off Time**.

## Global time zone

Choose **Buyer Timezone (Default)** or a named time zone. This affects the dates and cutoff used in the calculation.

If your warehouse closes at a fixed local time, choose a time zone that fits that schedule. Save, then check the estimate for a customer in another region.

![Global Settings with the shared time-zone selector highlighted](../docs/woweta-timezone.svg)

*Choose the shared time zone here, then review the working calendar below.*

A rule can have its own named time zone, which takes priority. If one product shows an unexpected date or deadline, check its [Schedule settings](../eta-rules/advanced/schedule.md).

When relevant, check dates around midnight and daylight-saving changes too. A displayed GMT offset alone doesn’t tell you how every clock change will be handled.

## Working days and business hours

Choose **Use the same time for preparation and delivery** if your warehouse and courier follow the same schedule. Otherwise, choose **Set separate times for preparation and delivery**.

Maya’s two suppliers start with the same Monday–Friday schedule. When only the Everyday Tote courier adds Saturday deliveries, she changes that rule’s delivery calendar rather than changing the shared schedule for both suppliers.

1. Review all seven days and enable the working days.
2. Open each time field and choose the opening, closing or cutoff time.
3. Apply it with **This day only** or **All workdays** before closing the time picker.
4. Save Global Settings and reopen the page to check the times.

Closing the picker without applying the time discards that selection.

### Cutoff times

The cutoff is the deadline for an order to enter the current processing window. Orders placed later can move to the next working day.

Use a time that gives your team enough time to pack and hand over orders. Check the estimate just before and after cutoff, including the last working day before a closure.

A countdown by itself doesn’t mean an order will ship today. Its message should match your actual preparation time.

## Check rules with a different schedule

A rule without its own schedule can use this shared calendar. A rule with saved weekdays or hours of its own can work differently.

Open the rule’s [Timing tab](../eta-rules/preparation-and-delivery.md) to check its preparation and delivery days. For a one-off closure, add a [holiday](holidays.md) rather than changing your regular weekly schedule.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
