![](/images/nmap-logo-256x256%201.png)


we have something its name [[Ports]] this ports for give us map over network open and close way to hack the port in every computer like 65535 port when computer open service the open one of the 65535 port like 445 or 22 or  21  ,, Windows NETBOIS can be found on port 139 and SMB 445 but this 65535 its still big and you can't see all of them in real scan so whe have  well-known ports its only ==1024== ports easy to scan and give reports

## Overview
- TCP Connect Scans (`-sT`)
- SYN "Half-open" Scans (`-sS`)
- UDP Scans (`-sU`)
---
- TCP Null Scans (`-sN`)
- TCP FIN Scans (`-sF`)
- TCP Xmas Scans (`-sX`)
this is three-way handshake . to be everything Comforable if you not good with this section go to Introductory Networking room

 ![](/images/{392B76AC-DEB8-4A9E-9922-E97F0B98A25C}.png)
Three way handshake has three stages . first the connecting terminal This is Request to the target server with the SYN flag set.
![](/images/{C940F576-F0D2-41E3-9241-13EDDB0CAD2F}.png)
This is one of the fundamental principles of TCP/IP networking, but how does it relate to Nmap?
- Well, as the name suggests, a TCP Connect scan works by performing the three-way handshake with each target port in turn. In other words, Nmap tries to connect to each specified TCP port, and determines whether the service is open by the response it receives.
if the port is close its come with RST falg.
![472](/images/{575D847E-0883-4448-9AB3-AB2E957D77AE}.png)
 but !! What if the port is open, but hidden behind a firewall?
 as With TCP scans, SYN scans (-sS) are used to scan the TCP port-range of a target ,the SYN scan sometimes referred to Half-open scan its mean sends Back a RST TCP packet after reciving a SYN/ACK from the Server (this prevents the server from repeatedly trying to make the request)
 
 ![](/images/cPzF0kU.png)

![](/images/bcgeZmI.png)

It can be used to bypass older Intrusion Detection But not with modern IDS solutions 
SYN is fast from TCP so its give you advantages Speed and stealth
### NULL, FIN, Xmas
The three scann its give you Firewall Evasion

Xmas scans (`-sX`) send a malformed TCP packet and expects a RST response for closed ports.
![](/images/gKVkGug.png)
### ICMP Network Scanning
we want to see which IP addresses contain active hosts, and which do not. One way to do this is by using Nmap to perform a so called "ping sweep" 

```terminal
joz@kali
> nmap -sn 192.168.0.0/24
```
The `-sn` switch tells Nmap not to scan any ports -- forcing it to rely primarily on ICMP echo packets (or (ARP - Address Resolution Protocol requests on a local network, if run with sudo or directly as the root user) and You should know about class in CIDR.

---
### NSE 
(Nmap Scripting Engine) is an incredibly powerful addition to Nmap,
- `safe`:- Won't affect the target
- `intrusive`:- Not safe: likely to affect the target  
- `vuln`:- Scan for vulnerabilities
- `exploit`:- Attempt to exploit a vulnerability
- `auth`:- Attempt to bypass authentication for running services (e.g. Log into an FTP server anonymously)
- `brute`:- Attempt to bruteforce credentials for running services
- `discovery`:- Attempt to query running services for further information about the network (e.g. query an SNMP server). 
it use ==_Lua_== programming language
 ---
 ## Work with NSE
  any script in Nmap right her https://nmap.org/nsedoc/
 - category using `--script=vuln`
 - `--script=<script-name>`
 ---
 ## Searching for Scripts 
 cheek on this website for git more info on the scripts https://nmap.org/nsedoc/
 and you can get the scripts to using from your local system like this
![](/images/aJdVSAP.png)

![](/images/scriptinglocal.png)

___Note the use of asterisks_ (`*`) _on either side of the search term_

---

### Firewall Evasion
- **Windows Firewall Behavior:** By default, Windows hosts block all **ICMP (ping)** packets, causing Nmap to assume the host is dead and skip scanning it. (If on the same local network, Nmap can use **ARP** requests instead to detect active hosts).

| Flag / Switch           | Function & Purpose                                                                              | Important Notes                                                                                                     |
| :---------------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| `-Pn`                   | Treats target hosts as alive and skips the initial ping discovery check (bypasses ICMP blocks). | Makes scans take much longer; if the host is actually dead, Nmap still checks every specified port.                 |
| `-f`                    | Fragments packets (splits them into smaller pieces) to evade detection by firewalls or IDS.     | Makes traffic harder for basic filters to inspect.                                                                  |
| `--mtu <number>`        | Alternative to `-f` that lets you specify the exact Maximum Transmission Unit (packet size).    | The `<number>` **must** be a multiple of `8`.                                                                       |
| `--scan-delay <time>ms` | Adds a time delay between sent packets.                                                         | Useful on unstable networks and helps bypass time-based firewall/IDS rate limits.                                   |
| `--badsum`              | Sends packets with an invalid checksum.                                                         | Real TCP/IP stacks drop these packets; if a reply comes back, a firewall or IDS is likely responding automatically. |


---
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
