we have something its name [[Ports]] this ports for give us map over network open and close way to hack the port in every computer like 65535 port when computer open service the open one of the 65535 port like 445 or 22 or  21  ,, Windows NETBOIS can be found on port 139 and SMB 445 but this 65535 its still big and you can't see all of them in real scan so whe have  well-known ports its only ==1024== ports easy to scan and give reports
## Nmap Switches
In `nmap`, we use flags (switches) to make our network scans powerful and accurate for professional pentesting.

If you want to detect which operating system the target is running on, use `-O` (capital O):
```terminal
joz@kali
> sudo nmap -O 10.10.10.10
```
To see the exact version of services running on open ports, use `-sV`:
```terminal
joz@kali
> nmap -sV 10.10.10.10
```
If you want more detailed real-time output while scanning, use `-v` (or `-vv` for extra detail):
```terminal
joz@kali
> nmap -vv 10.10.10.10
```
To combine double verbosity with a SYN and service version scan:
```terminal
joz@kali
> sudo nmap -sS -sV -vv 10.10.10.10
```
To perform a fast TCP SYN stealth scan (default when running as root), use `-sS`:
```terminal
joz@kali
> sudo nmap -sS 10.10.10.10
```
To scan UDP ports (such as DNS `53` or SNMP `161`), use `-sU`:
```terminal
joz@kali
> sudo nmap -sU 10.10.10.10
```
To scan all 65,535 TCP ports instead of just the top 1,000, use `-p-`:
```terminal
joz@kali
> sudo nmap -sS -p- --min-rate 1500 10.10.10.10
```
To run default safe enumeration scripts alongside version detection, combine `-sC` and `-sV`:
```terminal
joz@kali
> nmap -sC -sV -p 22,80,445 10.10.10.10
```
To save your scan results into all formats (`.nmap`, `.gnmap`, `.xml`) for your report, use `-oA`:
```terminal
joz@kali
> sudo nmap -sS -sV -sC 10.10.10.10 -oA scan_report
```
---
### IDS (Intrusion Detection System)
Intrusion Detection System (IDS) is a system that detects unauthorised network and system intrusions. its Detection systems full three way handshake. **If you don't know the TCP SYN or -sS if the firewall catch the point of connection You will fail Your ip in table** ->



| ==🔴Flag / Syntax== | Purpose                                           | Real-World Scenario                                                                                              |
| :------------------ | :------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------- |
| `-sS`               | TCP SYN scan (stealth scan)                       | Fast port discovery without completing full TCP handshakes; avoids basic logging noise.                          |
| `-sT`               | TCP Connect scan                                  | Fallback when you lack raw socket privileges or need full OS TCP stack connections.                              |
| `-sU`               | UDP scan                                          | Finds services like DNS (`53`), SNMP (`161`), NTP (`123`), and TFTP (`69`) that TCP scans miss.                  |
| `-sV`               | Service & version detection                       | Identifies exact software and version strings (e.g., `OpenSSH 8.9p1`, `Apache 2.4.52`) for CVE checks.           |
| `-sC`               | Default NSE scripts                               | Runs safe, standard enumeration scripts (banners, SSL cert info, SMB/HTTP basics) automatically.                 |
| `-A`                | Aggressive scan                                   | Combines `-sV`, `-sC`, `-O` (OS detection), and `traceroute`; noisy, best on small targets or labs.              |
| `-p-`               | Scan all 65,535 TCP ports                         | Catches high or non-standard ports where internal/lab services often run instead of top 1,000 ports.             |
| `-p 80,443,8080`    | Scan specific ports/ranges                        | Fast targeted check on known web/admin ports or custom ranges (`-p 1000-9000`).                                  |
| `-Pn`               | Treat all hosts as online                         | Skips host discovery (ICMP/ARP) when firewalls block pings or ping sweeps fail.                                  |
| `-T4`               | Aggressive timing template                        | Speeds up scans on reliable networks/labs without losing too much accuracy (`-T2`/`-T3` for stealth/throttling). |
| `--open`            | Show only open ports                              | Keeps output clean by hiding closed and filtered ports during large scans.                                       |
| `--script <name>`   | Run specific NSE script(s)                        | Targeted checks like `--script smb-vuln*` or `--script http-enum` once ports are known.                          |
| `-oA <basename>`    | Output in all formats (`.nmap`, `.gnmap`, `.xml`) | Saves full human-readable output, grep-friendly output, and XML for parsing/archiving.                           |
| `-oN <file>`        | Normal output                                     | Saves standard terminal output to a `.txt` or `.md` file for easy reference.                                     |

## [[Scaning]]

| Category              | Flag / Syntax                   | Purpose                             | Real-World Pentest Scenario                                                                                             |
| :-------------------- | :------------------------------ | :---------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| **Host Discovery**    | `-sn`                           | Ping scan (disable port scan)       | Quickly map live hosts across an internal subnet (`10.10.10.0/24`) before scanning ports.                               |
| **Host Discovery**    | `-PS22,80,443,445,3389`         | TCP SYN Ping                        | Discover live hosts when ICMP (`ping`) is blocked by sending SYN packets to common open ports.                          |
| **Host Discovery**    | `-n`                            | Never do DNS resolution             | Speeds up internal scans significantly and avoids generating suspicious DNS lookup traffic.                             |
| **Performance**       | `--min-rate 1000`               | Minimum packets per second          | Forces Nmap to send at least 1,000 packets/sec; industry standard for fast `-p-` scans in exams/engagements.            |
| **Performance**       | `--max-retries 2`               | Cap probe retransmissions           | Prevents scans from stalling on heavily filtered ports (default is 10 retries).                                         |
| **Evasion**           | `-f` / `--mtu 24`               | Fragment IP packets                 | Splits TCP headers across tiny packets to bypass basic stateless packet filters/firewalls.                              |
| **Evasion**           | `-D RND:5` or `-D IP1,IP2,ME`   | Decoy scan                          | Masks your real IP among spoofed decoy IPs in target firewall/IDS logs.                                                 |
| **Evasion**           | `--source-port 53` (or `-g 53`) | Spoof source port                   | Exploits misconfigured firewalls that blindly allow inbound traffic coming from DNS (`53`) or HTTP (`80`).              |
| **Evasion**           | `--data-length 25`              | Append random data to packets       | Changes default Nmap packet sizes to evade signature-based IDS detection.                                               |
| **Version Intensity** | `--version-intensity 5`         | Control service probe depth (`0-9`) | Use `0-2` for fast/quiet banner grabs, or `7-9` when a service hides on a non-standard port.                            |
| **Scan Types**        | `-sN` / `-sF` / `-sX`           | Null, FIN, and Xmas scans           | Sends TCP packets with unusual flags to bypass stateless firewalls and distinguish open vs. closed ports on Linux/Unix. |
| **Scan Types**        | `-sA`                           | TCP ACK scan                        | Maps firewall rule sets (determines if ports are `filtered` vs. `unfiltered` by a stateful firewall).                   |

---
this three way 

| Scan Stage | Command | Speed & Noise | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Fast Scan** | `nmap -sS -p- --min-rate 1500 --max-retries 2 --open -n <TARGET_IP> -oA fast_scan` | Very fast; low-to-medium noise (no service/OS probes) | Quickly finding all open TCP ports before spending time enumerating services. |
| **Mid Scan** | `nmap -sC -sV -p <PORT1,PORT2> <TARGET_IP> -oA mid_scan` | Medium speed; moderate noise (banners + default NSE scripts) | Enumerating exact service versions and basic misconfigurations/info on confirmed open ports. |
| **Power Scan** | `nmap -sS -p- --min-rate 1500 --max-retries 2 --open -n -sC -sV -O --osscan-guess <TARGET_IP> -oA power_scan` | Slowest; high noise (all ports + banners + scripts + OS guess) | Deep single-target recon when you want maximum detail in one output set on authorized lab/target hosts. |

---
