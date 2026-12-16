
---
## well-known
---

| Port     | Protocol  | Service             | Common Use & Security Notes                                                                                                             |
| :------- | :-------- | :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **21**   | TCP       | **FTP**             | File transfer. Unencrypted by default (cleartext credentials); anonymous login is a classic misconfiguration.                           |
| **22**   | TCP       | **SSH**             | Secure remote shell and file transfer (`SCP`/`SFTP`). Encrypted; look for weak auth or exposed management access.                       |
| **23**   | TCP       | **Telnet**          | Unencrypted remote terminal access. Largely replaced by SSH; leaks credentials and traffic in plaintext.                                |
| **25**   | TCP       | **SMTP**            | Sending/routing email between mail servers. Open relays or banner info can reveal mail server versions.                                 |
| **53**   | TCP / UDP | **DNS**             | Domain name resolution (UDP for standard queries, TCP for zone transfers/large responses). Key for recon and spoofing/tunneling checks. |
| **80**   | TCP       | **HTTP**            | Unencrypted web traffic. Often hosts web apps, admin panels, or redirects to HTTPS.                                                     |
| **139**  | TCP       | **NetBIOS Session** | Legacy Windows file/printer sharing over NetBIOS. Common on internal networks alongside SMB.                                            |
| **443**  | TCP       | **HTTPS**           | Encrypted web traffic (HTTP over TLS/SSL). Check TLS configuration, certificates, and exposed web apps.                                 |
| **445**  | TCP       | **SMB**             | Modern Windows file sharing and RPC. High-value target on internal/Active Directory networks; check shares and patching status.         |
| **3389** | TCP       | **RDP**             | Windows Remote Desktop. High risk if exposed externally; often targeted by brute-force attacks.                                         |
