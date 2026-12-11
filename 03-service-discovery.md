# 3. Service discovery

A host that answers is not yet a host you are monitoring. Discovery turns it into services, and
services are what raise alerts.

## The first pass

1. Open the host, **Service discovery**, run a **full service scan**.
2. Read the list before accepting it. A Cisco switch will offer interfaces, CPU, memory,
   temperature, power supplies and fans. A camera may offer one ping service. Both are fine.
3. **Accept all**, then **Fix all**, then **Activate changes**.
4. Wait one check cycle and look at the host. Services in `PEND` or `UNKNOWN` need a decision, not
   patience.

## What to remove

Delete services you will never act on. Common candidates in a hotel:

- Interfaces that are down and permanently unused (a spare port on every access switch).
- Individual guest room TVs, if you would rather watch the TV system as a whole.
- Sensors that always report the same useless value on cheap hardware.

Keep anything that would make you walk to a rack: CPU, memory, temperature, power supply, fan,
uplink, disk in a recorder.

## Re-discovery

Run discovery again after any of these:

- A firmware update, which often adds or renames sensors.
- A new module or additional camera in a recorder.
- A service that shows as `UNKNOWN` with a message about an unmonitored item.

Discovery is not a one-time step. Put a monthly reminder in your own checklist, next to the
maintenance round.

## Reading the result

- `OK` - checked and fine.
- `WARN` - working, but on the way to a problem. Look at it today.
- `CRIT` - broken now.
- `UNKNOWN` - Checkmk could not decide. This is not "fine". It usually means a credential, a
  plugin or a changed device.
- `PEND` - discovered but not yet accepted.

A service that has been `UNKNOWN` for a month is a service nobody is watching, wearing the costume
of a monitored one.
