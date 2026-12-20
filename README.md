[![License](https://img.shields.io/github/license/Radz-04/Cybersecurity-survival-notes?style=flat-square&color=orange)](https://github.com/Radz-04/Cybersecurity-survival-notes/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Radz-04/Cybersecurity-survival-notes?style=flat-square)](https://github.com/Radz-04/Cybersecurity-survival-notes/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/Radz-04/Cybersecurity-survival-notes?style=flat-square)](https://github.com/Radz-04/Cybersecurity-survival-notes)
[![GitHub stars](https://img.shields.io/github/stars/Radz-04/Cybersecurity-survival-notes?style=flat-square&color=yellow)](https://github.com/Radz-04/Cybersecurity-survival-notes/stargazers)

```text
 ██████╗██╗   ██╗██████╗ ███████╗██████╗ 
██╔════╝╚██╗ ██╔╝██╔══██╗██╔════╝██╔══██╗
██║      ╚████╔╝ ██████╔╝█████╗  ██████╔╝
██║       ╚██╔╝  ██╔══██╗██╔══╝  ██╔══██╗
╚██████╗   ██║   ██████╔╝███████╗██║  ██║
 ╚═════╝   ╚═╝   ╚═════╝ ╚══════╝╚═╝  ╚═╝
███████╗███████╗██████╗ ██╗  ██╗██████╗ ██╗████████╗██╗   ██╗
██╔════╝██╔════╝██╔═══╝ ██║  ██║██╔══██╗██║╚══██╔══╝╚██╗ ██╔╝
███████╗█████╗  ██║     ██║  ██║██████╔╝██║   ██║    ╚████╔╝ 
╚════██║██╔══╝  ██║     ██║  ██║██╔══██╗██║   ██║     ╚██╔╝  
███████║███████╗╚██████╗╚█████╔╝██║  ██║██║   ██║      ██║   
╚══════╝╚══════╝ ╚═════╝ ╚════╝ ╚═╝  ╚═╝╚═╝   ╚═╝      ╚═╝   
        ░▒▓█ S U R V I V A L   N O T E S █▓▒░
```

# Cybersecurity Survival Notes

An open-source collection of cybersecurity study notes covering Linux, networking, security fundamentals, Nmap, and penetration testing.

Technical explanations, command examples, and reference material for students and hands-on learners.

🌐 **[Website](https://radz-04.github.io/Cybersecurity-survival-notes/)**


## Contents

- [Linux](#-linux)
- [Cybersecurity Fundamentals](#-cybersecurity-fundamentals)
- [Tools](#-tools)
- [Networking](#-networking)
- [Penetration Testing](#-penetration-testing)
- [OSINT](#-osint)
- [Labs and Machines](#-labs-and-machines)
- [About the Project](#about-the-project)
- [Contributing](#contributing)
- [License](#license)
- [Disclaimer](#disclaimer)

---

### 📁 [Linux](./Linux/)

* **[Architecture.md](./Linux/Architecture.md):** Filesystem hierarchy and Linux system architecture.
* **[Permissions.md](./Linux/Permissions.md):** File permissions, chmod, chown, SUID, SGID, Sticky Bit and umask.
* **[Cheatsheet.md](./Linux/Cheatsheet.md):** Process management, systemd services, and system commands.
* **[Networking.md](./Linux/Networking.md):** iproute2 suite, DNS configuration, SSH hardening, fail2ban, TCP Wrappers and UFW.

### 📁 [Cybersecurity-fundamentals](./Cybersecurity-fundamentals/)

* **[CIA_triad.md](./Cybersecurity-fundamentals/CIA_triad.md):** Cybersecurity Fundamentals.

### 📁 [Tools](./Tools/)

* **[Nmap.md](./Tools/Nmap.md):** Network discovery, port scanning, service/OS detection, NSE scripting, and firewall/IDS evasion techniques.

### 📁 [Networking](./Networking/)

* **[Basics.md](./Networking/Basics.md):** Networking fundamentals, LANs, WANs, VPNs, OSI, TCP/IP, and encapsulation.
* **[Components.md](./Networking/Components.md):** Hosts, interfaces, network devices, firewalls, and servers.
* **[Transmission.md](./Networking/Transmission.md):** Signals, transmission media, and duplex modes.
* **[Protocols.md](./Networking/Protocols.md):** Common protocols, service ports, and how they work together.
* **[DHCP.md](./Networking/DHCP.md):** Automatic IP configuration, DORA process, DHCP leases, and relay agents.
* **[DNS.md](./Networking/DNS.md):** DNS hierarchy, domain names, resolution process, resource records, caching, DNS security, and troubleshooting.
* **[Communication.md](./Networking/Communication.md):** MAC and IP addressing, ports, ARP, and communication across networks.

### 📁 [Penetration Testing](./Penetration-Testing/)

* **[Information Gathering](./Penetration-Testing/Information-Gathering.md):** Reconnaissance methodology, OSINT, DNS enumeration, subdomain discovery, web fingerprinting, and network scanning.
* **[Footprinting and Scanning](./Penetration-Testing/Footprinting-and-Scanning.md):** Network mapping, TCP/IP fundamentals, host discovery, TCP/UDP port scanning, service and OS detection, NSE, firewall and IDS/IPS analysis, scan optimization, and result interpretation.
* **[Enumeration](./Penetration-Testing/Enumeration.md):** Service identification, Nmap Scripting Engine (NSE), Metasploit auxiliary scanners, subnet pivoting (`autoroute` and SOCKS5), and protocol-specific enumeration across FTP, SSH, SMTP, DNS, HTTP/S, SMB/NetBIOS, SNMP, LDAP/AD, RPC/NFS, databases, RDP, and WinRM.

### 📁 [OSINT](./Osint/)

* **[OSINT Fundamentals](./Osint/Fundamentals.md):** Open-source intelligence, information sources, active and passive reconnaissance, intelligence cycle, OSINT Framework, metadata analysis, source verification, and reporting.
* **[Google Dorking](./Osint/Google-Dorking.md):** Advanced search operators, search engine indexing, passive reconnaissance, information disclosure, and defensive countermeasures.
* **[Shodan](./Osint/Tools/Shodan.md):** Internet-facing service discovery, banner analysis, search filters, external attack surface assessment, CLI, API, and defensive countermeasures.

### 📁 [Labs and Machines](./Lab-and-Machine/)

Practical notes and write-ups from cybersecurity labs and training platforms.

#### TryHackMe

* **[Letter](./Lab-and-Machine/Try-Hack-Me/Letter.md) — TryHackMe:** An OSINT investigation using a damaged letter and historical records to find a postal code, name, and age.
* **[Lookup](./Lab-and-Machine/Try-Hack-Me/Lookup.md) — TryHackMe:** Web enumeration, username discovery, elFinder exploitation, Linux privilege escalation, and SUID/PATH hijacking.

#### Hack The Box

* **[Expressway](./Lab-and-Machine/Hack-The-Box/Expressway.md) — Hack The Box:** IKE/VPN enumeration, PSK analysis, SSH access, and Linux privilege escalation.

---

## About the Project

Cybersecurity Survival Notes is an open-source project created and maintained by [Radzivon Ferrigni Dioguardi](https://github.com/Radz-04).

I regularly update the repository as I continue studying cybersecurity, adding new material, improving existing explanations, and correcting mistakes.

## Contributing

Contributions are welcome!

If you find an error, have a clearer explanation, or want to share a useful example, feel free to open an issue or submit a pull request.

All contributions are reviewed before being merged to help keep the documentation accurate and useful.

## License

This project is licensed under the [MIT License](./LICENSE).

You are free to use, modify, and share the material under the terms of the license, including retaining the original copyright and license notice.

## Disclaimer

This repository is intended for educational purposes, cybersecurity learning, and authorized security testing only.

The examples, commands, scripts, techniques, and documentation provided are offered for informational purposes. Users are solely responsible for how they use this material and must ensure that their activities comply with applicable laws and regulations.

Do not use the information in this repository against systems, networks, or accounts without explicit authorization from their owners.

The author does not encourage or condone unauthorized access, malicious activity, or illegal use of the material.

The content is provided "AS IS", without warranties of any kind, as described in the MIT License.
