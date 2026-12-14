# Validation and performance

[Return to project overview](../README.md)

Measured on 14 December 2026 from a Windows laptop equipped with an Intel Wi-Fi 7 BE201 adapter. The router itself negotiated Wi-Fi 6, not Wi-Fi 7. The following data are transcribed from the original command output and Speedtest screenshot; unnecessary identifiers were removed.

## 1. Persistent firmware

| Observation | Interpretation |
| --- | --- |
| `/dev/root` on `/rom`, type `squashfs` | Read-only firmware root |
| `/dev/ubi0_3` on `/overlay`, type `ubifs`, `rw` | Persistent writable NAND overlay |
| `overlayfs:/overlay` on `/`, type `overlay` | Merged operating system filesystem |
| Normal reboot completed | Firmware boot persistence established |

![Mount evidence](../assets/10-persistent-storage.jpg)

## 2. Ethernet and network integration

The initial Linux boot reported `lan2: Link is Up - 1Gbps` and the LAN bridge entered the forwarding state. After connecting the two routers, the laptop obtained `10.31.33.175/24` and gateway `10.31.33.7`. This matches the TP-Link DHCP pool and is consistent with the bridged access-point design. The final LAN-to-LAN backhaul's negotiated rate was not independently recorded.

| Destination | Sent / received | Loss | Min | Max | Average |
| --- | ---: | ---: | ---: | ---: | ---: |
| Upstream router | 4 / 4 | 0% | 1 ms | 1 ms | 1 ms |
| OpenWrt AP | 4 / 4 | 0% | <1 ms | 1 ms | <1 ms |
| 1.1.1.1 | 4 / 4 | 0% | 28 ms | 29 ms | 28 ms |
| google.com | 4 / 4 | 0% | 35 ms | 36 ms | 35 ms |

The initial four-probe tests establish short-term reachability, including DNS resolution for the hostname. They do not establish long-term packet loss. A VPN adapter was present in the original Windows output, but the test does not establish whether any other traffic used it.

## 3. Wireless association

| Property | Observed value |
| --- | --- |
| State | Connected to the configured OpenWrt 5 GHz SSID |
| Band / channel | 5 GHz / 36 |
| Radio type | 802.11ax |
| Authentication | WPA2-Personal |
| Cipher | CCMP |
| Receive PHY rate | 721 Mbps |
| Transmit PHY rate | 721 Mbps |
| Signal | 85% (Windows estimate) |
| RSSI | −56 dBm |

The BSSID was consistent with the Airtel unit's MAC range. The exact identifier and personal SSID are omitted from this public table. The PHY rate is not an internet speed or an application-throughput measurement.

## 4. Internet speed

![Speedtest screenshot, cropped for privacy](../assets/15-speedtest.jpg)

| Metric | Result |
| --- | ---: |
| Download | 94.86 Mbps |
| Upload | 96.13 Mbps |
| Idle ping | 3 ms |
| Download-loaded latency | 3 ms |
| Upload-loaded latency | 6 ms |

The local test server yielded a very small increase in loaded latency. This is encouraging but does not guarantee similar latency to distant gaming servers. The ISP plan was not confirmed, so the measurements cannot distinguish a 100 Mbps service limit from a 100 Mbps Ethernet link or another bottleneck.

## 5. Recommended follow-up tests

- Check the link negotiated by the actual AP backhaul in LuCI or with a supported link-status utility.
- Compare both APs using the same client, distance and Speedtest server.
- Use `iperf3` against a wired LAN host to measure local throughput independently of the ISP.
- Run at least 100 pings to the gateway and record loss, jitter and latency distribution.
- Test 2.4 GHz association, throughput and IoT connectivity.
- Verify AP configuration survives another normal reboot; monitor uptime, temperature and error logs.

## Summary

The supported firmware installation, persistent storage, initial reboot, 5 GHz wireless association, bridged network integration, DNS and internet access are verified. The project achieved its immediate objective: an operational reusable Wi-Fi 6 access point. Long-term stability, final backhaul speed, 2.4 GHz performance and post-configuration reboot remain to be documented.
