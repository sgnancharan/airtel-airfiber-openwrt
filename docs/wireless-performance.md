# Wireless performance recovery — 15 December 2026

[Project overview](../README.md) · [Original validation](validation.md)

## Environment

- Airtel AAP4221ZY, MediaTek MT7981B, OpenWrt 25.12.6 (`r33311-981c978eff`), kernel 6.12.112, mediatek/filogic.
- Installed mt76/mt7915e package revision: `2026.03.19~39c960c3-r3`.
- TP-Link Archer AX10 (AX1500) remains the main router; the Airtel unit is a wired, bridged access point.
- Tested on a nominal 100 Mbps symmetric internet connection with an Intel BE201 Windows laptop, Samsung phone, Galaxy Tab A9+ and iPhone.

## Failure and isolation

The laptop initially negotiated a 721 Mbps Wi-Fi 6 link at -61 dBm, yet internet throughput was poor. Ethernet reportedly worked normally and the iPhone reached approximately 100 Mbps in both directions. Short idle ping tests showed 0% packet loss, but they did not capture behavior under load.

| Waveform test | Download | Upload | Idle RTT | Added download RTT | Added upload RTT | Grade |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Initial laptop | 65.3 Mbps | 24.4 Mbps | 35 ms | +151 ms | +908 ms | F |
| Later laptop | 41.7 Mbps | 19.9 Mbps | 33 ms | +41 ms | +934 ms | F |
| After trying AC/channel 36 | 44.8 Mbps | 24.7 Mbps | 33 ms | +55 ms | +862 ms | F |
| First successful laptop test | 96.4 Mbps | 97.8 Mbps | 38 ms | +8 ms | +0 ms | A |

Local iPerf3 tests to the AP initially yielded 25.1 Mbps upload and 146 Mbps download (receiver-side TCP rates, four streams, 20 seconds). This reproduced the upload bottleneck without using the ISP. Subsequent tests in the same troubleshooting session reached 378 Mbps upload and 311 Mbps download (30-second upload, 20-second download, four streams); the exact client association during those runs was not logged, so those figures are not a controlled wireless before/after comparison. The later Windows association confirmed connection to the Airtel AP.

A radio survey showed a reported noise floor of -92 dBm and historical channel busy fractions of approximately 12.6% on channel 36 and 7.6% on channel 149. The kernel log showed no explicit Wi-Fi initialization error; WED was disabled. Neither observation rules out a driver issue. Station dumps showed fluctuating rates and retry/failure counters, but the closely matching counter values should not be interpreted as an exact packet-loss percentage.

## Configuration that worked

| Setting | 2.4 GHz | 5 GHz |
| --- | --- | --- |
| Mode | 802.11ax (HE20) | 802.11ax (HE40) |
| Channel | 11 | 36 |
| Width | 20 MHz | 40 MHz |
| Configured transmit power | 20 dBm | 20 dBm |
| Regulatory country | IN | IN |
| Security | WPA2-Personal / CCMP | WPA2-Personal / CCMP |
| WMM | Enabled | Enabled |
| U-APSD advertisement | Disabled in UCI | Disabled; verified in generated hostapd config |
| Beacon interval | Default 100 TU | 100 TU |
| DTIM | Default 2 | 2 |

Use the actual country code and supported channels/power levels for your own location. These settings are an observed working combination, not a universal optimization profile. The 5 GHz beacon and DTIM values were verified in station output.

### Windows client settings

The Intel adapter's Advanced properties in Device Manager were adjusted during troubleshooting. The suggested profile was:

| Property | Test value |
| --- | --- |
| MIMO Power Save Mode | No SMPS |
| U-APSD Support | Disabled |
| Transmit Power | Highest |
| Preferred Band | Prefer 5 GHz |
| Throughput Booster | Disabled |
| Roaming Aggressiveness | Lowest |

The owner reported a dramatic improvement after changing Device Manager settings; individual property values were not independently captured. Multiple settings changed, so the exact causal property is unknown. Disabling client power-saving features can increase battery consumption.

### AP-side U-APSD experiment

Back up the current wireless configuration before making changes; use wired management if possible. On this particular installation the interface sections were named `default_radio0` and `default_radio1`. Verify your own names before applying settings.

```sh
cp /etc/config/wireless /root/wireless-before-uapsd-test
uci set wireless.default_radio0.uapsd='0'
uci set wireless.default_radio1.uapsd='0'
uci commit wireless
wifi reload
```

Wi-Fi clients briefly disconnect on reload. The original session also set the `uapsd_advertisement_enabled` UCI key; the generated hostapd output is the important verification, rather than assuming an arbitrary UCI key is supported.

```sh
grep -H -E '^(interface|uapsd_advertisement_enabled|wmm_enabled)=' /var/run/hostapd*.conf
```

The observed 5 GHz hostapd configuration contained `uapsd_advertisement_enabled=0` and `wmm_enabled=1`. Keep WMM enabled.

Rollback (if needed):

```sh
cp /root/wireless-before-uapsd-test /etc/config/wireless
wifi reload
```

## Final cross-device validation

Waveform results (separate test runs; Mbps and ms):

| Client | Download | Upload | Idle RTT | Added download RTT | Added upload RTT | Grade |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Windows laptop | 96.8 | 97.6 | 23 | +20 | +15 | A |
| Samsung Galaxy Tab A9+ | 96.8 | 94.4 | 36 | +11 | +23 | A |
| Samsung phone | 95.3 | 96.9 | 36 | +11 | +11 | A |

The phone previously also achieved 103.2/88.0 Mbps with grade B. The iPhone was reported to reach approximately 100/100 Mbps; no matching final Waveform grade was recorded.

Ookla results (latency columns are absolute RTT, not added latency):

| Client | Download (Mbps) | Upload (Mbps) | Idle (ms) | Download loaded (ms) | Upload loaded (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Laptop | 96.99 | 94.51 | 3 | 5 | 7 |
| Galaxy Tab A9+ | 96.18 | 96.64 | 4 | 13 | 20 |
| Samsung phone | 72.1 | 63.9 | 3 | 50 | 308 |

Fast.com separately reported 70/86 Mbps on the phone and 75/75 Mbps on the tablet. Results across providers and servers are not directly interchangeable. The Samsung phone still exhibited occasional loaded-latency spikes, so the outcome is substantial improvement, not a guarantee of uniform performance.

## Reproduce the diagnostics

On OpenWrt:

```sh
iw dev
iw dev phy1-ap0 station dump
iw dev phy1-ap0 survey dump
logread | grep -Ei 'mt76|mt7915|firmware|timeout|error'
apk update
apk add iperf3
iperf3 -s
```

On the LAN client (replace AP_IP with the actual AP address; Windows uses iperf3.exe):

```sh
iperf3 -c AP_IP -t 20 -P 4
iperf3 -c AP_IP -t 20 -P 4 -R
```

Forward is client upload; reverse is client download. Run a simultaneous local ping and monitor CPU during the test. Compare Ethernet, upstream Wi-Fi, and AP Wi-Fi using the same client and server; a wired LAN host is preferable for an additional bridged-throughput test. Stop the iPerf server with Ctrl+C after testing. Do not expose the test server to the internet.

## Conclusion and remaining work

The AP delivered approximately full plan speed and grade A on three tested clients without a firmware downgrade, EEPROM changes, WED enablement or SQM changes. The data support a local wireless/client interoperability bottleneck in the initial tests, but do not isolate a specific mt76 defect or power-saving feature as the root cause. Test long-term stability, 2.4 GHz performance, reboot persistence and the Samsung phone's intermittent loaded latency. Save a private LuCI configuration backup; never publish it or raw logs containing credentials, MAC addresses or public IPs.

All benchmark figures are transcribed from the owner's test screenshots and terminal logs. Raw screenshots from this session are intentionally not included because they contain identifying network information.

## Follow-up: unified SSID

After the above benchmarks, both routers were configured to advertise a common SSID. See [Unified Wi-Fi and client-driven roaming](wifi-roaming.md) for the channel layout, configuration steps and outstanding handoff tests. The above results are pre-roaming-configuration benchmarks.
