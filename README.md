# Checkmk Network Runbook

[![CI](https://github.com/MohamedAdel50/checkmk-network-runbook/actions/workflows/ci.yml/badge.svg)](https://github.com/MohamedAdel50/checkmk-network-runbook/actions/workflows/ci.yml)

A practical runbook for monitoring a whole hotel network with Checkmk: switches, firewall, access
points, cameras, recorders, UPS and the servers in between.

Written for the hotel reality where the same small team looks after the switches, the Wi-Fi, the
cameras, the phones and the property management system, usually without a dedicated monitoring
person. The aim is a monitor that tells you what broke, not one that teaches you to ignore it.

Everything here is generic. No property name, no real hostname or address, no credential.

## Read it in this order

| File | Covers |
| --- | --- |
| [`01-before-you-start.md`](01-before-you-start.md) | What you need before the first host: addresses, credentials, firewall rules, naming |
| [`02-adding-hosts-and-snmp.md`](02-adding-hosts-and-snmp.md) | Folders and tags, creating hosts, SNMP setup, network scan, bulk import |
| [`03-service-discovery.md`](03-service-discovery.md) | Turning a host that answers into services worth watching |
| [`04-hotel-devices.md`](04-hotel-devices.md) | Device by device: what speaks SNMP, what only answers ping, what to watch |
| [`05-notifications.md`](05-notifications.md) | Email, Telegram, contact groups and escalation |
| [`06-keeping-the-noise-down.md`](06-keeping-the-noise-down.md) | Retries, delays, flapping, downtimes and thresholds |

## The short version

1. Get read-only SNMP credentials per device class and open UDP 161 from the monitor.
2. Create folders and tags first, hosts second. Renaming a folder later is easy, re-sorting 400
   hosts is not.
3. SNMP where the device speaks it. Ping plus a TCP port check where it does not.
4. Run service discovery, keep the services you will act on, remove the rest.
5. Activate the changes. Nothing is live until you do.
6. Route alerts to the people who can act, and cut the noise before the team stops reading them.

## The rule that matters most

A monitor nobody trusts is worse than no monitor, because it costs attention every day and hides
the one real fault in the noise. Every alert should answer yes to: would somebody have to do
something about this today?

## Licence

MIT. See [LICENSE](LICENSE).
