# Bug Bounty Roadmap: Weeks 1–2 – Networking Fundamentals

My study notes for the first two weeks of the bug bounty roadmap. Topics: network basics, protocols, ports, and IP addressing/subnetting.

## Table of Contents

1. [Network Types, Cabling & Equipment](#1-network-types-cabling--equipment)
2. [OSI vs TCP/IP Models](#2-osi-vs-tcpip-models)
3. [Internet, Network & HTTP Basics](#3-internet-network--http-basics)
4. [TCP vs UDP](#4-tcp-vs-udp)
5. [Domain Names](#5-domain-names)
6. [Ports & Common Services](#6-ports--common-services)
7. [IP Addressing & Subnetting](#7-ip-addressing--subnetting)
8. [Quick Reference Tables](#8-quick-reference-tables)

---

## 1. Network Types, Cabling & Equipment

| Type | Meaning |
|------|---------|
| **LAN** | Local Area Network |
| **MAN** | Metropolitan Area Network |
| **WAN** | Wide Area Network |

**Cable types:** Coaxial, UTP (Unshielded Twisted Pair), STP (Shielded Twisted Pair), Fiber optic

**Equipment:** RJ-45 connector, crimping tool, boot (connector cover)

---

## 2. OSI vs TCP/IP Models

A **protocol** is a set of rules that defines how devices communicate.

| Layer | OSI Model | TCP/IP Model |
|:-----:|-----------|--------------|
| 7 | Application | Application |
| 6 | Presentation | ↑ (merged into Application) |
| 5 | Session | ↑ (merged into Application) |
| 4 | Transport | Transport |
| 3 | Network | Internet |
| 2 | Data Link | Network Access |
| 1 | Physical | ↑ (merged into Network Access) |

---

## 3. Internet, Network & HTTP Basics

- **IP (Internet Protocol) address:** The identity of every device on a network. It makes sure data packets reach the correct device.
- **Port:** Determines which service the data arriving at an IP address goes to.
- **DNS** (UDP/TCP, port 53): Resolves domain names to IP addresses.
- **DHCP** (UDP, ports 67/68): Automatically gives devices an IP address and network settings (subnet mask, gateway, etc.).
- **HTTP** (TCP, port 80): Protocol that carries web pages and data. It is **unencrypted**.
- **NAT (Network Address Translation):** Translates private IPs inside a LAN into a single public IP address when traffic goes out to the internet.

---

## 4. TCP vs UDP

### TCP (Transmission Control Protocol)
- Connection-oriented and reliable: ensures data arrives **complete and in order**.
- Starts with a **3-way handshake** (SYN → SYN-ACK → ACK).
- Key features:
  - Lost packet detection and retransmission
  - Ordered delivery
  - Flow control: adjusts sending rate based on the capacity of the network and the receiving device
- Common TCP services: FTP, SSH, SMTP, DNS, HTTP, POP3, IMAP, HTTPS, RDP

### UDP (User Datagram Protocol)
- **No handshake**. Fast and lightweight.
- Does not verify that packets arrive.
- Use cases: online gaming, voice/video calls, live streaming
- Example service: **SNMP** (Simple Network Management Protocol), which manages devices on a network. Ports **161, 162**.

### Difference in short
| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | High | No guarantee |
| Speed | Slower | Faster |

---

## 5. Domain Names

A domain name consists of a **TLD**, an **SLD**, and optionally a **subdomain**.

| Part | Description | Example |
|------|-------------|---------|
| **TLD** (Top-Level Domain) | The extension | `.com`, `.org`, `.net` |
| **SLD** (Second-Level Domain) | The registered main name | `example` in `example.com` |
| **Subdomain** | Directs to a specific service or environment | `www`, `dev`, `vpn` |

Full example: `dev.example.com` → subdomain `dev`, SLD `example`, TLD `.com`

---

## 6. Ports & Common Services

### Port ranges

| Range | Type | Description |
|-------|------|-------------|
| 0–1023 | **Well-Known Ports** | Assigned to standard system and network services (e.g. 80, 443, 22, 53) |
| 1024–49151 | **Registered Ports** | Registered for specific applications or services (e.g. 3306, 8080) |
| 49152–65535 | **Dynamic / Ephemeral Ports** | Used temporarily by clients for outgoing connections |

**Client:** Software or hardware that connects to a server over a network and requests a service, data, or resource. Examples: web browsers, email apps, file and chat apps.

> When a network application runs on a device, the operating system assigns a port number to it. For example, a web server listens on port 80 or 8080.

### Common TCP services

| Service | Port | Description |
|---------|:----:|-------------|
| **SSH** | 22 | Authenticates and encrypts the connection. Protects server management traffic and SFTP / port-tunneled traffic. |
| **SFTP** | 22 | Carries all traffic inside a single encrypted SSH tunnel, with no separate data port needed. Authenticates through the SSH infrastructure. |
| **FTP** | 21 | File transfer. Generally unencrypted; the secure alternative is SFTP. |
| **SMTP** | 25 | Sending email between servers. |
| **POP3** | 110 | Email retrieval protocol. |
| **IMAP** | 143 | Email retrieval protocol. Keeps mail synchronized on the server. |
| **HTTPS** | 443 | Encrypted, secure web traffic. |
| **SMB** | 445 | Windows file and printer sharing. |
| **RDP** | 3389 | Windows Remote Desktop connection. |

---

## 7. IP Addressing & Subnetting

### What is an IP address?
- An IPv4 address is **32 bits** long and made of **4 parts (octets)** separated by dots. Each octet is **8 bits** and takes a value from **0–255**.
- Example: `192.168.1.10`
- It has two parts:
  - **Network:** like a neighborhood / street name
  - **Host:** like a door number

### What is subnetting?
Dividing a large IP network into smaller, more secure, and faster subnetworks.

**Subnet mask:** A filter that shows which part of the IP address is the network ("neighborhood") and which part is the host ("door number").

Example: IP `192.168.1.45`, mask `255.255.255.0`
- Network part: `192.168.1`
- Host part: `45`

### Subnets and CIDR

**CIDR** (Classless Inter-Domain Routing) notation is the shortened way of writing the mask.

| CIDR | Subnet Mask | Blocks | Ranges (last octet) | Block size |
|------|-------------|:------:|---------------------|:----------:|
| `192.168.1.0/24` | 255.255.255.0 | 1 (undivided) | 0–255 | 256 |
| `192.168.1.0/25` | 255.255.255.128 | 2 | 0–127, 128–255 | 128 |
| `192.168.1.0/26` | 255.255.255.192 | 4 | 0–63, 64–127, 128–191, 192–255 | 64 |

### Worked example: What are the network and range of `192.168.1.75/26`?

**Step 1:** `/26` means the first 26 of the 32 bits belong to the network.
Host bits = 32 − 26 = **6 bits**

**Step 2:** 2⁶ = **64** → each block has 64 IP addresses.

**Step 3:** Which block does 75 fall in? → **2nd block (64–127)**

**Answer:**
- **Network ID:** `192.168.1.64`
- **Broadcast:** `192.168.1.127`
- **Usable host range:** `192.168.1.65` – `192.168.1.126`

> Usable hosts per block = 2^(host bits) − 2 (network ID and broadcast are not assignable). For `/26`: 64 − 2 = **62** hosts.

---

## 8. Quick Reference Tables

### Port cheat sheet

| Port | Protocol | Transport |
|:----:|----------|-----------|
| 20/21 | FTP | TCP |
| 22 | SSH / SFTP | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP & UDP |
| 67/68 | DHCP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 143 | IMAP | TCP |
| 161/162 | SNMP | UDP |
| 443 | HTTPS | TCP |
| 445 | SMB | TCP |
| 3306 | MySQL | TCP |
| 3389 | RDP | TCP |
| 8080 | HTTP alternate | TCP |

### Subnet cheat sheet

| CIDR | Mask | Host bits | Addresses per block |
|------|------|:---------:|:-------------------:|
| /24 | 255.255.255.0 | 8 | 256 |
| /25 | 255.255.255.128 | 7 | 128 |
| /26 | 255.255.255.192 | 6 | 64 |
