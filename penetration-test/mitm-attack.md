# MITM (Man-in-the-Middle) Attack via ARP Spoofing

## Overview

**Goal:** Position the attacker's machine between a target host and the router on a local network through ARP spoofing, then intercept and inspect the target's traffic (visited sites, submitted credentials) using Wireshark.

## Prerequisites

- Attacker and target must be on the **same local network**.
- `dsniff` (provides `arpspoof`) and **Wireshark** installed.
- Root/administrative privileges (required for ARP spoofing and enabling IP forwarding).
- Perform this only in an authorized lab environment or with explicit, written permission.

## Tools Used

| Tool | Purpose |
|---|---|
| `nmap` | Discovers live hosts on the local network to find the target's IP |
| `arpspoof` (dsniff) | Sends forged ARP replies to poison the ARP cache of the target and router |
| IP forwarding (kernel setting) | Allows the attacker's machine to forward traffic transparently |
| `Wireshark` | Captures and filters the intercepted network traffic |

## Step-by-Step Process

**1. Discover the target machine's IP**
```bash
nmap 10.0.2.0/24
```
Scans the local subnet to find live hosts and their IP addresses, identifying the target machine.

**2. Spoof the target — tell it the attacker is the router**
```bash
arpspoof -t <TARGET_IP> <ROUTER_IP>
```
Sends forged ARP replies to the target, telling it that the attacker's MAC address corresponds to the router's IP address. The target then sends its outgoing traffic to the attacker instead of the real router.

**3. Spoof the router — tell it the attacker is the target (open a new terminal)**
```bash
arpspoof -t <ROUTER_IP> <TARGET_IP>
```
Does the reverse: tells the router that the attacker's MAC address corresponds to the target's IP. Together, these two commands place the attacker in the middle of both directions of the conversation (a bidirectional MITM position).

**4. Enable IP forwarding (open a new terminal)**
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```
By default, Linux drops packets that are not addressed to itself. This command tells the kernel to forward packets between the target and the router, keeping the connection working transparently. Without this step, the attack would simply cause a denial of service instead of allowing interception.

**5. Capture and inspect traffic**
```text
Open Wireshark → select interface eth0

Filter: arp
  → confirms the spoofed ARP packets are passing through (verifies the attack is working)

Filter: http
  → shows which websites/pages the target device is visiting

Filter: http.request.method == "POST"
  → isolates packets that may contain submitted user credentials (login forms, etc.)
```

## Important Notes

- This technique works against **plain HTTP traffic**. Properly configured HTTPS traffic is encrypted, so the request bodies and credentials are not visible this way — only the fact that a connection happened (and, with some tools, the SNI/hostname).
- If IP forwarding is not enabled correctly, the target will lose connectivity instead of having its traffic intercepted.

## Mitigation / Defense

- Enable **Dynamic ARP Inspection (DAI)** on managed switches to drop forged ARP replies.
- Enforce **HTTPS everywhere** (and HSTS) so credentials are not exposed even if traffic is intercepted.
- Use static ARP entries for critical hosts, or ARP-spoofing detection tools (e.g. `arpwatch`).
- Use a VPN when on untrusted networks.

## Disclaimer

Perform this only in an authorized lab environment or with explicit, written permission. Intercepting network traffic without consent is illegal in most jurisdictions.
