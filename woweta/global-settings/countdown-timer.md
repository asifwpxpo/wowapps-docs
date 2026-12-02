# Global Countdown Timer

Maya considers a countdown to the Everyday Tote supplier’s 2 PM cutoff. Her new installation uses the rule’s timer. This page explains the global timer available to older setups, so you can find the right controls for your store.

Go to **WowETA → Global Settings → Countdown Timer Configuration**.

Before changing the global timer, check which settings your rule uses. Stores installed on or after **29 September 2026** use [rule countdowns](../eta-rules/advanced/schedule.md#countdown-timer). On older installations, an enabled rule countdown takes priority over the global timer.

## Set up the countdown

1. Choose a display preset or **Custom Format**.
2. Choose what the timer counts down to.
3. Fill in the duration or end date and time.
4. Choose what happens when it ends, if that option is available.
5. Save and check a message containing `{timer}`.

![Global countdown controls with display format and end target highlighted](../docs/woweta-global-countdown.svg)

*Choose the timer’s appearance and deadline. The choices in a rule’s timer can differ.*

## Choose the deadline

| Target | What to enter or check |
| --- | --- |
| Next available cut-off time | Check the working calendar and cutoff |
| Until end of day (midnight) | Check the time zone used for the deadline |
| Set a specific duration | Enter Hours and Minutes |
| Countdown to a specific date | Choose End Date and enter End Time (24h) |
| Countdown to a specific time of day | Enter End hour, End minute and AM / PM |

For a specific date, **End Time (24h)** takes a whole hour from 0 to 23, not a value such as 14:30.

For a time of day, use an hour from 1 to 12 and minutes from 0 to 59, then choose AM or PM.

A specific-date countdown shows time remaining until that date. It doesn’t make your delivery calculation start from a fixed preorder release date.

## Custom format

Use these tokens to build your timer:

- `{days}`
- `{hours}`
- `{minutes}`
- `{seconds}`

For example, **{hours}h {minutes}m {seconds}s** displays the remaining hours, minutes and seconds.

## When the timer ends

For a specific duration, date or time of day, **When timer ends** lets you choose **Show 00:00:00**, **Hide the timer** or **Show an expiry message**. Cutoff and end-of-day timers don’t show that selector.

Read the whole message after the countdown ends. If the timer disappears, the words around it may remain, so make sure they still make sense.

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](../support.md) for what to include.
