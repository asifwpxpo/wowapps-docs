# Schedule

The Everyday Tote supplier stops accepting orders for its current processing window at 2 PM local time. Maya uses Schedule to set that rule’s time zone and cutoff. She can also add a countdown to the same deadline.

Open your rule and go to **Advanced settings → Schedule**. Preparation and delivery weekdays and holidays are in [Timing](../preparation-and-delivery.md).

![Schedule settings with the time zone and cutoff controls highlighted](../../docs/woweta-cutoff.svg)

*Choose this rule’s time zone and cutoff here. The visibility schedule is a separate setting.*

## Timezone

Choose the time zone used to calculate dates and cutoff times. The dropdown includes **Buyer’s timezone** and named time zones. Select one directly; there’s no separate switch to enable it.

A named time zone on the rule takes priority. When a named rule zone doesn’t apply, the [global time zone](../../global-settings/calendars-and-time-zones.md) and the buyer’s clock can affect the result.

For example, a warehouse that closes at a fixed local time needs a cutoff that still makes sense for customers abroad. Save your choice and check the product page around midnight or a daylight-saving change if those affect your store.

## Countdown timer

A countdown can show customers how long remains until a cutoff or another deadline.

1. Open **Countdown timer** and enable it if your editor shows a checkbox.
2. Under **Count down to**, choose **Cut-off time**, **End of day**, **Fixed duration** or **Time of day**.
3. For Fixed duration, enter **Hours** and **Minutes**. For Time of day, choose the time from the dropdown. For Cut-off time, check the rule’s cutoff and time zone.
4. Choose **Timer format**. If you choose Custom, fill in **Custom format**.
5. If **At zero** is available, choose **Keep at zero** or **Hide**.
6. Add `{timer}` to your message in Message Design and save.

A custom timer can use `{days}`, `{hours}`, `{minutes}` and `{seconds}`. For example:

> {hours}h {minutes}m {seconds}s

Check the message when the countdown ends. Hiding the timer can leave the words around it on screen. Also, editing the preview can restart a fixed-duration countdown.

### If your timer controls look different

Stores installed on or after **29 September 2026** use countdown settings from each rule. They may not show the older enable or At zero controls. Upgrading a plan doesn’t change the installation date.

Older installations can use the [global countdown](../../global-settings/countdown-timer.md) unless a rule countdown is enabled. The global specific-date option isn’t available in every rule editor.

## Cut-off time

The cutoff is the last time an order can enter that processing window. For example, if packing for the day ends at 2 PM, use a deadline that leaves enough time for the courier handoff.

1. Enable **Cut-off time** when the rule needs its own schedule.
2. Set the preparation opening and cutoff times. Choose **Different time each day** if they vary by weekday.
3. Review the working days in Timing; the table uses those days.
4. Use **Delivery time shown** if you want a separate time printed beside the delivery date, and fill in its table.
5. Save and reopen the rule.

Check an order just before and after cutoff, especially before a weekend or holiday.

If Cut-off time appears enabled again after you turned it off, check the saved weekdays. When they differ from the global calendar, the rule can keep its own schedule and show the control as enabled. Compare the days and hours with what you intended, and contact support if they are still wrong.

A rule without its own schedule can follow the [global calendar](../../global-settings/calendars-and-time-zones.md).

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../../support.md) for what to include.
