# Airtel AirFiber → OpenWrt

**Repurposing an Airtel AAP4221ZY into a dual-band Wi-Fi 6 wired access point using an ESP32 as a serial adapter.**

A hardware recovery and networking project by [S Gnan Charan](https://github.com/sgnancharan), completed on **14 December 2026**.

<p>
  <img alt="OpenWrt 25.12.6" src="https://img.shields.io/badge/OpenWrt-25.12.6-00a3e0?style=flat-square">
  <img alt="MediaTek MT7981B" src="https://img.shields.io/badge/SoC-MT7981B-444?style=flat-square">
  <img alt="Wi-Fi 6" src="https://img.shields.io/badge/Wi--Fi-6-167d46?style=flat-square">
  <img alt="Tested" src="https://img.shields.io/badge/Status-Operational-167d46?style=flat-square">
</p>

<table>
<tr>
<td width="50%"><img src="assets/01-router-internals-front.jpg" alt="Opened Airtel router"><br><sub>Original router internals</sub></td>
<td width="50%"><img src="assets/02-router-internals-rear.jpg" alt="Rear of the router PCB"><br><sub>Rear of the board and antenna assembly</sub></td>
</tr>
</table>

## Results at a glance

| Test | Observed result |
| --- | --- |
| Firmware | OpenWrt 25.12.6, mediatek/filogic |
| Boot from persistent storage | Passed; SquashFS root and writable UBIFS overlay |
| Normal reboot | Passed before AP configuration |
| Ethernet link | 1 Gbps observed during initial boot |
| 5 GHz wireless | 802.11ax, WPA2-Personal / CCMP, channel 36 |
| Wireless PHY rate | 721 Mbps receive and transmit |
| Signal | −56 dBm; Windows reported 85% |
| Internet speed | **94.86 Mbps down / 96.13 Mbps up** |
| Speedtest latency | **3 ms idle / 3 ms download / 6 ms upload** |
| Initial packet loss | 0% across four probes per destination |

![Original Speedtest results, identifying details cropped](assets/15-speedtest.jpg)

The internet plan speed was not confirmed. The wireless PHY rate is not measured application throughput, and these short tests do not establish long-term reliability or maximum capacity.

## Wireless performance recovery — 15 December 2026

A follow-up investigation resolved severe client-dependent Wi-Fi throughput and latency problems. On a 100 Mbps symmetric plan, three devices achieved grade A in the Waveform bufferbloat test:

| Client | Download | Upload | Bufferbloat |
| --- | ---: | ---: | --- |
| Windows laptop (Intel BE201) | 96.8 Mbps | 97.6 Mbps | A |
| Galaxy Tab A9+ | 96.8 Mbps | 94.4 Mbps | A |
| Samsung phone | 95.3 Mbps | 96.9 Mbps | A |

Laptop upload improved from 24.7 to 97.6 Mbps and added upload latency fell from 862 to 15 ms. The working profile uses 5 GHz HE40 on channel 36, 20 dBm configured transmit power, WMM enabled and U-APSD advertisement disabled, alongside Windows adapter adjustments. The exact causal change is not isolated; occasional Samsung phone latency spikes remain.

**[Read the troubleshooting process, configuration and full benchmarks](docs/wireless-performance.md).**

## Unified Wi-Fi and roaming — 15 December 2026

The TP-Link Archer AX10 and Airtel OpenWrt AP now advertise a common SSID across both frequency bands with matching WPA2-AES security settings and separated channels (2.4 GHz: 1/11; 5 GHz: 149/36). Ethernet remains the backhaul and the TP-Link remains the main router. Client-driven roaming is configured; cross-AP handoff timing and interruption-free operation have not yet been measured.

**[Read the complete roaming setup and verification guide](docs/wifi-roaming.md).**

## Project overview

The goal was to reuse an existing indoor AirFiber router without purchasing a separate USB-to-TTL adapter. An ESP32, a Windows laptop, a temporary bench power supply and Ethernet were used for the installation. The router was then integrated into an existing TP-Link network as a wired access point. The upstream TP-Link retains routing, DHCP and DNS responsibilities.

```mermaid
flowchart TD
    I[ISP Internet] --> T[TP-Link main router<br/>10.31.33.7]
    T -->|LAN-to-LAN Ethernet| O[OpenWrt access point<br/>10.31.33.8]
    O --> W[5 GHz Wi-Fi 6 clients]
    O --> B[2.4 GHz clients]
    T --> C[Other home network clients]
```

## Hardware

| Component | Specification |
| --- | --- |
| Device | Airtel AirFiber AAP4221ZY indoor unit |
| Processor | MediaTek MT7981B, dual-core Cortex-A53, 1.3 GHz |
| Memory | 512 MiB DDR3 |
| Storage | 512 MiB SPI NAND |
| Wireless | MediaTek MT7976, dual-band 2×2 Wi-Fi 6 |
| Ethernet | Airoha AN8855 switch, two gigabit LAN ports and one gigabit WAN/PoE port |
| UART | 3.3 V logic, 115200 baud, 8N1 |
| Power rating | 12 V DC, 3 A (device label) |

Hardware details are based on the device label, observed logs, and the upstream [OpenWrt device-support contribution](https://github.com/openwrt/openwrt/pull/22809).

## Documentation

- [Full build log and troubleshooting](docs/build-log.md) — hardware, serial console, temporary boot, permanent installation and access-point configuration.
- [Unified Wi-Fi and roaming](docs/wifi-roaming.md) — shared SSID, channel plan, redacted screenshots, configuration, rollback and handoff testing.
- [Wireless performance recovery](docs/wireless-performance.md) — iPerf3 diagnostics, client compatibility, final settings and multi-device benchmarks.
- [Validation and performance results](docs/validation.md) — observed measurements, what they prove, and outstanding tests.
- [Photo gallery](docs/gallery.md) — original project photographs and screenshots, sanitized for publication.

## Safety and reproducibility

Only modify hardware you own or are authorized to service. Verify the exact device model and image checksum before flashing. Use a regulated power supply that matches the label and connector polarity; a temporary bench supply is not a recommendation for unattended use. Do not connect unknown equipment to the PoE-capable WAN port. This is a record of one successful build, not a universal recovery or bootloader unlocking guide.

Stock configuration files, device credentials, serial numbers, MAC addresses and public IP details are not distributed here. No firmware binaries are bundled. Use the official OpenWrt downloads and device-specific documentation.

## Credits

- [OpenWrt](https://openwrt.org/) — open-source router operating system.
- [OpenWrt PR #22809](https://github.com/openwrt/openwrt/pull/22809) — upstream device support and installation notes; credit to the contributor `naseef` and reviewers.
- [Tftpd64](https://github.com/PJO2/tftpd64) — Windows TFTP server.
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) — serial terminal.

Original photographs, observations and test measurements: S Gnan Charan.
