# PiGuard

An independent, home-lab **network security node** built on a Raspberry Pi 5
configured as a transparent Ethernet bridge — sitting inline between the ISP
modem and the home router for full passive traffic visibility, with no changes
to the existing network.

> This repository documents the architecture. Financial/business analysis and
> any deployment-specific details are kept out of the public repo.

## Architecture
- **Transparent L2 bridge** (`br0` over two Ethernet interfaces) — inspects all
  traffic without acting as a router or breaking DHCP/NAT
- **IDS / NSM:** Suricata (IPS + 21 custom rules) and Zeek for structured
  traffic analysis
- **Detection daemons (Python, systemd):** real-time anomaly detection
  (Z-score on Zeek metrics), quantum-risk scoring (EWMA over legacy TLS cipher
  usage), DGA detection via DNS entropy, ARP-spoofing detection, honeypot
  alerting (OpenCanary)
- **Response:** TOTP-authenticated GPIO relay kill-switch that physically cuts
  the WAN link on a Tier-4 incident
- **Segmentation:** Main LAN and IoT VLANs, isolation enforced with iptables
- **State bus:** shared tmpfs JSON so every detection engine can act on signals
  from the others without coupling

## Custom rule themes
Post-quantum "harvest-now / decrypt-later" patterns, AI-exfiltration signatures,
and C2 beaconing.

## Status
Independent R&D project. Detection daemon source is not published here.

## License
MIT — see [LICENSE](LICENSE).
