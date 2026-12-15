# Unified Wi-Fi and client-driven roaming

**Configured: 15 December 2026** · [Project overview](../README.md) · [Wireless performance recovery](wireless-performance.md)

The final stage of the project combines the existing TP-Link Archer AX10 and the repurposed Airtel AAP4221ZY into one logical wireless network. The objective is to let phones, tablets and laptops move between coverage areas without manually selecting a different saved network. The access points have a wired Ethernet backhaul, not a wireless repeater link.

## 1. Network topology

```mermaid
flowchart TD
    Internet --> T["TP-Link Archer AX10 / AX1500<br/>Main router: NAT, DHCP, gateway"]
    T -->|LAN-to-LAN Ethernet| O["Airtel AAP4221ZY / OpenWrt<br/>Bridged access point"]
    T --> T2["2.4 GHz · ch 1 · 20 MHz"]
    T --> T5["5 GHz · ch 149 · 20/40/80 MHz"]
    O --> O2["2.4 GHz · ch 11 · 20 MHz"]
    O --> O5["5 GHz · ch 36 · 40 MHz"]
    T2 -. same SSID and security .-> C["Wi-Fi clients"]
    T5 -.-> C
    O2 -.-> C
    O5 -.-> C
```

There is one LAN/subnet and one DHCP server on the TP-Link. The OpenWrt access point bridges both radios to its LAN and retains a separate management address on that subnet. Each radio retains its own BSSID (radio MAC address). Do not clone BSSIDs to make roaming work.

## 2. Final radio and network settings

| Setting | TP-Link Archer AX10 | Airtel AAP4221ZY (OpenWrt 25.12.6) |
| --- | --- | --- |
| Role | Main router | Wired access point |
| Network name | Shared SSID | Identical shared SSID on both radios |
| Passphrase | Same private passphrase | Same private passphrase |
| Security | WPA2-PSK [AES] | WPA2-PSK (CCMP) |
| 2.4 GHz channel | 1 | 11 |
| 2.4 GHz width | 20 MHz | 20 MHz (HE20) |
| 5 GHz channel | 149 | 36 |
| 5 GHz width | 20/40/80 MHz (auto width) | 40 MHz (HE40) |
| Smart Connect | Enabled | No coordinated band steering configured |
| OFDMA / TWT | Enabled in TP-Link UI | No change made specifically for roaming |
| OpenWrt configured TX power | Not applicable | 20 dBm on both bands |
| OpenWrt WMM / U-APSD | Not applicable | WMM enabled; U-APSD disabled |
| DHCP / NAT | Enabled | No separate DHCP server or NAT for bridged clients |
| 802.11r fast transition | Not verified / not coordinated | Leave disabled for this setup |

The shared SSID and matching security are visible in the supplied screenshots. Matching passphrases are required for normal roaming, but the OpenWrt passphrase was not visible or independently compared. The 2.4 GHz channels do not overlap at 20 MHz. The two configured 5 GHz channel groups are separated. Use only channels and power levels allowed by your actual regulatory domain; this installation uses India (IN).

## 3. TP-Link configuration

1. Sign in to the Archer AX10 local web administration interface.
2. Open **Wireless**. Enable Smart Connect and both frequency bands.
3. Set a single SSID (for example, `HomeWiFi`) and a strong private passphrase. Select WPA2-PSK [AES].
4. Expand **2.4 GHz / 5 GHz Advanced Settings**. Select 20 MHz and channel 1 for 2.4 GHz; select 20/40/80 MHz and channel 149 for 5 GHz where permitted.
5. Save. Keep DHCP and routing enabled on the main router. Leave OFDMA and TWT as shown in this installation unless troubleshooting independently.

![TP-Link wireless settings, cropped and redacted](../assets/16-tplink-roaming-redacted.png)

*Original screenshot excerpt: reduced to monochrome for publication. SSID and password are covered; the browser address bar is excluded.*

## 4. OpenWrt configuration

Before changing any setting, save a private backup using **System → Backup / Flash Firmware → Generate Archive**. Prefer a wired management connection to avoid losing SSH during a wireless reload.

1. Open LuCI → **Network → Wireless**.
2. Edit the 2.4 GHz AP and the 5 GHz AP individually. Under Interface Configuration, set the same ESSID as the TP-Link. Under Wireless Security, set WPA2-PSK with CCMP (AES) and the identical passphrase. Keep each interface attached to the LAN bridge.
3. Keep the previously validated 2.4 GHz HE20/channel 11 and 5 GHz HE40/channel 36 profiles. Do not undo the working WMM, U-APSD, transmit power, beacon or DTIM settings.
4. Save & Apply. Reconnect clients to the shared network. Remove obsolete saved SSIDs if they cause unwanted association.
5. Keep the upstream router as the sole DHCP server. Do not enable client isolation or create a separate routed subnet for the AP.

For this installation, the equivalent **SSID-only** SSH change is below. It assumes the current AP sections already have matching WPA2/CCMP and passphrases; use LuCI to enter the private password if necessary.

```sh
cp /etc/config/wireless /root/wireless-before-roaming
uci set wireless.default_radio0.ssid='HomeWiFi'
uci set wireless.default_radio1.ssid='HomeWiFi'
uci commit wireless
wifi reload
```

Replace the example SSID with the upstream router's exact name (case-sensitive). Confirm your interface section names first. Never paste credentials into public issues, commits or terminal screenshots. To restore the previous SSIDs, restore the private backup and reload Wi-Fi:

```sh
cp /root/wireless-before-roaming /etc/config/wireless
wifi reload
```

![OpenWrt wireless overview radio and channel excerpt](../assets/17-openwrt-roaming-redacted.png)

*Original LuCI screenshot excerpt: reduced to monochrome; SSID, BSSIDs, client MACs and client IPs are excluded. The original associated-station table showed four clients attached to the OpenWrt 5 GHz AP.*

## 5. What automatic roaming means here

This is an extended service set with independent APs and a common SSID, not a controller-managed mesh. Smart Connect can assist band selection within the TP-Link but does not establish coordination with OpenWrt. Phones and laptops decide when to switch AP or band; they may remain on a weaker BSSID until their roaming thresholds are reached. The strongest RSSI is not necessarily the best connection.

802.11k neighbor reports and 802.11v transition assistance may help if supported and correctly configured on the infrastructure and clients. 802.11r is fast authentication during a transition, not a mechanism that forces a device to roam; do not enable it blindly across these different vendors. Same-subnet roaming normally preserves the client's IP and gateway, but temporary packet loss or an application interruption is possible.

## 6. Verify the handoff

The screenshots establish the shared SSID, security mode, separate channel layout and successful client association. They do **not** yet establish a measured handoff between access points, roaming delay or uninterrupted calls.

- Stand near one AP, connect to the shared Wi-Fi and record the current BSSID, channel, signal and client IP.
- Start a continuous ping to the main router. Walk normally to the second coverage area without manually disconnecting Wi-Fi.
- Record the BSSID again. A changed BSSID alone may indicate a band switch on the same router, so check that the new BSSID actually belongs to the other AP.
- Confirm that the client IP and default gateway stay the same, then record ping loss and spikes. Repeat in the reverse direction and on each phone, tablet and laptop.
- Optionally test an active call or stream and log interruptions. Do not claim a zero-loss handoff without measuring it.

Windows commands (substitute the gateway address of your own network):

```bat
netsh wlan show interfaces
ipconfig
ping GATEWAY_IP -t
```

On OpenWrt, monitor association/disassociation events and station presence in a separate session:

```sh
logread -f
iw dev phy0-ap0 station dump
iw dev phy1-ap0 station dump
```

On Android, inspect the connected BSSID in a supported Wi-Fi details/analyzer app; on iOS, check the router's associated-client list if client-side BSSID information is unavailable. Keep the tests private or redact addresses before sharing them.

## 7. Troubleshooting and status

If a client sticks to a distant AP, first verify the password/security match, then check coverage, interference and actual BSSID changes. Avoid blindly increasing transmit power, forcing aggressive minimum RSSI thresholds, or changing the stable wireless performance profile. If necessary, adjust one variable at a time and retest; a client roaming setting may improve behavior on that client alone.

The preceding performance investigation recorded grade A Waveform results on the Windows laptop, Galaxy Tab A9+ and Samsung phone. These tests preceded the unified-SSID configuration and should not be presented as roaming benchmarks. Retest throughput, bufferbloat and reboot persistence after merging SSIDs.

**Current status:** common SSID and channel configuration verified from screenshots; clients associated successfully; actual cross-AP roaming timing, reliability and post-change performance remain to be measured. The password and real SSID are intentionally omitted from this public guide.
