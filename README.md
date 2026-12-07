# Cybersecurity Survival Notes

[![License](https://img.shields.io/github/license/Radz-04/Cybersecurity-survival-notes?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Radz-04/Cybersecurity-survival-notes?style=flat-square)](commits/main)
[![Stars](https://img.shields.io/github/stars/Radz-04/Cybersecurity-survival-notes?style=flat-square)](stargazers)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fradz-04.github.io%2FCybersecurity-survival-notes%2F&style=flat-square)](https://radz-04.github.io/Cybersecurity-survival-notes/)

A practical collection of **cybersecurity study notes, command references, and hands-on lab write-ups**. This repository brings together technical concepts and practical exercises from Linux, networking, penetration testing, TryHackMe, and Hack The Box.

The aim is to keep useful knowledge organised, explain the techniques behind the commands, and build a reference that can grow alongside my cybersecurity studies.

**[Open the website](https://radz-04.github.io/Cybersecurity-survival-notes/)** · **[Browse the notes](#documentation)** · **[Explore lab write-ups](#lab-write-ups)**

---

## Documentation

| Section | What it covers |
|---|---|
| [Cybersecurity Fundamentals](Cybersecurity-fundamentals/) | Core security concepts, including the CIA triad |
| [Linux](Linux/) | System architecture, permissions, command-line tools, networking, and security configuration |
| [Networking](Networking/) | Network fundamentals, addressing, communication, devices, DHCP, DNS, protocols, and transmission |
| [Penetration Testing](Penetration-Testing/) | Information gathering, footprinting, scanning, and enumeration |
| [Tools](Tools/) | Practical tool references, currently including Nmap |

### Linux

- [Architecture](Linux/Architecture.md) — Linux filesystem hierarchy and system architecture.
- [Cheatsheet](Linux/Cheatsheet.md) — Common commands and system administration references.
- [Networking](Linux/Networking.md) — Linux network configuration and security.
- [Permissions](Linux/Permissions.md) — File permissions, ownership, SUID, SGID, sticky bit, and `umask`.

### Networking

- [Basics](Networking/Basics.md) — Networking fundamentals, LANs, WANs, OSI, TCP/IP, and encapsulation.
- [Communication](Networking/Communication.md) — MAC and IP addressing, ports, ARP, and network communication.
- [Components](Networking/Components.md) — Hosts, interfaces, network devices, firewalls, and servers.
- [DHCP](Networking/DHCP.md) — Address allocation, DORA, leases, and relay agents.
- [DNS](Networking/DNS.md) — DNS hierarchy, resolution, resource records, caching, security, and troubleshooting.
- [Protocols](Networking/Protocols.md) — Common network protocols and service ports.
- [Transmission](Networking/Transmission.md) — Transmission media, signals, and duplex modes.

### Penetration Testing

- [Information Gathering](Penetration-Testing/Information-Gathering.md) — Reconnaissance, OSINT, DNS enumeration, and web/network discovery.
- [Footprinting and Scanning](Penetration-Testing/Footprinting-and-Scanning.md) — Host discovery, port scanning, service detection, and scan analysis.
- [Enumeration](Penetration-Testing/Enumeration.md) — Service and protocol enumeration across common network services.

### Tools

- [Nmap](Tools/Nmap.md) — Host discovery, port scanning, service/version detection, and Nmap Scripting Engine (NSE).

### Cybersecurity Fundamentals

- [CIA Triad](Cybersecurity-fundamentals/CIA_triad.md) — Confidentiality, Integrity, and Availability.

---

## Lab Write-ups

Practical notes from cybersecurity training platforms and lab environments. The folders are separated by platform to make new rooms and machines easy to find.

| Platform | Room / Machine | Topics | Write-up |
|---|---|---|---|
| **TryHackMe** | Letter | OSINT, historical research, information correlation | [Read](Lab-and-Machine/Try-Hack-Me/Letter.md) |
| **TryHackMe** | Lookup | Web enumeration, username discovery, initial access, Linux privilege escalation | [Read](Lab-and-Machine/Try-Hack-Me/Lookup.md) |
| **Hack The Box** | Expressway | IKE/IPsec, PSK analysis, SSH, Linux privilege escalation | [Read](Lab-and-Machine/Hack-The-Box/Expressway.md) |

*Some write-ups contain spoilers and solution details. Check the relevant platform's rules before sharing or using material from a lab.*

---

## Repository Structure

```text
Cybersecurity-survival-notes/
├── Cybersecurity-fundamentals/
├── Lab-and-Machine/
│   ├── Hack-The-Box/
│   └── Try-Hack-Me/
├── Linux/
├── Networking/
├── Penetration-Testing/
└── Tools/
```

Notes are written in Markdown and organised by topic or training platform. New rooms and machines can be added under their respective folders without mixing unrelated write-ups.

## Use the Notes

You can read the Markdown files directly on GitHub or browse them through the project website.

To keep a local copy:

```bash
git clone https://github.com/Radz-04/Cybersecurity-survival-notes.git
cd Cybersecurity-survival-notes
```

No installation is needed to read the notes.

## Contributing

Corrections, clearer explanations, and useful additions are welcome.

- Open an [issue](https://github.com/Radz-04/Cybersecurity-survival-notes/issues) to report an error or suggest an improvement.
- Submit a pull request for a focused change.
- Include sources or supporting context when correcting technical information.

Please keep contributions relevant, practical, and clear.

## Responsible Use

This repository is for **education and authorised security testing only**. Use the techniques and commands only on systems you own or have explicit permission to assess, including designated training platforms and lab environments.

The author does not encourage unauthorised access or malicious activity. You are responsible for following applicable laws and the terms of each training platform.

## Maintainer

Created and maintained by **[Radz-04](https://github.com/Radz-04)**.

This is a personal learning project. Notes are added and refined as I study new topics and complete practical labs.

- [GitHub Profile](https://github.com/Radz-04)
- [Project Website](https://radz-04.github.io/Cybersecurity-survival-notes/)

## License

This project is released under the [MIT License](LICENSE).
