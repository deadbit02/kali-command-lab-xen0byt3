# Operation Compass — Kali Linux Command Lab

## Submission Details
- **Name:** Jonah Micah D Lustan
- **GitHub Username:** deadbit02
- **Environment Used:** Practice Terminal
- **Honor Statement:** I typed every command myself and used only the authorized targets.

## Summary Values
- **Analyst Host:** kali
- **Lab IP:** 192.168.56.10
- **Gateway IP:** 192.168.56.1
- **Target:** scanme.nmap.org
- **Target IP:** 45.33.32.156
- **Open Ports:**
  - `22/tcp` — `ssh` (`OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)`)
  - `80/tcp` — `http` (`Apache httpd 2.4.7 ((Ubuntu))`)
  - `9929/tcp` — `nping-echo` (`Nping echo`)
  - `31337/tcp` — `tcpwrapped`
- **Decoded Flag:** `FLAG{Kali_Linux_Master}`
- **Decoded Bonus Message:** None / N/A

## Problems & Fixes
Checked `~/Desktop/kali-lab/reports` after starting in `~` to locate `final_report.txt` and `FINAL_REPORT_CLIENT.txt`, and used `sudo` where root privileges were required.

## Discussion Questions
1. **Which command was the quietest and which the noisier? Why?**
   - *Quiet:* Local read/inspect commands like `cat`, `head`, `tail`, `grep`, or `ip a` generate no external network traffic.
   - *Noisy:* Active network scanners and flood/packet tools like `nmap -A` or `arp-scan --localnet` send many probes across ports or hosts and leave clear network logs.
2. **How does the `curl` `Server` header compare to what `nmap -sV` reported?**
   - Both identify the web server on port 80 as Apache (`Apache/2.4.7 (Ubuntu)` in the HTTP `Server` header and `Apache httpd 2.4.7 ((Ubuntu))` in `nmap -sV`).
3. **What would a defender see in the pcap when you ran `nmap`?**
   - Many connection attempts/packets (such as SYN probes) coming from one source IP across multiple ports or services in a short window.
4. **Why is base64 not a security control?**
   - Base64 is a reversible encoding scheme with no secret key—anyone can decode it using standard tools (`base64 --decode`).
5. **Why does `arp-scan` only work on your local network?**
   - ARP operates at Layer 2 (data link) using broadcast frames within a local broadcast domain/subnet and is not routed across IP routers to remote networks.

## Screenshots (`screenshots/`)
- `screenshots/P00_workspace.png`
- `screenshots/P01_ip-gateway.png`
- `screenshots/P02_arp-scan.png`
- `screenshots/P03_dns-target-ip.png`
- `screenshots/P04_traceroute.png`
- `screenshots/P05_nmap-sv.png`
- `screenshots/P06_curl-headers.png`
- `screenshots/P07_wireshark-tcp-port-80.png`
- `screenshots/P08_open-ports-sed.png`
- `screenshots/P09_decoded-flag.png`
- `screenshots/P10_final-report.png`
- `screenshots/P11_cleanup-verified.png`
- `screenshots/FINAL_all-phases-passed.png`

## `reports/final_report.txt`
```text
=== OPERATION COMPASS FINAL REPORT ===
Analyst host: kali
Lab IP: 192.168.56.10 
Gateway: 192.168.56.1
Target: scanme.nmap.org
Target IP: 45.33.32.156
--- Open ports ---
22/tcp open ssh OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
80/tcp open http Apache httpd 2.4.7 ((Ubuntu))
9929/tcp open nping-echo Nping echo
31337/tcp open tcpwrapped
--- HTTP headers ---
HTTP/1.1 200 OK
Date: Thu, 03 Dec 2026 11:45:52 GMT
Server: Apache/2.4.7 (Ubuntu)
Accept-Ranges: bytes
Vary: Accept-Encoding
--- Packets captured ---
0
--- Decoded flag ---
FLAG{Kali_Linux_Master}
=== END ===
