# Build log — 14 December 2026

[Return to project overview](../README.md)

## 1. Identify the device and prepare the hardware

The starting point was an Airtel AirFiber AAP4221ZY indoor access point. The model on the underside label was checked against the upstream device support. It is not the outdoor 5G radio. The unit was opened to inspect the PCB, heatsink and serial interface.

![Device underside with label redacted](../assets/00-device-label-redacted.jpg)

The available serial adapter was an ESP32 development board, rather than a dedicated USB-to-TTL adapter. The successful serial session used PuTTY on COM6. The board has a 3.3 V UART; the serial settings were 115200, 8N1. A temporary adjustable supply was used because the original adapter was unavailable. The label specifies 12 V DC / 3 A; use a suitable regulated supply for long-term operation.

<table><tr><td width="50%"><img src="../assets/03-esp32.jpg" alt="ESP32 used for serial communication"></td><td width="50%"><img src="../assets/04-board-closeup.jpg" alt="Board connector closeup"></td></tr></table>

**Precautions:** do not feed 5 V into a 3.3 V UART, do not power the router through the serial pins, verify the board pinout with reliable documentation and measurements, and power down before changing wiring. The connector close-up is not a verified pinout.

## 2. Serial and stock-firmware troubleshooting

The early attempts involved checking local connectivity and the availability of stock administrative services. Several attempts did not provide a usable shell. The stock configuration and serial boot logs were examined while troubleshooting. Those original files and any access-control modification details are omitted from this public record, because they contain sensitive configuration data and are not required to explain the final supported OpenWrt installation.

The decisive observation was that the autoboot countdown was being missed. Once an authorized bootloader session was obtained and the countdown was interrupted successfully, the MediaTek U-Boot prompt appeared:

![MediaTek U-Boot prompt](../assets/05-bootloader-prompt.jpg)

This established working serial communication. It did not mean OpenWrt had been installed yet.

## 3. Prepare the official firmware

The release used was OpenWrt 25.12.6 for the `mediatek/filogic` target and the `airtel_aap4221zy` profile. The two downloaded images were renamed locally to make the filenames easier to use.

| Original release image suffix | Local filename | Purpose |
| --- | --- | --- |
| `airtel_aap4221zy-initramfs-kernel.bin` | `initramfs.bin` | Temporary RAM boot |
| `airtel_aap4221zy-squashfs-sysupgrade.bin` | `sysupgrade.bin` | Permanent installation |

![Firmware files](../assets/06-firmware-files.jpg)

Release directory: <https://downloads.openwrt.org/releases/25.12.6/targets/mediatek/filogic/>

The initramfs SHA-256 reported by Windows was:

```text
b6c4f0b69544a93c3c195959e946599b9df32e3a77722aabaa6d9fc30f884aa3
```

It matched the checksum used during the session. The sysupgrade checksum was not separately recorded in the conversation; future installations should independently validate both files against the official release manifest. Do not rely on filenames alone.

## 4. Temporary boot from RAM

The laptop was connected directly to a regular LAN port on the device. The Windows Ethernet adapter used `192.168.1.2/24`, and Tftpd64 served the files from `C:\OpenWrt`. The device used `192.168.1.1` during installation. No persistent bootloader environment changes were required for this network setup.

One unexpected error was that `setenv` was rejected despite appearing in the U-Boot help list. The alternate environment-command syntax worked, and the network ping succeeded. This is recorded as a device-specific troubleshooting observation, not an explanation of why the original alias failed.

![U-Boot command error](../assets/07-setenv-error.jpg)

![Successful temporary network configuration and ping](../assets/08-network-test.jpg)

Using the model-specific procedure from [OpenWrt PR #22809](https://github.com/openwrt/openwrt/pull/22809), the initramfs image was transferred by TFTP into RAM and booted. OpenWrt's LuCI web interface became reachable at `192.168.1.1`. This verified a usable temporary firmware before any permanent upgrade was attempted.

## 5. Install permanently

From the running temporary OpenWrt instance, the sysupgrade image was selected in LuCI under **System → Backup / Flash Firmware → Flash image**. The intended install was a clean configuration (do not keep stock settings or force incompatible images). The router rebooted and LuCI became accessible again. No manual NAND erasure or bootloader replacement was performed in the documented final installation stage.

The upstream support notes describe the device's two firmware banks and the Zyxel boot metadata requirement. The supported OpenWrt installation targets the first `ubi` bank. Use the exact device image and its supported upgrade path rather than guessing partition numbers or writing raw NAND.

![Linux boot log and LAN2 negotiated at 1 Gbps](../assets/09-linux-ethernet-boot.jpg)

The `mount` output confirmed a read-only SquashFS `/rom` plus a writable UBIFS `/overlay` and OverlayFS root:

![Persistent storage mount output](../assets/10-persistent-storage.jpg)

A subsequent normal reboot was successful. These observations establish that the router is no longer simply running a temporary initramfs session.

## 6. Configure Wi-Fi

Both MediaTek radios were visible in LuCI; initially they were disabled. Under **Network → Wireless**, configure the radios and attach both access-point interfaces to `lan`.

![Two wireless radios detected](../assets/11-wireless-radios.jpg)

Initial configuration used the following values:

| Setting | 2.4 GHz | 5 GHz |
| --- | --- | --- |
| Wireless mode | AX | AX |
| Channel | 6 | 36 |
| Channel width | 20 MHz | 80 MHz |
| Regulatory country | IN (India) | IN (India) |
| Encryption | WPA2-PSK / CCMP | WPA2-PSK / CCMP |
| Interface mode | Access Point | Access Point |
| Network | lan | lan |

Choose legal channels and your actual country. Use a strong unique passphrase. The distinct SSIDs were useful during testing. A successful Windows association confirmed 5 GHz 802.11ax, channel 36 and CCMP; a separate 2.4 GHz throughput test was not recorded.

## 7. Convert to a wired access point

The existing TP-Link router was retained as the upstream router. Its observed LAN address and DHCP range were `10.31.33.7/24` and `10.31.33.100–10.31.33.249`. The chosen OpenWrt management address was outside the DHCP pool. These are example addresses from this build, not universal defaults. Always ensure the static address is free on your network.

![TP-Link DHCP range](../assets/12-upstream-dhcp.jpg)

In LuCI, **Network → Interfaces → LAN → Edit**:

| Setting | Value in this build |
| --- | --- |
| Protocol | Static address |
| Device | br-lan |
| IPv4 address | 10.31.33.8/24 |
| IPv4 gateway | 10.31.33.7 |
| Custom DNS | 10.31.33.7 |
| DHCP server | Ignore interface |
| IPv6 RA / DHCPv6 / NDP service | Disabled on the AP |

The LuCI version used CIDR notation instead of a separate subnet mask field. `/24` is equivalent to `255.255.255.0`.

![LAN configuration screen before the final CIDR and gateway entries](../assets/13-static-lan-cidr.jpg)

### LuCI rollback when changing subnets

Changing from `192.168.1.1` to `10.31.33.8` caused the old browser session to lose contact. LuCI rolled back the change after 90 seconds.

![LuCI automatic rollback warning](../assets/14-luci-rollback.jpg)

After checking the pending settings, the configuration was applied without the reconnect check. The laptop was temporarily configured on the new subnet and the new dashboard became reachable. This option should only be used when the intended settings have been verified and a recovery path is available.

Finally, a TP-Link LAN port was connected to a regular OpenWrt LAN port, and the laptop was returned to automatic IP and DNS assignment. The PoE WAN port was left unused. This avoids an additional layer of NAT and leaves the upstream router responsible for address assignments.

## 8. Validate and record the results

The laptop was connected to the OpenWrt 5 GHz network and received an address in the upstream DHCP pool. Both routers, an external IP address and a DNS hostname responded to ping. Windows reported a 721 Mbps PHY rate in both directions. The internet test reached 94.86 Mbps down and 96.13 Mbps up with 3 ms idle latency.

For the detailed data and limitations, see [Validation and performance](validation.md).

## 9. Follow-up work

- Use a correctly rated permanent power adapter; reassemble the housing safely.
- Verify a strong root password and unique Wi-Fi passphrase are configured.
- Save a private configuration backup; do not commit it to GitHub.
- Verify both wireless bands, the negotiated backhaul link after final cabling, and a reboot after AP configuration.
- Measure LAN throughput with a wired peer and perform extended packet-loss and stability tests.
- If the upstream service and hardware remain stable, evaluate whether OpenWrt should eventually become the main router.
