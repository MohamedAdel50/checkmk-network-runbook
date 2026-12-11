# 4. Device by device

What actually speaks SNMP in a hotel, and what to do with the rest.

| Device | How to monitor | What to watch | Watch out for |
| --- | --- | --- | --- |
| Cisco switches | SNMP | Uplinks, port state on ports that matter, CPU, memory, temperature, PSU, fans | Do not monitor every access port; you will drown. Pick uplinks and the ports that feed the PMS, the recorder and the firewall |
| Aruba switches | SNMP | Same as Cisco; interfaces, CPU, memory, temperature | Some models fall back to generic interface checks. Verify the services after discovery rather than assuming vendor-specific ones appear |
| FortiGate firewall | SNMP | CPU, memory, session count, disk, HA state, WAN link state | Session count climbing steadily is the earliest sign of a problem. SNMP v3 is worth the extra setup here |
| Access points | SNMP, or the controller | Controller: clients per AP, radio state. APs: ping plus the controller's own view | Hundreds of APs as individual hosts is a lot of noise for little value. Monitor the controller and the uplinks, and let it report the APs |
| NVRs and recorders | Ping plus a TCP port check on the web port, or SNMP if the model has it | Reachability, disk health inside the recorder's own interface, recording state | Most recorders expose little over SNMP. A ping check catches the recorder being off, not a failed disk. Check the disk in the daily round |
| Cameras | Ping, optionally TCP 80 or 554 | Reachability, and the count of cameras online versus expected | Cameras that drop off one at a time are usually PoE budget or a failing switch port, not the camera |
| IP phones | Ping, or the phone system's own status page | Extensions registered, gateway reachability | The phone system knows far more than SNMP does. Monitor the system, not 300 handsets |
| IPTV and set-top boxes | Ping, or the IPTV headend | Headend services, channel sources | Room boxes are not worth individual alerts. Watch the headend |
| UPS | SNMP (network card) | Battery charge, runtime remaining, load, input voltage, last self-test, on-battery state | A UPS on battery should alert immediately. A battery at end of life shows as low runtime, not as a failure |
| Servers (PMS, files, backup) | Checkmk agent | CPU, memory, disk, services, event log, backup job status | Install the agent. Ping-only monitoring of a server tells you it is on, not that it is working |
| Printers | SNMP | Toner, paper, drum, error state | Front desk printer only. Nobody needs an alert about the office printer |

## Devices that only answer ping

That is most cameras, many NVRs, most TVs and a lot of small appliances. Do not leave them at ping
alone if the device has a management page:

1. Add a **TCP port check** for the port the device actually serves (80, 443, 554).
2. Set the check so a device that answers ping but not its port shows as a problem. That is the
   difference between "the box has power" and "the service works".

## The one service most hotels forget

The **recorder's recording state** and the **backup job's last success**. Neither is usually
visible over SNMP, both are the things you would most regret missing. Check them in the daily
round, and where the system offers an API or a status page, write a small active check for it.
