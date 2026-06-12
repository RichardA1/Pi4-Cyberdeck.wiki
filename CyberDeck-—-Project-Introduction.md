# CyberDeck — Project Introduction
**Platform:** Raspberry Pi 4  
**OS:** Debian 13 "Trixie" (Raspberry Pi OS Lite 64-bit)  
**Hostname:** pi4-cyberdeck  

---

## What is the CyberDeck?

The CyberDeck is a headless, self-contained Raspberry Pi 4 server that broadcasts its own private WiFi network and hosts a suite of local network services. It requires no monitor, no keyboard, and no cloud connection to operate — everything runs locally on the device.

Once powered on, it automatically:
- Broadcasts a WPA2-secured WiFi access point
- Shares internet access from its Ethernet connection to WiFi clients
- Serves a web-based status page
- Provides file sharing via Samba
- Runs an MQTT message broker for IoT devices

All administration is done remotely over SSH using PuTTY.

---

## Who Is This For?

The CyberDeck is designed for:
- **Makers and hobbyists** who want a portable, self-contained local server
- **IoT projects** that need a local MQTT broker without cloud dependency
- **Field deployments** where internet may be limited or unavailable
- **Home labs** that need a lightweight file server and web host

---

## Hardware Requirements

| Component | Details |
|-----------|---------|
| Raspberry Pi 4 | Any RAM variant (2GB minimum recommended) |
| MicroSD Card | 16GB minimum, Class 10 or faster |
| Ethernet cable | For internet passthrough from your router |
| Power supply | Official Pi 4 USB-C power supply recommended |
| Admin computer | Windows PC with PuTTY installed for SSH access |

---

## Network Architecture

```
Internet
    │
[Router]
    │  (DHCP — dynamic IP)
    │
[eth0 — Ethernet]
    │
[Raspberry Pi 4 — pi4-cyberdeck]
    │  NAT masquerade + IP forwarding
    │
[wlan0 — 192.168.4.1]
    │  SSID: CyberDeck-Private (WPA2)
    │  DHCP pool: 192.168.4.10 – 192.168.4.100
    │
[WiFi Clients — phones, laptops, IoT devices]
```

The Pi sits between your router and your WiFi clients, routing internet traffic through Ethernet while hosting local services on the `192.168.4.x` subnet.

---

## Services Overview

| Service | Software | Address | Port(s) |
|---------|----------|---------|---------|
| WiFi Access Point | hostapd | CyberDeck-Private | — |
| DHCP Server | dnsmasq | 192.168.4.1 | 67 |
| Web Status Page | Nginx | 192.168.4.1 | 80 |
| Reverse Proxy | Nginx | 192.168.4.1 | 8080 |
| File Sharing | Samba | 192.168.4.1 | 445 |
| MQTT Broker | Mosquitto | All interfaces | 1883 |
| MQTT WebSocket | Mosquitto | All interfaces | 9001 |

---

## Document Series

This project is documented across five guides, meant to be followed in order:

| # | Document | Purpose |
|---|----------|---------|
| 1 | **This document** | Project overview and architecture |
| 2 | **WiFi AP Setup** | hostapd, dnsmasq, NAT — the core network stack |
| 3 | **Nginx Setup** | Web status page and reverse proxy |
| 4 | **Samba Setup** | File sharing for www and public folders |
| 5 | **MQTT Setup** | Mosquitto broker with WebSocket support |
| 6 | **Configuration & Maintenance** | Customization, credentials, and day-to-day management |

---

## Key Design Decisions

**Why Debian 13 Trixie?**
Raspberry Pi OS Lite (64-bit) ships on Trixie as of 2026. It uses NetworkManager instead of the older `dhcpcd`, and `nftables` instead of `iptables`. The guides in this series are written specifically for this environment.

**Why is wlan0 unmanaged by NetworkManager?**
NetworkManager cannot manage a WiFi interface in AP mode the way hostapd needs to. Setting `wlan0` to unmanaged gives hostapd full control and avoids conflicts.

**Why a systemd oneshot service for the static IP?**
Since NetworkManager no longer manages `wlan0`, there is no DHCP or static IP assignment for that interface. A lightweight systemd service assigns `192.168.4.1/24` to `wlan0` after hostapd brings the interface up, replacing what NetworkManager would otherwise handle.

**Why is Nginx bound to 192.168.4.1 only?**
Nginx is intentionally restricted to the AP subnet so it is only reachable by WiFi clients. Ethernet-connected devices (on `192.168.1.x`) cannot reach the web interface. Samba and MQTT are available on all interfaces by design.

---

## Before You Begin

1. Flash Raspberry Pi OS Lite (64-bit) to your SD card using Raspberry Pi Imager
2. In Raspberry Pi Imager's advanced settings, set:
   - Hostname: `pi4-cyberdeck`
   - Enable SSH with password authentication
   - Set a username and password for the `pi` account
3. Insert the SD card, connect Ethernet, and power on
4. Find the Pi's IP address from your router's DHCP table, or use `pi4-cyberdeck.local`
5. Connect via PuTTY and proceed with the WiFi AP Setup guide
