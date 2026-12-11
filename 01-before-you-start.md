# 1. Before you start

Doing this part properly saves a week later.

## The monitoring server

- A small virtual machine or dedicated box, with a **static address** on a network that can reach
  the management addresses of every device.
- Correct time. Use NTP on the monitoring server itself, or every timestamp in every alert will be
  slightly wrong and nobody will trust the history.
- Back it up before you customise it. The configuration is the valuable part, not the install.
- Size: a few hundred hosts and a few thousand services run comfortably on 2 to 4 vCPU and 4 to 8 GB
  of RAM. More services, more memory.

## Addresses and ranges

Write down the ranges before you add anything:

| Range | What lives there |
| --- | --- |
| Management | Switches, firewall, access point controller, UPS management cards |
| Cameras | Recorders and cameras |
| Voice | IP phones and the phone system |
| Guest rooms | TVs and set-top boxes |
| Servers | Property management system, file server, backup |

A monitoring server that can reach the management range but not the camera range will silently
report half the property as down. Check reachability from the monitor itself, not from your laptop.

## SNMP credentials

Ask each vendor what the device supports and set up **read-only** access only.

- **SNMP v2c**: a community string. Change it from `public`. Use a different string per device
  class, so a leaked camera string cannot read the switches.
- **SNMP v3**: a user with authentication and privacy (authPriv), read-only view. Preferred on
  anything that supports it, especially the firewall.
- Store these in a password manager. Never in this repository, never in a shared document.

In Checkmk, SNMP credentials live under **Setup > Hosts > Hosts** as host attributes, and can be
set per folder so you are not typing them 200 times. Create one credential per device class and
attach it to the folder.

## Firewall and network rules

From the monitoring server to the device ranges:

| Port | Protocol | Why |
| --- | --- | --- |
| 161 | UDP | SNMP queries |
| 6556 | TCP | Checkmk agent, for servers you monitor with the agent |
| 80 / 443 | TCP | Optional HTTP checks |
| 554 | TCP | Optional stream check on cameras |
| ICMP | - | Ping, the fallback for everything that speaks nothing |

Keep the rule list tight. A monitor that is allowed everywhere is a monitor that can be used to
scan the whole network if it is ever compromised.

## Naming

Decide the host names before the first one goes in:

```text
<site>-<type>-<location>-<number>      e.g.  main-sw-core-01
                                             main-cam-lobby-03
                                             main-ap-floor2-07
```

A name that says what the device is and where it is means the alert tells you where to walk. Use
the same names in the IP plan and on the device itself.

## People

Decide now, in writing: who receives alerts, at what hours, and who is woken up. That decision
shapes the notification rules in [05-notifications.md](05-notifications.md) and it is much harder
to make at 2 a.m. during the first outage.
