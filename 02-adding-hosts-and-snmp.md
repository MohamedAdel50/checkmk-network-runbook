# 2. Adding hosts and setting up SNMP

## Folders first, then hosts

Build a folder tree that matches how you think about the property:

```text
Main site
  Switches
    Core
    Access
  Firewall
  Wireless
  Cameras
    Recorders
    Cameras
  Rooms
    TVs
  Power
    UPS
Servers
```

Folders carry attributes: SNMP credentials, check intervals, contact groups, notification periods.
Setting them once at the folder level is the difference between a maintainable monitor and a
monthly chore.

## Tags and labels

Use tags for the things you will filter on later: site, device class, criticality. Criticality is
the one people forget, and it is the one that decides whether an alert rings a phone at night:

- `critical` - the PMS, the core switch, the firewall, the recorder.
- `important` - access switches, access points, the phone system.
- `nice to know` - a single guest room TV.

## Creating a host

**Setup > Hosts > Hosts > Create host.** For each device:

- **Host name**: the name from your convention.
- **IP address**: set it explicitly, do not rely on DNS for network gear.
- **Monitoring agents**: choose one of
  - *Checkmk agent* - servers where you can install it.
  - *SNMP* - anything with an SNMP service.
  - *No agent, no SNMP (ping only)* - cameras, NVRs, TVs, anything locked down.
- **Parents**: the switch the device hangs off. Set this properly and Checkmk stops sending you 40
  camera alerts when one switch dies, and tells you the switch is the problem instead.

## SNMP setup, in practice

1. On the device, enable SNMP read-only, set the community or v3 user, and restrict access to the
   monitoring server's address if the device supports it.
2. In Checkmk, attach the SNMP credential to the folder or host.
3. Test with an SNMP walk before you blame Checkmk. If the device does not answer a walk from the
   monitor's shell, it will not answer Checkmk either.
4. Watch the first host for a few minutes. If services appear as `SNMP Info: ...`, the credential or
   the device's access list is the problem, not the check.

## Network scan

The network scan finds devices in a range and tells you what they are: name, address, vendor, and
which ones answer SNMP. Use it to build the host list instead of typing 300 addresses.

- Run it against one range at a time, not the whole estate at once.
- Review what it found before importing. It will also find the printer in the office and the
  maintenance laptop somebody left plugged in.
- After import, set parents and folders in bulk, not one host at a time.

Network scan is not available in every edition. Where it is not, the bulk host import (a CSV of
name and address) gets you to the same place.

## Bulk import

For a large first pass, prepare a CSV:

```text
hostname;ipaddress;folder;tag_criticality
main-sw-core-01;192.0.2.10;Main site/Switches/Core;critical
main-cam-lobby-03;192.0.2.53;Main site/Cameras/Cameras;nice to know
```

Import it, then check a sample of hosts against reality. A typo in a range that creates 200 hosts
pointing at nothing produces 200 false alerts on the first activation.

## Activate the changes

Nothing you do in Setup is live until you press **Activate changes**. This is the single most
common beginner mistake in Checkmk, and the reason people think their new host "does not work".
