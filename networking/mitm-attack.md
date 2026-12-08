# Man-in-the-Middle (MITM) Attack

## What is it?
A Man-in-the-Middle attack happens when an attacker secretly places themselves between two devices that are communicating, such as a user and a router. The victims think they are talking directly to each other, but all traffic actually passes through the attacker. This allows the attacker to read, capture or even modify the data.

## How does it work?
The most common technique on local networks is **ARP spoofing**:
- Devices on a local network use ARP (Address Resolution Protocol) to match IP addresses with MAC addresses.
- ARP has no authentication, so devices trust any ARP reply they receive.
- The attacker sends fake ARP replies to the victim, saying "I am the router", and to the router, saying "I am the victim".
- Both devices update their ARP tables with the attacker's MAC address.
- From now on, traffic between the victim and the router flows through the attacker's machine.
- The attacker enables IP forwarding so the connection keeps working and the victim doesn't notice anything.

## Tools I used
- Kali Linux
- Aircrack-ng 
- Wireshark (for analyzing the captured traffic)

## What I learned
- How easily unencrypted traffic (HTTP) can be read once an attacker is in the middle.
- Why ARP is a weak point: it was designed for trust, not security.
- That HTTPS makes captured traffic mostly unreadable, which shows how important encryption is.

## How to defend against it
- **Use encryption:** HTTPS, VPNs and SSH protect data even if it is intercepted.
- **Dynamic ARP Inspection (DAI):** Network switches can validate ARP packets and block fake ones.
- **Static ARP entries:** For critical devices like gateways, ARP entries can be set manually.
- **Network monitoring:** Tools like Wireshark or arpwatch can detect duplicate or suspicious ARP replies.
- **Avoid untrusted public Wi-Fi** or use a VPN when connecting to one.

> ⚠️ Tested only in my own lab environment for educational purposes.
