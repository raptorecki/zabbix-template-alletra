# Zabbix Template for HPE Alletra 9000 Storage (SNMP)

This is a Zabbix template for monitoring **HPE Alletra 9000 series** storage arrays. It leverages standard `MIB-2` for reliable network interface monitoring, system health metrics, and protocol statistics (TCP/UDP/ICMP/IP).

## Features

### 1. Storage System Metrics
* **System Information:**
    * **Description:** Complete device information including model, serial number, and OS version.
    * **Uptime:** Tracks system uptime with automatic reboot detection alert.
    * **Location & Contact:** SNMP configuration details.
    * **System Identification:** Hostname and object identifier.
* **Device Inventory:**
    * Automatically populates Zabbix inventory fields (Name, Location, Contact).

### 2. Network Interface Monitoring (Auto-Discovery)
* **Network Interfaces:** Comprehensive auto-discovery of all network interfaces via standard `IF-MIB`.
    * **Traffic:** Incoming/Outgoing traffic in bits per second with graphs.
    * **Packets:** Incoming/Outgoing packet rates (unicast and multicast).
    * **Errors:** Incoming/Outgoing packet errors with alerting.
    * **Discards:** Incoming/Outgoing packet discards with alerting.
    * **Status:** Operational and Administrative Status (Up/Down) with link down detection.
    * **Properties:** Speed, MTU, physical address (MAC), interface type, last change.
    * **Advanced Metrics:** Unknown protocols, output queue length, multicast packets.

### 3. IP Address & Network Discovery
* **IP Address Discovery:** Auto-discovery of all IP addresses configured on the storage array using `ipAddrTable`.
    * **Interface Mapping:** Shows which interface each IP is assigned to.
    * **Subnet Masks:** Network mask for each IP address.
* **ARP/Neighbor Table Discovery:** Monitor MAC-to-IP address mappings for network diagnostics.
    * **Physical Addresses:** MAC addresses in the ARP cache.
    * **Mapping Type:** Static or dynamic entries.
* **TCP Connection Table Discovery:** Monitor active TCP connections and their states.
* **UDP Endpoint Table Discovery:** Track listening UDP ports and endpoints.

### 4. HPE Storage Alert Monitoring (Enterprise MIB)
* **HPE Alletra Alert Discovery:** Auto-discovery of storage-specific alerts from HPE enterprise MIB (OID: 1.3.6.1.4.1.12925.1.7).
    * **Severity Levels:** Fatal, Critical, Major, Minor, Degraded, Info, Debug.
    * **Alert Details:** Time occurred, node ID, component (disk, power supply, cage, BIOS, etc.).
    * **Alert Tracking:** Unique alert ID, message code, state (new/acknowledged/fixed/removed/autofixed).
    * **System Identification:** Serial number of the storage array generating the alert.
    * **Critical Alert Trigger:** Automatic HIGH priority trigger for Critical or Fatal alerts.
    * **Note:** This feature requires HPE enterprise SNMP MIB support. If not available on your system, the discovery rule will remain inactive without errors.

### 5. Protocol Statistics & Performance

#### TCP Metrics (10 items)
* **Connection Statistics:** Active opens, passive opens, current established connections, attempt failures, established resets.
* **Segment Counters:** Segments received, sent, and retransmitted.
* **Error Monitoring:** Input errors, output resets with alerting.
* **Performance Alerts:** High retransmission rates, connection reset rates, and error rates.

#### UDP Metrics (4 items)
* **Datagram Counters:** Datagrams received, sent, and errors.
* **Port Monitoring:** Alerts for datagrams received on ports with no listener.

#### ICMP Metrics (26 items - Complete Coverage)
* **Message Types:** Full breakdown of all ICMP message types:
    * Destination Unreachables, Time Exceeded, Parameter Problems
    * Echo Requests/Replies (ping), Redirects, Source Quenches
    * Timestamps and Timestamp Replies
    * Address Masks and Address Mask Replies
* **Direction:** Separate tracking for incoming and outgoing messages.
* **Error Monitoring:** ICMP errors and message statistics.

#### IP Protocol Metrics (17 items)
* **Packet Processing:** Packets received, delivered, forwarded, discarded.
* **Error Detection:** Header errors, address errors with alerting.
* **Fragmentation:** Successes, failures (with alerts), and fragments created.
* **Reassembly:** Requests, successes, and failures.
* **Routing:** Output requests, no routes, routing discards.

#### SNMP Statistics (5 items)
* **Packet Monitoring:** SNMP packets received.
* **Security Monitoring:** Bad community names, bad versions, bad community uses, ASN parse errors.
* **Authentication Alerts:** Alerts for repeated authentication failures.

## Requirements

1.  **Zabbix Version:** 6.0 or newer (Template uses `UUIDv4` strict format with 32-character IDs).
2.  **SNMP:** SNMPv2c must be enabled on the HPE Alletra management interface.
3.  **View Access:** The SNMP user/community must have access to:
    * The Standard MIB-2 tree (`1.3.6.1.2.1`)
    * The HPE Enterprise tree (`1.3.6.1.4.1.12925`) - for future device-specific extensions

## Macros & Thresholds

| Macro | Default | Description |
| :--- | :--- | :--- |
| `{$SNMP_COMMUNITY}` | public | SNMP Community String for authentication. |
| `{$IF.ERRORS.WARN}` | 2 | Warning threshold for interface errors per second. |
| `{$IF.DISCARDS.WARN}` | 2 | Warning threshold for interface discards per second. |
| `{$TCP.RETRANS.WARN}` | 10 | Warning threshold for TCP retransmissions per second. |
| `{$TCP.ESTAB.RESETS.WARN}` | 5 | Warning threshold for TCP established connection resets per second. |
| `{$TCP.ERRORS.WARN}` | 2 | Warning threshold for TCP errors per second. |
| `{$IP.ERRORS.WARN}` | 2 | Warning threshold for IP errors per second. |
| `{$UDP.NOPORTS.WARN}` | 10 | Warning threshold for UDP no port errors per second. |
| `{$SNMP.BADCOMMUNITY.WARN}` | 1 | Warning threshold for SNMP authentication failures per second. |

**Note:** You can override these macros at the host level for specific storage arrays with different thresholds.

## Triggers (Alerts)

### Availability & Health
* **HPE Alletra has been rebooted:** Triggers if system uptime is less than 10 minutes. Useful for tracking unexpected reboots or planned maintenance.
* **Interface {#IFNAME}: Link down:** Alerts if a discovered network interface changes operational status to DOWN while administratively UP.

### Network Performance & Issues
* **Interface {#IFNAME}: High input error rate:** Warning alert if input errors exceed `{$IF.ERRORS.WARN}` per second for 5 minutes.
* **Interface {#IFNAME}: High output error rate:** Warning alert if output errors exceed `{$IF.ERRORS.WARN}` per second for 5 minutes.
* **Interface {#IFNAME}: High input discard rate:** Warning alert if input discards exceed `{$IF.DISCARDS.WARN}` per second for 5 minutes.
* **Interface {#IFNAME}: High output discard rate:** Warning alert if output discards exceed `{$IF.DISCARDS.WARN}` per second for 5 minutes.

### TCP/IP Protocol Issues
* **High TCP retransmission rate:** Warning alert if TCP retransmissions exceed `{$TCP.RETRANS.WARN}` per second for 5 minutes. May indicate network congestion or connectivity issues.
* **High TCP established connection reset rate:** Warning alert if established connections are being reset at a high rate. May indicate connection stability issues.
* **High TCP input error rate:** Warning alert if TCP segments are being received with errors.
* **High IP header error rate:** Warning alert if IP packets with header errors are detected. May indicate network or hardware issues.
* **High IP address error rate:** Warning alert if IP packets with invalid addresses are detected.
* **IP fragmentation failures detected:** Warning alert if IP packets are being discarded because fragmentation was needed but not permitted. May indicate MTU mismatch issues.

### UDP & SNMP
* **High UDP no port error rate:** Info alert if UDP packets are received for ports with no listener.
* **SNMP authentication failures:** Warning alert if SNMP requests with bad community strings exceed `{$SNMP.BADCOMMUNITY.WARN}` per second for 5 minutes. Indicates potential unauthorized access attempts.

## Graphs

The template includes automatic graph prototypes for each discovered interface:
* **Interface Traffic:** Inbound and outbound traffic (bits/sec)
* **Interface Packets:** Inbound and outbound packets (packets/sec)
* **Interface Errors:** Inbound and outbound errors

## Monitored Metrics Summary

### Total Coverage
* **105 Total Metrics** monitored:
    * 69 static items
    * 36 discovery-based item prototypes
* **15 Total Triggers/Alerts:**
    * 9 static triggers
    * 6 discovery-based trigger prototypes
* **6 Discovery Rules:**
    * Network Interface Discovery (20 metrics per interface)
    * IP Address Discovery (2 metrics per IP)
    * ARP/Neighbor Table Discovery (3 metrics per ARP entry)
    * TCP Connection Table Discovery (1 metric per connection)
    * UDP Endpoint Table Discovery (1 metric per endpoint)
    * HPE Alletra Alert Discovery (9 metrics per alert)

### Metrics by Category
* **System:** 6 metrics
* **ICMP:** 26 metrics (complete coverage of all message types)
* **TCP:** 10 metrics (connections, segments, errors, retransmissions)
* **IP:** 17 metrics (packets, errors, fragmentation, reassembly)
* **UDP:** 4 metrics (datagrams, errors, no ports)
* **SNMP:** 5 metrics (packets, authentication, errors)
* **Network:** 1 metric (total interfaces)
* **Per-Interface:** 20 metrics per discovered interface
* **Per-IP:** 2 metrics per discovered IP address
* **ARP Table:** 3 metrics per ARP entry
* **TCP Connections:** 1 metric per connection
* **UDP Endpoints:** 1 metric per endpoint
* **HPE Storage Alerts:** 9 metrics per active alert (severity, time, node, component, details, ID, message code, state, serial number)

## Installation

1.  Download the `template_alletra9000_snmp.yaml` file.
2.  Log in to your Zabbix Frontend.
3.  Go to **Configuration** > **Templates**.
4.  Click **Import** in the top right corner.
5.  Select the YAML file and click **Import**.
6.  Create a new **Host** for your HPE Alletra storage array.
    * Add an **SNMP Interface** pointing to the management IP (Port 161).
    * Set the **SNMP Community** macro (`{$SNMP_COMMUNITY}`) if different from "public".
7.  Link the template `HPE Alletra 9000 Storage SNMP` to the host.
8.  Wait for discovery rules to run (default frequency is 1 hour for interfaces/IPs, 5 minutes for connection tables).
9.  You can manually execute discovery rules for immediate results:
    * Go to **Configuration** > **Hosts** > Select your host
    * Click **Discovery** tab
    * Click **Execute now** on each discovery rule

## SNMP Configuration on HPE Alletra

Ensure SNMP is enabled on your HPE Alletra storage array:

1.  Access the HPE Alletra management interface.
2.  Navigate to SNMP settings.
3.  Enable SNMPv2c.
4.  Configure a community string (default: `public`, but use a secure string in production).
5.  Allow SNMP access from your Zabbix server IP address.

**Security Note:** Always use a strong community string in production environments and restrict SNMP access to authorized monitoring systems only. Consider using SNMPv3 if your environment supports it.

## Tested On

* **HPE Alletra 9060** running HPE Alletra OS 9.6.20
* **Zabbix 6.0+**

## Support and Compatibility

This template should work with all HPE Alletra 9000 series storage arrays that support standard SNMP MIB-2. The template was designed using comprehensive SNMP walk data from an HPE Alletra 9060.

### Compatible Models
* HPE Alletra 9060
* HPE Alletra 9080
* HPE Alletra 9000 series (all models)

## Troubleshooting

### No data being collected
1. Verify SNMP is enabled on the storage array
2. Check SNMP community string matches the `{$SNMP_COMMUNITY}` macro
3. Verify network connectivity between Zabbix server and storage array (port 161/udp)
4. Test SNMP manually: `snmpwalk -v2c -c <community> <alletra-ip> sysDescr`

### Discovery rules not finding interfaces/IPs
1. Manually execute discovery rules from the host configuration page
2. Check Zabbix server logs for SNMP timeout errors
3. Verify the storage array responds to SNMP queries for IF-MIB and IP-MIB

### Too many alerts
1. Adjust macro thresholds at the host level to match your network conditions
2. Consider increasing the evaluation period for triggers (currently 5 minutes)
3. Review baseline performance to set appropriate thresholds

## Advanced Usage

### Customizing Thresholds
Override macros at the host level for environment-specific tuning:
1. Go to **Configuration** > **Hosts** > Select your Alletra host
2. Click **Macros** tab
3. Add host-level macros with the same names but different values

Example: If your storage array has high but normal TCP retransmission rates:
```
{$TCP.RETRANS.WARN} = 50  (instead of default 10)
```

### Monitoring Multiple Storage Arrays
1. Create a host for each storage array
2. Link the template to each host
3. Use host groups to organize storage arrays by location or function
4. Use global macros for site-wide defaults, override at host level as needed

## Future Enhancements

Potential additions for future versions:
* HPE-specific MIB monitoring for storage-specific metrics (volumes, capacity, disk health)
* Performance metrics from HPE enterprise MIBs (if available)
* Storage pool and volume discovery (requires HPE-specific MIBs)
* Hardware health monitoring (power supplies, fans, controllers)
* Integration with HPE InfoSight (if accessible via SNMP)

## Template Statistics

* **Total Items:** 105 (69 static + 36 discovery prototypes)
* **Total Triggers:** 15 (9 static + 6 discovery prototypes)
* **Discovery Rules:** 6 (interfaces, IPs, ARP table, TCP connections, UDP endpoints, HPE alerts)
* **Graphs:** 3 per interface (traffic, packets, errors)
* **Macros:** 9 configurable thresholds
* **Value Maps:** 4 (interface status, HPE alert severity, HPE alert state)
* **UUIDs:** 135 (all valid UUIDv4 format, 32 characters, no hyphens)

## License

This template is provided as-is for monitoring HPE Alletra 9000 storage arrays with Zabbix.

## Changelog

### Version 1.1.0 (2025-12-10)
* **NEW:** HPE Alletra Alert Discovery using enterprise MIB (OID: 1.3.6.1.4.1.12925.1.7)
  * 9 metrics per alert: severity, time, node ID, component, details, ID, message code, state, serial number
  * Automatic trigger for Critical/Fatal storage alerts
  * 2 new value maps: Alert Severity (7 levels) and Alert State (6 states)
* Updated total metrics: 105 (69 static + 36 discovery prototypes)
* Updated total triggers: 15 (9 static + 6 discovery prototypes)
* Total UUIDs: 135 (all valid UUIDv4 format)

### Version 1.0.0 (2025-12-10)
* Initial release with comprehensive coverage
* System information monitoring (6 metrics)
* Network interface discovery and monitoring (20 metrics per interface)
* IP address discovery (2 metrics per IP)
* ARP/Neighbor table discovery (3 metrics per entry)
* TCP connection table discovery (1 metric per connection)
* UDP endpoint table discovery (1 metric per endpoint)
* Complete ICMP statistics (26 metrics - all message types)
* Complete TCP statistics (10 metrics)
* Complete IP protocol statistics (17 metrics)
* Complete UDP statistics (4 metrics)
* SNMP security monitoring (5 metrics)
* 14 intelligent triggers for availability, performance, and security
* 9 configurable threshold macros
* Auto-generated graphs for interface metrics
* 100% coverage of available SNMP MIB-2 data
