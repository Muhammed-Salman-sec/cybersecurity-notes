# Wi-Fi Security & WPA/WPA2 Password Attacks

## What is it?
Wi-Fi networks protected with WPA/WPA2-Personal use a shared password (pre-shared key). If this password is weak, an attacker can capture the authentication process and try to crack the password offline. This shows why strong passwords are critical for wireless networks.

## How does it work?
- When a device connects to a WPA/WPA2 network, it performs a **4-way handshake** with the router.
- The password itself is never sent, but the handshake contains enough information to verify a password guess.
- An attacker puts their wireless card into **monitor mode** to listen to nearby traffic.
- They capture the handshake, sometimes by briefly disconnecting a device (deauthentication) so it reconnects.
- The captured handshake is then tested offline against a wordlist (**dictionary attack**).
- If the real password is in the wordlist, it is found; if it is long and random, cracking becomes practically impossible.

## Tools I used
- Kali Linux
- Aircrack-ng suite (airmon-ng, airodump-ng, aireplay-ng, aircrack-ng)
- Wireless adapter that supports monitor mode

## What I learned
- The security of WPA2-Personal depends almost entirely on password strength.
- Short or common passwords can be cracked quickly with wordlists.
- Deauthentication attacks work because management frames in older standards are not protected.

## How to defend against it
- **Use a strong passphrase:** Long (12+ characters), random and not based on dictionary words.
- **Use WPA3** when possible: it protects against offline dictionary attacks (SAE).
- **Disable WPS:** It has known vulnerabilities that can bypass the password.
- **Enable Protected Management Frames (802.11w)** to reduce deauthentication attacks.
- **Use WPA2/WPA3-Enterprise** in organizations, so each user has individual credentials.

> ⚠️ Tested only on my own network in a lab environment for educational purposes.
