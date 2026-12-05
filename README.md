# Module 02 – Linux, Security Tools & Reconnaissance

**Author:** Tasbeeha Anum
**Environment:** Kali Linux (rolling, kernel 6.16.8) on VMware Workstation
**Module dates:** 30/11/2026 – 04/12/2026

This repository documents my hands-on work for Module 02: Linux fundamentals, security tooling, and building a controlled reconnaissance lab. All activity is performed on my own virtual machine / lab environment only.

## Task brief
Module 02 objectives: Linux fundamentals, passive vs active reconnaissance and DNS gathering, essential security tools (Nmap, Wireshark, Burp Suite, OWASP ZAP), and a controlled reconnaissance lab. Deliverables: GitHub repo and LinkedIn post.

![Module 02 task brief](screenshots/00-module-02-task-brief.png)

## Progress

| Day | Topic | Status |
|-----|-------|--------|
| 1 | Linux fundamentals: files, permissions, users/groups, processes, services | ✅ Complete |
| 4 Dec | Network troubleshooting and first DNS reconnaissance (dig, host) | ✅ Complete |
| 4–5 Dec | Controlled Recon Lab: host discovery, Nmap scans, Wireshark captures, Burp Suite setup | ✅ Complete |
| 5 Dec | Burp Suite interception and OWASP ZAP automated scan setup | ✅ Complete |

> All Module 02 activities are documented below, with screenshot evidence.

## Repository structure

```
Module-02/
├── README.md
├── reports/        # Written reports (Day 1 report included)
├── screenshots/    # Terminal evidence
└── scans/          # Scan outputs (to be added)
```

## Day 1 – Linux Fundamentals

### 1. File and directory management
```bash
mkdir -p ~/Module-02 && cd ~/Module-02
mkdir screenshots reports scans
touch notes.txt
echo "Linux Security and Reconnaissance Lab" > notes.txt
cp notes.txt backup.txt
ls -la
```
Created the project tree, populated a notes file and copied it.
![File and directory management](screenshots/01-file-directory-management.png)

### 2. Permissions and renaming
```bash
chmod 600 notes.txt   # owner read/write only
chmod 644 notes.txt   # others may read
mv backup.txt lab-notes.txt
```
![Permissions and renaming](screenshots/02-permissions-and-rename.png)

### 3. Users and groups
```bash
sudo groupadd labgroup
sudo useradd -m -s /bin/bash labuser
sudo usermod -aG labgroup labuser
id labuser
getent group labgroup
```
`labuser` (uid 1003) was created and confirmed as a member of `labgroup` (gid 1003).
![Users and groups](screenshots/03-users-and-groups.png)

### 4. Process monitoring
```bash
ps aux | head -15
top
```
Snapshot: 260 tasks (1 running, 259 sleeping, 0 zombie); CPU idle 98.8%.
![Process monitoring](screenshots/04-process-monitoring.png)

### 5. System and network inspection
```bash
uname -a
hostnamectl
ss -tuln
```
Identified Kali GNU/Linux Rolling, kernel 6.16.8+kali-amd64, x86-64, VMware guest. TCP port 22 is listening on IPv4 and IPv6.
![System and network inspection](screenshots/05-system-and-network-inspection.png)

### 6. Running services
```bash
sudo systemctl --type=service --state=running
```
20 running service units, including `ssh.service` and `NetworkManager.service`.
![Running services](screenshots/06-running-services.png)

### Security observation
SSH is enabled. This is not a vulnerability by itself; restrict access to trusted networks and disable it if it is not needed (`sudo systemctl disable --now ssh`).

## 4 Dec 2026 – Network Troubleshooting and DNS Basics

### 1. Diagnosing a dead network connection
Outbound traffic failed, so I worked from the bottom up.
```bash
ping -c 4 8.8.8.8      # connect: Network is unreachable
ip a                   # eth0: NO-CARRIER, state DOWN, no IPv4 address
ip route               # no default route
sudo systemctl restart NetworkManager
nmcli device status    # eth0 unavailable
```
Diagnosis: the interface was down at link level (`NO-CARRIER`), so restarting NetworkManager alone did not help.
![Network unreachable](screenshots/07-network-unreachable.png)

### 2. Restoring connectivity
```bash
sudo ip link set eth0 up
sudo systemctl restart NetworkManager
nmcli device status    # eth0 connected (Wired connection 1)
ip a                   # eth0 UP, 192.168.140.136/24 via DHCP
ping -c 4 8.8.8.8      # 4/4 received, 0% loss, avg ~136 ms
```
`dhclient` was not installed on Kali, but NetworkManager obtained the DHCP lease on its own.
![Network restored](screenshots/08-network-restored.png)

### 3. Installing DNS tooling
```bash
sudo apt install whois dnsutils -y
```
`dnsutils` resolved to `bind9-dnsutils`; `whois` 5.6.6 and the bind9 packages were upgraded.
![Install whois and dnsutils](screenshots/09-install-whois-dnsutils.png)

### 4. First DNS queries (passive reconnaissance)
```bash
whois --version
dig example.com
host example.com
```
Against `example.com`, `dig` returned two A records (`104.20.23.154`, `172.66.147.243`) from the lab resolver `192.168.140.2`. `host` added two AAAA records, the mail record and the HTTPS service binding.
![dig and host](screenshots/10-dig-and-host.png)

### 5. DNS record enumeration with dig
```bash
dig example.com A
dig example.com MX
dig example.com NS
dig example.com TXT
```
| Record | Result | What it tells us |
|--------|--------|------------------|
| A | `104.20.23.154`, `172.66.147.243` | Web hosting IPs (Cloudflare address space) |
| MX | `0 .` | A "null MX" (RFC 7505): the domain states it accepts no email |
| NS | `hera.ns.cloudflare.com`, `elliott.ns.cloudflare.com` | DNS is hosted by Cloudflare; the additional section also returned their IPv4 and IPv6 addresses |
| TXT | `v=spf1 -all` and a verification-style token | SPF with `-all`: no server is authorised to send mail for this domain |

All queries returned `NOERROR` from the lab resolver `192.168.140.2` and used only public DNS data, with no direct contact with the target's hosts. `example.com` is the reserved documentation domain, which suits lab practice.

![dig A and MX](screenshots/11-dig-A-and-MX.png)
![dig NS](screenshots/12-dig-NS.png)
![dig NS glue records and TXT](screenshots/13-dig-NS-glue-and-TXT.png)

## 4–5 Dec 2026 – Controlled Reconnaissance Lab

### Lab setup and scope
| Machine | Role | Address |
|---------|------|---------|
| Kali Linux | Attacker / analysis workstation | 192.168.140.136 |
| Metasploitable2 | Intentionally vulnerable target | 192.168.140.4 |
| Windows 7 x64 | Present in VMware, not used so far | n/a |

All scanning and packet capture was done **only against my own Metasploitable2 VM on an isolated VMware network**. Public-domain work was limited to DNS queries against `example.com`, the reserved documentation domain.

![Target VM network configuration](screenshots/14-target-vm-ifconfig.png)

### Passive vs active reconnaissance in this lab
| Type | What I did |
|------|-----------|
| Passive / public-data | `dig` and `host` DNS lookups, subdomain name checks against `example.com` |
| Active | Ping, Nmap port, version and OS scans of the lab target |

### 6. Subdomain check and host discovery
```bash
for sub in www mail ftp blog shop; do
  echo "Checking $sub.example.com"
  dig +short $sub.example.com
done
ping -c 4 192.168.140.4
```
Only `www.example.com` resolved (to the same two IPs as the apex domain); `mail`, `ftp`, `blog` and `shop` returned nothing. The target answered all 4 pings with 0% loss and TTL 64, which is typical of a Linux host.

### 7. Nmap port scan
```bash
nmap 192.168.140.4
```
The host was up with **23 open TCP ports** (977 closed) in 0.89 s, including FTP (21), SSH (22), Telnet (23), SMTP (25), DNS (53), HTTP (80), SMB (139/445), r-services (512–514), NFS (2049), MySQL (3306), PostgreSQL (5432), VNC (5900), IRC (6667), AJP (8009) and a web service on 8180.
![Ping and basic Nmap scan](screenshots/15-subdomain-check-ping-nmap-basic.png)

### 8. Service and version detection
```bash
nmap -sV 192.168.140.4
```
Completed in 53.43 s.

| Port | Service / version |
|------|-------------------|
| 21 | vsftpd 2.3.4 |
| 22 | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23 | Linux telnetd |
| 25 | Postfix smtpd |
| 53 | ISC BIND 9.4.2 |
| 80 | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/445 | Samba smbd 3.X – 4.X |
| 512–514 | netkit-rsh rexecd / rlogin / rshd |
| 1524 | "Metasploitable root shell" (bindshell) |
| 2121 | ProFTPD 1.3.1 |
| 3306 | MySQL 5.0.51a |
| 5432 | PostgreSQL 8.3.0 – 8.3.7 |
| 5900 | VNC (protocol 3.3) |
| 6667 | UnrealIRCd |
| 8009 | Apache Jserv (AJP 1.3) |
| 8180 | Apache Tomcat / Coyote JSP engine 1.1 |

![Nmap service detection](screenshots/16-nmap-service-version-scan.png)

### 9. OS detection
```bash
sudo nmap -O 192.168.140.4
```
Result: Linux 2.6.X (kernel 2.6.9 – 2.6.33), 1 network hop, VMware MAC address.
![Nmap OS detection](screenshots/17-nmap-os-detection.png)

### 10. Packet analysis with Wireshark 4.6.6
Captured on `eth0` while generating traffic between Kali and the target.
![Wireshark start page](screenshots/18-wireshark-start.png)

- **ARP and NTP:** repeated ARP broadcasts ("Who has 192.168.140.2? Tell 192.168.140.1") and an NTP client/server exchange between Kali and an external NTP server.
![ARP and NTP](screenshots/19-wireshark-arp-ntp.png)
- **ICMP (filter `icmp`):** echo request/reply pairs between 192.168.140.136 and 192.168.140.4, TTL 64.
![ICMP capture](screenshots/20-wireshark-icmp.png)
- **HTTP (filter `http`):** `GET / HTTP/1.1` from Kali to the target on port 80, answered with `200 OK (text/html)`. HTTP is unencrypted, so the request and response contents are readable in the capture.
![HTTP capture](screenshots/21-wireshark-http.png)

### 11. Burp Suite Community Edition: intercepting a request
Burp Suite Community v2026.8 (temporary project) was started with a live passive crawl task, which stayed empty until traffic went through the proxy.
![Burp Suite dashboard](screenshots/22-burp-suite-dashboard.png)

With **Intercept on**, I browsed to the target from the browser. The target's landing page is a Metasploitable2 menu listing TWiki, phpMyAdmin, Mutillidae, DVWA and WebDAV, and it prints the default login `msfadmin/msfadmin` in plain text.
![Target web homepage](screenshots/24-target-web-homepage.png)

Burp held the request before it reached the server, so its headers could be read (and, if wanted, edited) before choosing Forward or Drop:
```
GET / HTTP/1.1
Host: 192.168.140.4
Accept-Language: en-GB,en;q=0.9
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/151.0.0.0 Safari/537.36
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
```
![Burp intercepted request](screenshots/23-burp-intercept-request.png)

### 12. OWASP ZAP 2.17.0
ZAP was installed from the Kali repositories (`zaproxy` 2.17.0, 222 MB download), launched, and set to run without persisting the session. The Manage Add-ons screen showed ZAP's scanner and spider add-ons (ZAP also offered a newer core, 2.17.1).
```bash
sudo apt install zaproxy
```
![ZAP install](screenshots/25-zap-install.png)
![ZAP session dialog](screenshots/26-zap-session-dialog.png)
![ZAP add-ons](screenshots/27-zap-addons.png)

An **Automated Scan** was then pointed at the lab target `http://192.168.140.4` with the traditional spider enabled and the AJAX spider set to "If Modern". ZAP's own warning applies: only attack applications you have permission to test, and here that is my own lab VM. At the time of the screenshot the traditional spider was crawling the target and ZAP's alert counters showed High 0, Medium 5, Low 9, Informational 7.
![ZAP automated scan](screenshots/28-zap-automated-scan.png)

### Findings summary (lab target)
Metasploitable2 is deliberately insecure, and the scans show why:
- **Insecure web apps and credentials:** the web root advertises deliberately vulnerable apps (DVWA, Mutillidae, TWiki, phpMyAdmin, WebDAV) and publishes default credentials. ZAP's scan flagged 5 medium-risk alerts.
- **Large attack surface:** 23 open ports for a single host.
- **Cleartext and legacy remote access:** Telnet, rexec, rlogin, rsh and unauthenticated-style VNC are exposed.
- **Backdoor-style service on port 1524:** a bind shell listening for connections.
- **Outdated software:** Apache 2.2.8, OpenSSH 4.7p1, ProFTPD 1.3.1, MySQL 5.0.51a and PostgreSQL 8.3 are all very old, and vsftpd 2.3.4 is associated with a known backdoor (CVE-2011-2523).
- **Recommended hardening (for a real system):** close unused ports, remove legacy r-services and Telnet in favour of SSH, patch or replace outdated services, and put the rest behind a firewall.

## Key takeaways
- `chmod` modes (600 vs 644) directly control who can read a file.
- Users and groups are the foundation of Linux access control.
- Network faults are best debugged layer by layer: link (`ip a`), addressing, routing, then DNS/reachability.
- A, MX, NS and TXT records together map a domain's hosting, mail and DNS providers and email-spoofing protections (SPF).
- Nmap's `-sV` and `-O` turn a list of open ports into an inventory of software and versions, which is what makes outdated services easy to spot.
- Burp Suite's intercept mode shows exactly what a browser sends, which is the basis for testing how a web app handles manipulated requests. ZAP automates the discovery and passive/active checks.
- Wireshark shows what is actually on the wire: ARP, ICMP and plain HTTP are all readable.
- `dig` and `host` reveal a domain's IPs and mail setup without touching the target's hosts directly.
- `ss -tuln` and `systemctl` quickly reveal a host's exposed attack surface – the starting point for reconnaissance.

## Full report
- Complete Module 02 report with all screenshots: [`reports/Module-02-Full-Report.docx`](reports/Module-02-Full-Report.docx)

## Privacy note
Usernames, MAC addresses and VM identifiers in the screenshots have been blurred. Only private lab addresses (192.168.140.0/24) remain visible.

## Disclaimer
For educational use in an isolated lab. Never scan or test systems without explicit authorization.
