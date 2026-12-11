# 6. Keeping the noise down

The first week of a new monitor is always noisy. The work is deciding which noise is information.

## Retries before an alert

A single missed check is not an outage. Set **maximum number of check attempts** to 3 for most
services, so a device has to fail three times before it goes to a hard state and notifies. This
alone removes most of the flapping.

Do not do this for the services where a second matters, such as a UPS on battery.

## Delayed notifications

For services that are noisy but worth knowing about, delay the notification by 5 to 15 minutes.
The state is still recorded, the phone stays quiet unless it is real.

## Flapping detection

Turn it on for uplinks and access points. A link that goes up and down repeatedly is a cabling or
PoE problem, and you want one alert saying "flapping", not forty alerts saying "down, up".

## Downtimes

- **Planned maintenance**: set a downtime before you touch anything. It keeps the history honest.
- **Recurring downtimes**: for the nightly backup window, the weekly firmware window, anything that
  legitimately goes down on a schedule.
- Never leave a downtime running for weeks to silence a fault you have not fixed. That is how a
  monitor quietly becomes decoration.

## Tune the thresholds, do not delete the service

A switch that warns at 80 percent CPU when it idles at 78 percent will warn forever. Raise the
threshold to something that means something, and note why. Deleting the service hides the real
failure later.

## Review the noise weekly

Once a week, look at the week's alerts and sort them into three piles:

1. **Real and actionable** - keep.
2. **Real but never actionable** - change the threshold, or turn it into a daily digest.
3. **Not real** - fix the check, the parent, the credential or the device.

Then act on the piles. A monitor is a garden, not a building.

## The one thing to never do

Never silence an alert because it is annoying without deciding what it means. Every silenced alert
is a decision that you will find out some other way, and usually you will not.
