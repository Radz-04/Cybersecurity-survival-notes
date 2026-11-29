# Enumeration

Service identification, protocol-specific enumeration, Nmap Scripting Engine (NSE), and auxiliary scanning techniques.

**Author:** Radzivon Ferrigni Dioguardi

## Contents

1. [Enumeration scope and methodology](#1-enumeration-scope-and-methodology)
2. [From port scanning to service enumeration](#2-from-port-scanning-to-service-enumeration)
3. [Nmap Scripting Engine (NSE)](#3-nmap-scripting-engine-nse)
4. [Metasploit auxiliary scanners](#4-metasploit-auxiliary-scanners)
   - [4.1 Importing Nmap scan results into Metasploit](#41-importing-nmap-scan-results-into-metasploit)
   - [4.2 TCP and UDP discovery with auxiliary modules](#42-tcp-and-udp-discovery-with-auxiliary-modules)
   - [4.3 Service enumeration with auxiliary modules](#43-service-enumeration-with-auxiliary-modules)
   - [4.4 Pivoting and scanning an internal subnet](#44-pivoting-and-scanning-an-internal-subnet)
5. [FTP enumeration (TCP/21)](#5-ftp-enumeration-tcp21)
6. [SSH enumeration (TCP/22)](#6-ssh-enumeration-tcp22)
7. [SMTP enumeration (TCP/25, 465, 587)](#7-smtp-enumeration-tcp25-465-587)
8. [DNS enumeration (TCP/UDP 53)](#8-dns-enumeration-tcpudp-53)
9. [HTTP, HTTPS, and web application enumeration](#9-http-https-and-web-application-enumeration)
10. [SMB and NetBIOS enumeration (TCP/139, 445)](#10-smb-and-netbios-enumeration-tcp139-445)
11. [SNMP enumeration (UDP/161)](#11-snmp-enumeration-udp161)
12. [LDAP and Active Directory discovery](#12-ldap-and-active-directory-discovery)
13. [RPC and NFS enumeration](#13-rpc-and-nfs-enumeration)
14. [Database service enumeration](#14-database-service-enumeration)
15. [RDP and WinRM enumeration](#15-rdp-and-winrm-enumeration)
16. [Additional services and common ports](#16-additional-services-and-common-ports)
17. [Evidence, validation, and reporting](#17-evidence-validation-and-reporting)
18. [Technical references](#18-technical-references)

## Command conventions

Commands use Linux shell syntax unless a Windows command is explicitly labeled. Replace the documentation placeholders with assets **inside the authorized scope**. The commands illustrate usage and do not claim that any scan or enumeration activity has been executed.

```bash
TARGET='192.0.2.10'
DOMAIN='example.com'
URL="http://$TARGET"
WORDLIST='/path/to/authorized-wordlist.txt'
DB_USER='db_user'
COMMUNITY='AUTHORIZED_READ_ONLY_COMMUNITY'
mkdir -p enum
```

`192.0.2.0/24` is a documentation-only IPv4 range and `example.com` is a reserved example domain. They are placeholders, not real targets. Check installed tool versions and options with `--version`, `--help`, or the local manual: package names, script availability, and wordlist paths can differ between distributions.

## Source and scope note

This is a standalone enumeration reference for the repository. It incorporates the topics presented in the supplied training PDF—Nmap-based service enumeration, NSE, importing Nmap scan results into Metasploit, auxiliary TCP/UDP discovery, FTP, SMB, web servers, MySQL, SSH, SMTP, and the two-subnet pivoting lab—and expands them with additional protocol coverage and current vendor/standards documentation. It is not presented as an exam handout or as a reproduction of one training provider's course. Commands are examples for authorized labs and assessments; they are not claims that a target was scanned.

## 1. Enumeration scope and methodology

Enumeration follows host discovery and port scanning. A port scan identifies reachable transport endpoints and may provide a first service guess. Enumeration makes protocol-aware requests to collect more detailed information about the software, configuration, identities, resources, and security controls exposed by those services.

Typical enumeration targets include:

- Service names, product versions, and protocol capabilities.
- Hostnames, domain names, workgroups, and directory information.
- Usernames and authentication methods that a service discloses.
- Shares, exported directories, virtual hosts, web paths, and application metadata.
- TLS certificates, supported protocol versions, and cryptographic algorithms.
- Database metadata and service configuration exposed without changing data.

An open port does not prove that a service is vulnerable. A banner does not always identify the installed package version: reverse proxies, patched distributions, custom builds, and deliberately altered banners can make a result incomplete or misleading. Record what the service actually disclosed and validate important conclusions with another source when possible.

### Scope and operating limits

| Item | What to establish before enumeration |
| --- | --- |
| In-scope assets | Approved IP addresses, CIDR ranges, hostnames, applications, and network segments. |
| Exclusions | Third-party services, shared hosting, CDNs, production systems, and assets not explicitly included. |
| Allowed actions | Banner checks, unauthenticated queries, authenticated reads, directory discovery, and NSE scripts. |
| Restricted actions | Password guessing, account lockout testing, writes, uploads, state-changing requests, and intrusive scripts. |
| Operational limits | Testing window, request rate, concurrency, timeout, and acceptable service impact. |
| Evidence | Target, source interface, date/time, tool version, command, output, and interpretation. |

A discovered hostname, redirect, share, or external address does not automatically become in scope. Confirm that it is authorized before contacting it. Avoid repeated authentication attempts: they can trigger account lockouts, monitoring alerts, or service-side rate limits.

### Passive information and active enumeration

| Activity | Example | Interaction with the target |
| --- | --- | --- |
| Passive research | Reviewing public documentation, search indexes, or previously collected data. | No direct request to the target is required. |
| Active enumeration | Connecting to FTP/SSH, sending an HTTP request, querying LDAP, or requesting an SMB share list. | Sends traffic to the target service. |

The classification depends on the requests actually sent, not on the name of the tool. A tool described as an OSINT tool may still perform DNS lookups, HTTP checks, or other active requests.

## 2. From port scanning to service enumeration

Start from the results of host discovery and port scanning. Enumerate services that were actually observed rather than assuming that a port number guarantees a specific application.

```bash
# Review the Nmap version and local script database.
nmap --version
nmap --script-help "default and safe"

# Identify services on known open TCP ports.
sudo nmap -sV -p 21,22,25,53,80,110,139,143,443,445,465,587,993,995,3306,3389,5432,5985,5986,8080 "$TARGET" -oA enum/services

# Check selected UDP services separately.
sudo nmap -sU -sV -p 53,69,123,137,161 "$TARGET" -oA enum/udp-services
```

The examples use a small, selected port list. Use the actual open ports from the earlier scan and adjust the list to the environment. UDP scans can take longer and may return ambiguous states because many UDP services do not respond to empty or unexpected probes.

### Useful Nmap options during enumeration

| Option | Purpose | Important detail |
| --- | --- | --- |
| `-sV` | Probe open ports to identify the service and, when possible, product/version information. | It sends application probes; it is more than a lookup of the port number. |
| `-p <ports>` | Select ports to inspect. | Use the ports found during scanning where possible. |
| `-p-` | Select ports 1-65535 for the scan type in use (TCP by default). | A full-range scan is a separate scanning decision, not a requirement for every enumeration step. |
| `-sU` | UDP port scanning. | No response does not prove that a UDP port is closed. |
| `-Pn` | Skip host discovery and treat the target as online. | It does not bypass a firewall; use it when the host is known but discovery probes receive no reply. |
| `-n` | Disable reverse DNS resolution. | Useful when names are not required or DNS traffic should be avoided. |
| `-oN <file>` | Save normal output. | Readable text output. |
| `-oX <file>` | Save XML output. | Useful for parsing or importing scan data into other tools. |
| `-oA <base>` | Save normal, XML, and grepable output. | Creates files with `.nmap`, `.xml`, and `.gnmap` extensions. |

Example: save a focused service scan in all three formats.

```bash
sudo nmap -sV -p 22,80,443,445 "$TARGET" -oA enum/target-services
```

Nmap's version detection uses probes and matching rules. The result can remain `unknown` when the service does not provide a recognizable response. Increasing version intensity can improve identification but also sends more probes and takes longer. Do not increase it automatically on every target.

### Port state is not the same as service identity

| State | Meaning from the scanner's point of view |
| --- | --- |
| `open` | An application is accepting connections or responding to the scan technique. |
| `closed` | The port is reachable, but no application is listening for the tested protocol. |
| `filtered` | Nmap cannot determine whether the port is open because probes are blocked or receive no usable response. |
| `open|filtered` | Nmap cannot distinguish an open port from a filtered one, a common UDP result. |
| `unfiltered` | The port is reachable, but the scan cannot establish whether it is open or closed. |

A state describes the observation made by a particular scan from a particular network position. Firewalls, NAT, routing, rate limits, and service behavior can change the result.

## 3. Nmap Scripting Engine (NSE)

The Nmap Scripting Engine (NSE) runs Lua scripts to automate tasks such as service discovery, additional version detection, protocol queries, configuration checks, and vulnerability detection. Scripts can run during different Nmap scan phases and may send requests beyond the initial port probe.

### NSE categories

| Category | Typical purpose | Operational note |
| --- | --- | --- |
| `default` | Scripts selected for a normal script scan. | Do not assume every default script is harmless; review the actual scripts first. |
| `safe` | Scripts not designed to crash services, exhaust resources, or exploit vulnerabilities. | Lower risk does not mean zero impact. |
| `discovery` | Collect additional information about hosts and services. | May query several service features or resources. |
| `version` | Extend Nmap's service/version detection. | Normally selected as part of `-sV`, not as a general script category to run manually. |
| `auth` | Examine authentication-related behavior. | Can include anonymous-access checks or authentication interactions. |
| `brute` | Perform credential guessing. | Requires explicit permission and a defined lockout policy. |
| `intrusive` | Scripts with greater chance of being disruptive or perceived as hostile. | Review and obtain explicit approval before execution. |
| `vuln` | Check for known vulnerabilities. | A check is not automatically safe or conclusive; review the script and its effects. |
| `dos`, `exploit`, `fuzzer` | Denial-of-service, exploitation, or fuzzing tests. | Do not use as routine enumeration. These can affect availability or change target state. |
| `external` | Interact with external systems or third-party services. | Consider privacy, scope, and information disclosure. |
| `broadcast`, `malware`, `info` | Network discovery, malware-related checks, or additional information. | Check the script documentation and expected network traffic. |

A script can belong to more than one category. NSE scripts are **not sandboxed**. Even a script in `default` or `safe` must be reviewed when the environment is sensitive.

### Inspect scripts before running them

```bash
# Find installed scripts matching a protocol.
ls /usr/share/nmap/scripts/ | grep -i '^smb-'

# Read the description, categories, and arguments of a script.
nmap --script-help smb-os-discovery
nmap --script-help smb-enum-shares

# Refresh the local script database after installing or changing scripts.
sudo nmap --script-updatedb
```

Script paths vary by installation. Use `nmap --datadir` or the local package documentation if `/usr/share/nmap/scripts/` is not present.

### Run selected scripts against known services

```bash
# Service and host information from an SMB endpoint.
sudo nmap -p 445 --script smb-os-discovery,smb-protocols,smb2-security-mode "$TARGET"

# SSH host key and algorithm information.
sudo nmap -p 22 --script ssh-hostkey,ssh2-enum-algos "$TARGET"

# FTP anonymous-access check.
sudo nmap -p 21 -sV --script ftp-anon "$TARGET"

# SMTP extension and command discovery.
sudo nmap -p 25,465,587 --script smtp-commands "$TARGET"
```

The examples select individual scripts rather than running every script. Check each script's NSEDoc page before using it, especially when it belongs to `intrusive`, `brute`, `vuln`, `dos`, or `exploit`.

## 4. Metasploit auxiliary scanners

Metasploit auxiliary modules can perform service discovery, port scanning, protocol enumeration, and other data-gathering tasks. Unlike exploit modules, an auxiliary scanner does not need to obtain code execution on the target. Its network behavior still depends on the selected module: some modules make simple banner requests, while others enumerate shares, query accounts, test authentication, or generate a large number of requests.

Read the module description and options before execution. Use `RHOSTS` only for approved systems, set a reasonable concurrency, and do not run credential-guessing, write, or destructive modules as part of routine enumeration.

### 4.1 Importing Nmap scan results into Metasploit

Nmap can store its results in XML. Metasploit Framework can import Nmap XML into its database, allowing discovered hosts and services to be reviewed alongside information collected by Metasploit modules.

First, create an XML file with Nmap. The `-oA` option saves normal, XML, and grepable output using the same basename.

```bash
# Run a focused scan against an authorized target and save all output formats.
sudo nmap -sV -p 21,22,25,53,80,139,443,445,3306 "$TARGET" -oA enum/target-services

# The XML file created by this command is:
# enum/target-services.xml
```

Then import the XML file from the Metasploit console:

```text
msfconsole

# Confirm that the Framework database is connected.
db_status

# Create or select a workspace for this assessment.
workspace -a enumeration_lab

# Import the Nmap XML report.
db_import /absolute/path/to/enum/target-services.xml

# Review imported records.
hosts
services
```

`db_import` detects the file type and imports supported scan reports, including Nmap XML. Run `db_status` first: if the Framework database is unavailable, the import and database commands will not work as expected. Use an absolute path when the working directory is uncertain.

Metasploit also provides `db_nmap`, which runs Nmap from inside the console and records the results in the current workspace:

```text
msf6 > workspace -a enumeration_lab
msf6 > db_nmap -sV -p 21,22,80,443,445 192.0.2.10
msf6 > hosts
msf6 > services
```

Use either an XML import or `db_nmap` according to the workflow. Do not assume that importing results automatically validates a service version or identifies a vulnerability; it stores scan observations for later review.

### 4.2 TCP and UDP discovery with auxiliary modules

Metasploit includes TCP scanning modules and UDP service-discovery modules. They do not all work in the same way.

| Module | What it does | Important limitation |
| --- | --- | --- |
| `auxiliary/scanner/portscan/tcp` | Tests TCP ports by completing a TCP connection (three-way handshake). | The connection is completed and may be logged by the target. It can be useful when raw-packet privileges are unavailable or when traffic must use an established pivot route. |
| `auxiliary/scanner/portscan/syn` | Sends raw TCP SYN probes and reports SYN/ACK responses as open ports. | Requires packet-capture/raw-packet capability and suitable privileges on the scanning host. It is not a SOCKS-based TCP connect scan. |
| `auxiliary/scanner/discovery/udp_sweep` | Sends probes for common UDP services across a range of hosts. | It is a service-discovery sweep, not a general scan of every UDP port from 1 to 65535. |

#### TCP connect scan with Metasploit

```text
msfconsole
use auxiliary/scanner/portscan/tcp
show options
set RHOSTS 192.0.2.10
set PORTS 21,22,25,53,80,139,443,445,3306
set ConnectTimeout 5
run
```

The module completes the TCP handshake on each selected port. Its documented default range is `1-10000`; set `PORTS` explicitly when you need a predictable, focused test. Keep in mind that a completed connection can appear in application or security logs.

#### SYN scan with Metasploit

```text
use auxiliary/scanner/portscan/syn
show options
set RHOSTS 192.0.2.10
set PORTS 22,80,443,445
run
```

The SYN module uses raw packet capture. If it cannot capture or send the required packets, inspect the module's error output and local privileges rather than assuming the target is filtered. Use Nmap `-sS` as the alternative when it is available and appropriate.

#### UDP service discovery with Metasploit

```text
use auxiliary/scanner/discovery/udp_sweep
show options
set RHOSTS 192.0.2.10
set THREADS 5
run
```

The UDP sweep sends protocol-specific probes for commonly encountered UDP services. It is useful for discovering services such as DNS, SNMP, NTP, and NetBIOS across a permitted network range. It does **not** replace a full UDP port scan.

For a targeted UDP port scan, use Nmap:

```bash
sudo nmap -sU -sV -p 53,69,123,137,161 "$TARGET" -oA enum/udp-services
```

For a wider UDP assessment, expand the port range only when the time window and network impact have been agreed. UDP scans can be slow because silent services and rate-limited ICMP responses leave ports in an ambiguous state such as `open|filtered`.

### 4.3 Service enumeration with auxiliary modules

Metasploit contains service-specific scanners. The module names below are present in the Framework documentation or source tree; use `info` and `show options` to check the version installed on the assessment machine.

| Service | Example module | Typical information collected |
| --- | --- | --- |
| FTP | `auxiliary/scanner/ftp/ftp_version` | FTP banner and service identification. |
| SSH | `auxiliary/scanner/ssh/ssh_version` | SSH identification string, host-key information, and supported cryptographic algorithms. |
| SMTP | `auxiliary/scanner/smtp/smtp_version` | SMTP banner. |
| HTTP | `auxiliary/scanner/http/http_version` | HTTP server response and version information. |
| SMB | `auxiliary/scanner/smb/smb_version` | SMB dialects, signing requirements, capabilities, and some server information. |
| SMB shares | `auxiliary/scanner/smb/smb_enumshares` | Share names and the access information available to the supplied session or credentials. |
| MySQL | `auxiliary/scanner/mysql/mysql_version` | MySQL protocol version information. |

Example: identify an FTP banner.

```text
use auxiliary/scanner/ftp/ftp_version
show options
set RHOSTS 192.0.2.10
set RPORT 21
set THREADS 1
run
```

Example: identify an HTTP service on a non-standard port.

```text
use auxiliary/scanner/http/http_version
show options
set RHOSTS 192.0.2.10
set RPORT 8080
set THREADS 1
run
```

For an HTTPS listener, check whether the module exposes an `SSL` option and enable it when appropriate. Do not assume that a non-standard port uses HTTP or TLS just because of its number; confirm the protocol first.

Example: inspect the SMB version and signing information.

```text
use auxiliary/scanner/smb/smb_version
show options
set RHOSTS 192.0.2.10
run
```

Share enumeration is more intrusive than reading a service banner. Only run `smb_enumshares` or similar modules when share enumeration is explicitly allowed. Avoid enabling recursive file spidering, file downloads, or write operations unless they are specifically in scope.

#### Authentication checks are a separate activity

The course PDF also mentions auxiliary modules that test credentials. These modules do not identify a service banner: they submit authentication attempts and must be treated as a separate, explicitly authorized test. Examples present in the current Metasploit Framework documentation/source include:

| Service | Authentication module | Purpose |
| --- | --- | --- |
| FTP | `auxiliary/scanner/ftp/ftp_login` | Tests FTP authentication; supports anonymous-login checks and credential validation. |
| SSH | `auxiliary/scanner/ssh/ssh_login` | Tests SSH username/password combinations and can create a session after a successful login. |
| SMB | `auxiliary/scanner/smb/smb_login` | Tests SMB credentials and can record successful credentials in the Framework database. |
| MySQL | `auxiliary/scanner/mysql/mysql_login` | Tests database authentication against a MySQL-compatible service. |

Before using any of them, confirm that credential testing is explicitly included in the rules of engagement. Agree on the permitted accounts, credential source, request rate, concurrency, test window, and account-lockout response. Prefer a small set of approved test credentials over an unrestricted password list. Inspect `info <module>` and `show options` first; do not assume that module defaults are appropriate for a production environment.

### 4.4 Pivoting and scanning an internal subnet

Pivoting uses an authorized session on a host that can reach another network to route assessment traffic through that host. The PDF's lab diagram describes this sequence: identify open ports on the first target, obtain an authorized foothold, use that host to reach a different subnet, and then enumerate a second target from the permitted internal network.

```text
[Assessment machine]
        |
        | Existing authorized session
        v
[Pivot host: reachable from the assessment machine]
        |
        | Internal interface / route
        v
[Second subnet: authorized internal target]
```

A pivot host must have network reachability to the second subnet, and the tester must already have a valid session type supported by Metasploit's routing features. The exact internal address range must be established from the lab or authorized network documentation. Do not infer or scan adjacent networks merely because a session exposes them.

#### Add a route with AutoRoute

The `post/multi/manage/autoroute` module can add routes discovered from the pivot host or add one specified subnet. The example below adds a documentation subnet through session `1`; replace it with the subnet and session ID from the authorized lab.

```text
# Background the existing Meterpreter session.
meterpreter > background

# Add the internal route through the existing session.
msf6 > use post/multi/manage/autoroute
msf6 post(multi/manage/autoroute) > show options
msf6 post(multi/manage/autoroute) > set SESSION 1
msf6 post(multi/manage/autoroute) > set CMD add
msf6 post(multi/manage/autoroute) > set SUBNET 10.10.20.0
msf6 post(multi/manage/autoroute) > set NETMASK /24
msf6 post(multi/manage/autoroute) > run

# Verify the route in Metasploit's routing table.
msf6 > route print
msf6 > route get 10.10.20.15
```

`SESSION` is the established session used as the gateway. `SUBNET` and `NETMASK` describe the internal network; the `/24` prefix in this example is only a placeholder. Metasploit's route table is separate from the operating system's own route table.

The module can also try to discover routes from the pivot host's routing table. Review the routes it proposes and retain only routes that are within the assessment scope:

```text
use post/multi/manage/autoroute
set SESSION 1
set CMD autoadd
run
route print
```

#### Scan an internal target through the route

Once the route is registered, Metasploit modules can direct traffic to an approved host in that subnet through the session:

```text
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.10.20.15
set PORTS 22,80,445,3389
set ConnectTimeout 5
run
```

Use a small port list first. A successful route does not mean every service or protocol is reachable; firewalls and the pivot host's own network rules still apply.

#### Use the Metasploit SOCKS proxy with external tools

To route supported external applications through Metasploit, start the `auxiliary/server/socks_proxy` module and bind it to loopback so it is not exposed to the LAN:

```text
use auxiliary/server/socks_proxy
show options
set SRVHOST 127.0.0.1
set SRVPORT 1080
set VERSION 5
run -j
jobs
```

Configure Proxychains-NG to use the local proxy. In the ProxyList section of `/etc/proxychains.conf`, add:

```text
socks5 127.0.0.1 1080
```

Then run a focused TCP connect scan through the proxy:

```bash
proxychains4 nmap -sT -Pn -n -p 22,80,445 10.10.20.15
```

The `-sT` option is important: a normal SOCKS proxy carries application TCP connections, not Nmap's raw SYN packets or ordinary UDP probes. Do not expect `-sS` or `-sU` to work through this TCP SOCKS path. Proxychains support also depends on how the application creates sockets; validate connectivity with one approved host and port before using a larger scan.

Metasploit's `portfwd` command can forward one local TCP port to one remote host/port, but Rapid7 documents it as a limited and discouraged approach compared with SOCKS routing. Use it only when a single-port forward is specifically needed and the installed Framework supports it.

#### Pivot verification and cleanup

- Check the session ID before adding a route; the route must point to the intended pivot session.
- Use `route get <internal-IP>` to confirm which session Metasploit will use.
- Keep a record of the pivot host, internal subnet, routes, and ports tested.
- Remove only the route created for the assessment when testing is complete. For example, `route remove 10.10.20.0/24 1` removes that route through session `1`; check `route print` afterwards.
- Do not use `route flush` unless you intend to remove every Metasploit route in the current context.

Pivoting is a network-access technique, not proof that the second target is vulnerable. Record the second target's scan and enumeration results separately from the first host's findings.

### Find and inspect a scanner

Search the installed module database rather than relying on a module name copied from an older tutorial:

```text
msfconsole

search type:auxiliary name:ftp
search type:auxiliary name:ssh
search type:auxiliary name:http
search type:auxiliary name:smb
search type:auxiliary name:mysql

info auxiliary/scanner/ftp/ftp_version
```

Module names, options, and support for specific protocols can change between Framework releases. `info <module>` and `show options` are the source of truth for the local installation.

## 5. FTP enumeration (TCP/21)

File Transfer Protocol (FTP) transfers files between a client and a server. The control connection normally uses TCP port 21. Data connections are negotiated separately: active and passive FTP use different connection arrangements, so TCP port 20 is not guaranteed to be open in every deployment.

FTP does not encrypt credentials or file contents by default. FTPS adds TLS; SFTP is a different file-transfer protocol that runs over SSH and commonly uses TCP port 22.

### What to inspect

- Server banner and reported software/version.
- Whether anonymous access is enabled.
- Accessible directories and file names.
- Read and write permissions, without changing files unless explicitly authorized.
- Whether the service requires explicit FTPS or supports another protected mode.

### Commands

```bash
# Identify the service and check for anonymous access.
sudo nmap -sV -p 21 --script ftp-anon,ftp-syst "$TARGET"

# Connect with an interactive FTP client.
ftp "$TARGET"
```

In an interactive FTP session, commands such as `HELP`, `SYST`, `FEAT`, and `PWD` can reveal supported features and the current directory. Use `LIST` only where directory listing is permitted. Do not upload, delete, rename, or overwrite files during read-only enumeration.

An anonymous login result means the server accepted the anonymous account for the tested connection. It does not prove that every directory is readable or writable. Check the permissions reported for each accessible resource.

## 6. SSH enumeration (TCP/22)

Secure Shell (SSH) is an encrypted protocol for remote login and administration. The server normally listens on TCP port 22, although it can use another configured port. The initial protocol exchange can disclose an identification string; the SSH handshake also negotiates key-exchange, host-key, encryption, MAC, and compression algorithms.

### What to inspect

- SSH protocol version and server identification string.
- Server host key types and fingerprints.
- Supported key-exchange, encryption, MAC, and compression algorithms.
- Authentication methods, when their enumeration is permitted.

### Commands

```bash
# Identify SSH service and reported version.
sudo nmap -sV -p 22 "$TARGET"

# Collect the server host key and supported algorithm lists.
sudo nmap -p 22 --script ssh-hostkey,ssh2-enum-algos "$TARGET"

# Collect host keys using the OpenSSH client tools.
ssh-keyscan -T 5 -p 22 "$TARGET" 2>/dev/null | ssh-keygen -lf -
```

`ssh-keyscan` retrieves the key offered by the remote endpoint; it does **not** authenticate that key. Compare the fingerprint with a trusted source before relying on it.

The NSE script `ssh-auth-methods` can query authentication methods, but it is categorized as `intrusive` and uses a supplied username during the authentication exchange. Review its documentation and only run it where this check is explicitly allowed.

A banner alone does not prove that a package is vulnerable or unpatched. Vendors may backport fixes without changing the upstream version string. Verify the operating system package and security advisories before reporting a vulnerability.

## 7. SMTP enumeration (TCP/25, 465, 587)

Simple Mail Transfer Protocol (SMTP) is used to transfer email. TCP port 25 is commonly used for server-to-server transport. Port 587 is commonly used for message submission with STARTTLS, while port 465 is registered for message submission over implicit TLS.

### SMTP commands

| Command | Purpose | Enumeration value |
| --- | --- | --- |
| `EHLO` | Identifies the client and requests the server's extensions. | Shows advertised capabilities such as `STARTTLS` and `AUTH`. |
| `HELO` | Basic SMTP greeting. | Useful with servers that do not support ESMTP extensions. |
| `VRFY` | Requests verification of a mailbox or user name. | May disclose whether a mailbox exists; servers can restrict or disable useful responses. |
| `EXPN` | Requests expansion of a mailing list. | May expose list membership if enabled. |
| `STARTTLS` | Requests a TLS upgrade on a plaintext SMTP connection. | Indicates whether the server offers TLS on that endpoint. |
| `QUIT` | Ends the SMTP session. | Closes the connection cleanly. |

`VRFY` and `EXPN` behavior is implementation- and policy-dependent. A rejected or generic response does not prove that a mailbox is invalid. Avoid testing large username lists unless user enumeration is explicitly in scope.

### Commands

```bash
# Enumerate SMTP commands and extensions.
sudo nmap -sV -p 25,465,587 --script smtp-commands "$TARGET"

# Test whether the server discloses recipient/user information (only when approved).
sudo nmap -p 25,465,587 --script smtp-enum-users "$TARGET"

# Inspect STARTTLS on the submission port.
openssl s_client -starttls smtp -connect "$TARGET:587" -crlf

# Inspect implicit TLS on port 465.
openssl s_client -connect "$TARGET:465" -crlf
```

After connecting with `openssl s_client`, issue `EHLO example.com` and inspect the response. Do not send a mail transaction unless message delivery testing is explicitly authorized.

The NSE script `smtp-enum-users` can test recipient/user disclosure through supported SMTP methods. Server policy may return generic responses or disable verification, so a response is not always proof that a mailbox exists. `smtp-open-relay` checks a different issue: whether the server will relay mail for an unauthorized sender/recipient combination. Both scripts perform additional active checks and must be used only when the assessment scope explicitly permits them.

## 8. DNS enumeration (TCP/UDP 53)

The Domain Name System (DNS) resolves names and stores records that describe hosts, mail servers, name servers, and other services. DNS commonly uses UDP port 53 for queries and TCP port 53 when a larger response or a zone transfer requires it. A DNS server can be authoritative for a zone, provide recursive resolution, or perform both roles.

### Common record types

| Record | Purpose |
| --- | --- |
| `A` | Maps a name to an IPv4 address. |
| `AAAA` | Maps a name to an IPv6 address. |
| `NS` | Identifies authoritative name servers for a zone. |
| `MX` | Identifies mail exchangers for a domain. |
| `CNAME` | Defines an alias for another DNS name. |
| `TXT` | Stores text data, including SPF and domain-verification records. |
| `SOA` | Provides start-of-authority information for a zone. |
| `PTR` | Supports reverse DNS lookups. |
| `SRV` | Publishes the hostname and port for a named service. |

### Query DNS records

```bash
# Query common DNS records from a specific DNS server.
dig @"$TARGET" "$DOMAIN" A
dig @"$TARGET" "$DOMAIN" AAAA
dig @"$TARGET" "$DOMAIN" NS
dig @"$TARGET" "$DOMAIN" MX
dig @"$TARGET" "$DOMAIN" TXT
dig @"$TARGET" "$DOMAIN" SOA

# Request a DNS response over TCP.
dig +tcp @"$TARGET" "$DOMAIN" SOA
```

The answer depends on the queried server and its configuration. A recursive resolver can return cached or recursively obtained answers; an authoritative server returns zone data for zones it serves. Record absence in one response does not prove that the name or service does not exist elsewhere.

### Zone transfer (AXFR)

A DNS zone transfer copies zone data from an authoritative server to another DNS server. AXFR normally uses TCP. An incorrectly restricted transfer may disclose hostnames and internal naming information. A failed transfer is common and does not indicate a DNS failure.

```bash
# Attempt AXFR only when the target DNS server and zone are in scope.
dig @"$TARGET" "$DOMAIN" AXFR
```

Nmap also provides `dns-zone-transfer`. Its NSE category is `intrusive`; review its documentation before using it. Do not perform unrestricted subdomain brute forcing against third-party DNS infrastructure.

## 9. HTTP, HTTPS, and web application enumeration

A web service exposes content and application functionality through HTTP. Traditional HTTP commonly uses TCP port 80 and HTTPS commonly uses TCP port 443. Alternative ports are possible. HTTP/3 maps HTTP semantics over QUIC; it commonly uses UDP port 443, so a TCP-only scan does not identify an HTTP/3 endpoint.

Web enumeration looks beyond the server banner. It can identify response headers, TLS certificates, virtual hosts, application technologies, metadata files, permitted HTTP methods, and discoverable paths. The aim is to map the exposed application surface without changing application data.

### Inspect the response and headers

```bash
# Request response headers.
curl -sS -D - -o /dev/null "$URL/"

# Request the page and show response headers with the body.
curl -i --max-time 10 "$URL/"

# Request commonly published metadata files.
curl -i --max-time 10 "$URL/robots.txt"
curl -i --max-time 10 "$URL/sitemap.xml"
curl -i --max-time 10 "$URL/.well-known/security.txt"

# Nmap HTTP enumeration scripts on known web ports.
sudo nmap -sV -p 80,443,8080 --script http-title,http-headers,http-methods,http-robots.txt "$TARGET"
```

An HTTP status code must be interpreted in context. A `401` response indicates that authentication is required for the requested resource; a `403` indicates that access is refused; a `404` may be returned for both missing and deliberately concealed resources. A redirect can lead to another hostname, which must be checked against the authorized scope before testing it.

### Virtual hosts and TLS

Multiple websites can share one IP address. The HTTP `Host` header and TLS Server Name Indication (SNI) may select the intended virtual host. Testing only the IP address can therefore return a default site rather than the application being assessed.

```bash
# Request a virtual host using its Host header.
curl -i --resolve "www.example.com:80:$TARGET" http://www.example.com/

# Inspect a TLS certificate and handshake using SNI.
openssl s_client -connect "$TARGET:443" -servername www.example.com -showcerts </dev/null

# Use Nmap to retrieve certificate information and enumerate TLS ciphers.
sudo nmap -p 443 --script ssl-cert,ssl-enum-ciphers "$TARGET"
```

Replace `www.example.com` with an authorized hostname. Certificate names and validity dates are useful evidence, but a certificate does not prove that a website is safe or that the hostname is in scope.

### Technology and content discovery

```bash
# Fingerprint common web technologies (when WhatWeb is installed).
whatweb "$URL"

# Discover paths with a limited wordlist and a controlled request rate.
ffuf -u "$URL/FUZZ" -w "$WORDLIST" -rate 10 -of json -o enum/ffuf.json
```

Content discovery sends many HTTP requests. Use a wordlist appropriate to the application, a low request rate, and the engagement's traffic limits. Record the status code, response size, redirect behavior, and relevant content; a `200` response does not automatically mean that a path contains sensitive information. Avoid testing write methods, uploading files, or submitting application forms unless explicitly permitted.

The Nmap `http-methods` script checks supported HTTP methods. Its optional `test-all` behavior can probe methods that may change server state, so do not enable that argument for routine enumeration.

## 10. SMB and NetBIOS enumeration (TCP/139, 445)

Server Message Block (SMB) is used for network file and printer sharing. Modern Windows systems commonly use direct-hosted SMB over TCP port 445. Older deployments may use SMB over NetBIOS Session Service on TCP port 139. NetBIOS name and datagram services commonly use UDP ports 137 and 138.

Samba is a software suite that implements SMB/CIFS services on Unix-like systems. SMB dialects, authentication, signing, encryption, and guest access depend on the client and server versions and configuration. SMBv1 is a legacy dialect and is not installed by default on Windows 11 or Windows Server 2019 and later; do not assume it is available simply because TCP/139 or TCP/445 is open.

### What to inspect

- Computer name, domain, workgroup, and operating-system information disclosed by the service.
- Supported SMB dialects and whether SMBv1 is enabled.
- SMB dialects, signing mode, and (where supported) encryption configuration.
- Available shares and whether they require authentication.
- Read/write permissions for each share, within the permitted test scope.

### Commands

```bash
# Identify SMB host information and supported protocol/security features.
sudo nmap -p 139,445 --script smb-os-discovery,smb-protocols,smb2-security-mode "$TARGET"

# Enumerate users only when the intrusive/authentication-related check is authorized.
sudo nmap -p 139,445 --script smb-enum-users "$TARGET"

# List shares without supplying credentials (anonymous/guest access may be denied).
smbclient -L "//$TARGET/" -N

# Connect to a share only if access is authorized and available.
smbclient "//$TARGET/share_name" -N
```

If credentials have been provided for the assessment, use the approved authentication method supported by the client. Do not place real passwords directly in commands or notes: shell history and process listings can expose them.

### Share enumeration and access checks

The Nmap script `smb-enum-shares` can enumerate shares and attempt anonymous connections. It is categorized as `intrusive`, so review it and obtain explicit permission before use.

An SMB share being listed does not mean its files are readable. Likewise, being able to list a directory does not establish write access. Verify permissions at the level approved for the test; do not create or alter files just to test write access unless that action is explicitly allowed.

SMB signing and SMB encryption are different controls. Signing helps protect message integrity and reduce relay/tampering risks; encryption protects SMB data confidentiality in transit. Their availability and defaults vary by Windows release, edition, direction (client outbound vs. server inbound), SMB dialect, and policy. Microsoft's current documentation gives examples: Windows 11 24H2 Enterprise, Pro, and Education require both inbound and outbound signing; Windows Server 2025 requires outbound signing by default; Windows 11 24H2 Home does not require either by default. SMB encryption is supported by SMB 3.0 and later, but unlike signing it is not universally required by default. Verify the actual endpoint policy and negotiated dialect before reporting a missing feature as a vulnerability.

## 11. SNMP enumeration (UDP/161)

Simple Network Management Protocol (SNMP) is used to monitor and manage network devices, servers, and other systems. SNMP queries normally use UDP port 161; traps and notifications are commonly sent to UDP port 162.

SNMP data is organized into Management Information Base (MIB) objects identified by Object Identifiers (OIDs). Depending on access permissions, enumeration may reveal device descriptions, interface details, routing information, running processes, and installed software.

### SNMP versions

| Version | Security model |
| --- | --- |
| SNMPv1 | Community-based access with limited security. |
| SNMPv2c | Adds protocol improvements but still uses community-based access; community strings are not encrypted. |
| SNMPv3 | Supports security levels including authentication and privacy (encryption), depending on the configured user and algorithms. |

Do not assume that `public` or `private` is a valid community string. Use only a community string or SNMPv3 account supplied for the assessment. Do not run community-string guessing as part of basic enumeration.

### Useful OID areas

| OID | Information |
| --- | --- |
| `1.3.6.1.2.1.1` | System description, object identifier, uptime, contact, name, and location. |
| `1.3.6.1.2.1.2` | Network interface information. |
| `1.3.6.1.2.1.4` | IP-related MIB-II information. |
| `1.3.6.1.2.1.25.4.2.1.2` | Running process names in the Host Resources MIB, when exposed. |
| `1.3.6.1.2.1.25.6.3.1.2` | Installed software descriptions in the Host Resources MIB, when exposed. |

### Commands

```bash
# Query basic system information using an authorized SNMPv2c community.
snmpwalk -v2c -c "$COMMUNITY" "$TARGET" 1.3.6.1.2.1.1

# Query network interfaces.
snmpwalk -v2c -c "$COMMUNITY" "$TARGET" 1.3.6.1.2.1.2

# Query running process names, if permitted by the device's access policy.
snmpwalk -v2c -c "$COMMUNITY" "$TARGET" 1.3.6.1.2.1.25.4.2.1.2
```

SNMP output depends on the device's MIB implementation and access-control view. A timeout may indicate filtering, an incorrect version/community, access controls, or an unavailable service; it is not proof that SNMP is disabled.

## 12. LDAP and Active Directory discovery

Lightweight Directory Access Protocol (LDAP) provides access to directory information. LDAP commonly uses TCP port 389; LDAP over TLS (LDAPS) commonly uses TCP port 636. Active Directory environments may also expose Global Catalog services on TCP ports 3268 and 3269.

A directory can store naming contexts, users, groups, computers, organizational units, and policy-related objects. The information available to an unauthenticated client depends on server configuration. Many environments restrict directory searches to authenticated users.

### RootDSE discovery

RootDSE is a special directory entry that describes information about the directory server. It is not part of a normal naming context. Attributes can include naming contexts and supported LDAP features.

```bash
# Query the LDAP RootDSE without credentials.
ldapsearch -x -H "ldap://$TARGET" -s base -b "" namingContexts defaultNamingContext rootDomainNamingContext supportedLDAPVersion

# Request RootDSE information with Nmap.
sudo nmap -p 389 --script ldap-rootdse "$TARGET"
```

An anonymous query may be rejected or return only limited attributes. Do not interpret that as evidence that the directory contains no users or groups.

### Authenticated directory searches

When valid credentials and permission are provided, an LDAP search can query a specific base distinguished name (Base DN). Obtain the correct Base DN from the administrator or from authorized RootDSE information.

```bash
# Example syntax: replace the Base DN and account with approved values.
ldapsearch -x -H "ldap://$TARGET" -D 'user@example.com' -W -b 'DC=example,DC=com' '(objectClass=computer)' dNSHostName operatingSystem
```

`-W` prompts for the password instead of placing it directly in the command. Use TLS or StartTLS where required by the environment and follow the assessment's credential-handling rules. Directory searches should be limited to the objects and attributes in scope.

## 13. RPC and NFS enumeration

Remote Procedure Call (RPC) services let clients discover and call procedures provided by remote systems. On many Unix-like systems, RPCbind/portmapper listens on TCP or UDP port 111 and can disclose registered RPC programs and their ports.

Network File System (NFS) provides remote filesystem access. NFS commonly uses TCP/UDP port 2049, while older or related RPC services may use additional dynamically assigned ports. NFSv4 can operate without the same separate mount service arrangement used by older NFS deployments.

### RPC discovery

```bash
# List RPC programs registered with the target's rpcbind service.
rpcinfo -p "$TARGET"

# Ask Nmap to identify RPC services.
sudo nmap -sV -p 111 --script rpcinfo "$TARGET"
```

The output is a view of services registered with the queried RPC endpoint. A filtered or unavailable portmapper does not prove that the host has no RPC-based services.

### NFS export discovery

```bash
# List exports when the server permits the request.
showmount -e "$TARGET"

# Ask Nmap to enumerate NFS exports.
sudo nmap -sV -p 111,2049 --script nfs-showmount "$TARGET"
```

An export listing shows which paths the server advertises and the client restrictions it reports. It does not prove that every listed path can be mounted or read from the current host. Do not mount, modify, or copy data unless that activity is explicitly authorized.

## 14. Database service enumeration

Database ports should normally be reachable only from approved application servers or administration networks. An exposed database service is worth investigating, but exposure alone does not establish that authentication is weak or that data is accessible.

### MySQL / MariaDB (TCP/3306)

MySQL commonly listens on TCP port 3306. MariaDB uses the MySQL protocol for many client interactions, so the service may be identified under either product name.

```bash
# Identify the service and query its protocol greeting.
sudo nmap -sV -p 3306 --script mysql-info "$TARGET"

# Connect using an approved account; the client prompts for the password.
mysql --host="$TARGET" --user="$DB_USER" --password
```

The Nmap `mysql-info` script can disclose protocol version and server capability information. It does not authenticate as a database user or prove that application data is readable. Keep TLS enabled according to the server's policy; do not disable certificate checks or encryption merely to make a connection succeed.

### PostgreSQL (TCP/5432)

PostgreSQL commonly listens on TCP port 5432. Access depends on server-side authentication and host-based access rules.

```bash
# Identify the service version.
sudo nmap -sV -p 5432 "$TARGET"

# Connect using an approved database and account; -W prompts for a password.
psql -h "$TARGET" -U "$DB_USER" -d database_name -W
```

A failed login can result from authentication policy, network access rules, TLS requirements, or invalid credentials. Do not try credential lists as a substitute for confirming the approved account details.

### Redis (TCP/6379)

Redis is an in-memory data store that commonly listens on TCP port 6379. Its exposure and authentication configuration are important because some deployments permit powerful commands to unauthenticated or low-privilege clients.

```bash
# Query basic service information using the Nmap script.
sudo nmap -p 6379 --script redis-info "$TARGET"

# Send a read-only PING command.
redis-cli -h "$TARGET" PING
```

`PONG` confirms that the endpoint accepted the command. `NOAUTH` indicates that authentication is required. Do not issue write, configuration, module-loading, or data-deletion commands during read-only enumeration.

## 15. RDP and WinRM enumeration

Remote Desktop Protocol (RDP) provides remote desktop access and commonly listens on TCP port 3389. Network Level Authentication (NLA) uses CredSSP before a full desktop session is established. WinRM provides Windows remote management over HTTP (commonly TCP/5985) or HTTPS (commonly TCP/5986).

### RDP

```bash
# Identify RDP and collect NTLM host/domain metadata where disclosed.
sudo nmap -sV -p 3389 --script rdp-ntlm-info,rdp-enum-encryption "$TARGET"
```

The `rdp-ntlm-info` script can retrieve host, domain, and OS build information from services that disclose it during CredSSP/NTLM negotiation. Results may be absent when the server does not expose those fields or does not use the relevant authentication flow. Do not treat the reported build string as a complete patch assessment.

### WinRM

```bash
# Identify the WinRM HTTP/HTTPS listeners.
sudo nmap -sV -p 5985,5986 "$TARGET"

# Inspect the HTTP listener without sending credentials.
curl -i --max-time 5 "http://$TARGET:5985/wsman"
```

A `401` or another authentication-related response can indicate that the endpoint is reachable and requires credentials. Do not submit passwords or remote commands unless authenticated testing is explicitly in scope.

## 16. Additional services and common ports

The ports below are common defaults, not guarantees. A service can use a non-standard port, and a familiar port can host a different application. Confirm the protocol with service detection and application responses.

| Port | Service | What to enumerate |
| --- | --- | --- |
| `21/tcp` | FTP | Banner, anonymous access, directories, permissions, TLS support. |
| `22/tcp` | SSH / SFTP | Banner, host keys, algorithms, authentication methods. |
| `23/tcp` | Telnet | Banner and cleartext remote-login exposure. Avoid sending credentials. |
| `25/tcp` | SMTP | Greeting, ESMTP extensions, STARTTLS, permitted recipient behavior. |
| `53/tcp,udp` | DNS | A/AAAA/NS/MX/TXT/SOA records, recursion policy, authorized AXFR checks. |
| `69/udp` | TFTP | Read/write exposure and accessible boot/configuration files; test only with explicit permission. |
| `80/tcp` | HTTP | Headers, redirects, virtual hosts, application paths, metadata. |
| `110/tcp` | POP3 | Greeting, STARTTLS support, authentication policy. |
| `111/tcp,udp` | RPCbind | Registered RPC programs and associated ports. |
| `123/udp` | NTP | Version and time-service configuration. |
| `135/tcp` | MS RPC Endpoint Mapper | RPC endpoint information on Windows systems. |
| `137-138/udp` | NetBIOS name/datagram | NetBIOS names and datagram services where enabled. |
| `139/tcp` | SMB over NetBIOS | Legacy SMB session service. |
| `143/tcp` | IMAP | Greeting, capabilities, STARTTLS support. |
| `161/udp` | SNMP | System, interface, and device information permitted by the MIB view. |
| `162/udp` | SNMP traps | Trap receiver exposure and configuration, where in scope. |
| `389/tcp` | LDAP | RootDSE and approved directory queries. |
| `443/tcp` | HTTPS | TLS certificate, protocol configuration, headers, application surface. |
| `443/udp` | HTTP/3 over QUIC (common default) | UDP-based web transport; confirm the advertised endpoint and negotiated protocol. |
| `445/tcp` | SMB | Dialects, signing, shares, domain and host metadata. |
| `465/tcp` | SMTP submission over implicit TLS | TLS handshake and SMTP capabilities. |
| `587/tcp` | SMTP submission | EHLO extensions and STARTTLS. |
| `636/tcp` | LDAPS | TLS certificate and LDAP service behavior. |
| `993/tcp` | IMAPS | TLS certificate and IMAP capabilities. |
| `995/tcp` | POP3S | TLS certificate and POP3 capabilities. |
| `1433/tcp` | Microsoft SQL Server | Version and approved database connection checks. |
| `1521/tcp` | Oracle Database | Listener and service metadata. |
| `2049/tcp,udp` | NFS | RPC/NFS versions and export information. |
| `3268/tcp` | Active Directory Global Catalog | Directory discovery, subject to access controls. |
| `3269/tcp` | Global Catalog over TLS | TLS and directory service metadata. |
| `3306/tcp` | MySQL / MariaDB | Protocol greeting, version, approved database connection. |
| `3389/tcp` | RDP | NLA, encryption settings, host/domain metadata. |
| `5432/tcp` | PostgreSQL | Version and approved database connection. |
| `5900/tcp` | VNC | Service version and authentication/security configuration. |
| `5985/tcp` | WinRM over HTTP | Listener and authentication requirement. |
| `5986/tcp` | WinRM over HTTPS | TLS certificate and authentication requirement. |
| `6379/tcp` | Redis | Authentication requirement and read-only INFO/PING checks. |
| `8080/tcp` | Alternate HTTP | Headers, title, virtual hosts, and application paths. |
| `8443/tcp` | Alternate HTTPS | TLS certificate and web application surface. |
| `27017/tcp` | MongoDB | Service version and authentication/configuration, using approved read-only checks. |

For services not covered above, first identify the protocol with `nmap -sV`, then consult the official vendor manual or protocol specification before selecting a tool or sending application-specific requests.

## 17. Evidence, validation, and reporting

Enumeration produces observations, not automatic vulnerability conclusions. Preserve the evidence that supports each finding and distinguish confirmed facts from hypotheses.

| Evidence field | Example of what to record |
| --- | --- |
| Target | IP address, hostname, port, and transport protocol. |
| Observation point | Scanner address, interface, VPN, or lab segment. |
| Tool details | Tool name/version and relevant script or module. |
| Request | Command, options, script arguments, and timestamp. |
| Response | Banner, protocol fields, status code, or saved output. |
| Interpretation | What the response demonstrates and what it does not demonstrate. |
| Limitations | Filtering, authentication, version ambiguity, rate limits, or incomplete output. |
| Follow-up | A safe validation step, owner question, or supporting source. |

### Practical workflow

1. Confirm the scope, permitted tests, and source network location.
2. Review host-discovery and port-scan results; select only relevant open services.
3. Identify service and version information with targeted probes.
4. Read the documentation for each selected NSE script or auxiliary module before execution.
5. Enumerate one service at a time and preserve raw output.
6. Validate important observations with a second method or a trusted configuration source.
7. Record limitations and separate confirmed exposure from potential security impact.
8. Stop before exploitation, password guessing, data modification, or denial-of-service testing unless separately authorized.

### Final notes

- A banner is evidence of what the service reported, not proof of the installed package's patch level.
- An open port is not a vulnerability by itself.
- A failed query may be caused by filtering, authentication, protocol mismatch, or service policy.
- An advertised share, directory, mailbox, or database does not prove that its contents are accessible.
- Use timestamps and raw output so that another tester can reproduce and review the observation.

## 18. Technical references

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Official reference for Nmap options, scan behavior, and usage.
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html) — How `-sV` probes and identifies services.
- [Nmap NSE Manual](https://nmap.org/book/man-nse.html) — NSE script selection, categories, and execution options.
- [Nmap NSE Usage and Script Categories](https://nmap.org/book/nse-usage.html) — Script categories, selection expressions, and operational considerations.
- [Nmap NSEDoc](https://nmap.org/nsedoc/) — Current documentation for individual Nmap scripts, including arguments and categories.
- [Nmap `ftp-anon`](https://nmap.org/nsedoc/scripts/ftp-anon.html) — Anonymous FTP access check.
- [Nmap `ssh2-enum-algos`](https://nmap.org/nsedoc/scripts/ssh2-enum-algos.html) and [Nmap `ssh-auth-methods`](https://nmap.org/nsedoc/scripts/ssh-auth-methods.html) — SSH algorithms and authentication-method enumeration, including the latter script's intrusive classification.
- [Nmap `dns-zone-transfer`](https://nmap.org/nsedoc/scripts/dns-zone-transfer.html) — AXFR enumeration and its intrusive classification.
- [Nmap `http-methods`](https://nmap.org/nsedoc/scripts/http-methods.html) — HTTP method discovery and script arguments that can make testing unsafe.
- [Nmap `smb-protocols`](https://nmap.org/nsedoc/scripts/smb-protocols.html), [`smb2-security-mode`](https://nmap.org/nsedoc/scripts/smb2-security-mode.html), and [`smb-enum-shares`](https://nmap.org/nsedoc/scripts/smb-enum-shares.html) — SMB dialects, signing configuration, and share enumeration.
- [Nmap `ldap-rootdse`](https://nmap.org/nsedoc/scripts/ldap-rootdse.html), [`mysql-info`](https://nmap.org/nsedoc/scripts/mysql-info.html), [`redis-info`](https://nmap.org/nsedoc/scripts/redis-info.html), and [`rdp-ntlm-info`](https://nmap.org/nsedoc/scripts/rdp-ntlm-info.html) — Protocol-specific discovery scripts.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — Web application information gathering and testing methodology.
- [RFC 959 - File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959) — FTP control connection and protocol behavior.
- [RFC 4253 - SSH Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — SSH identification and transport negotiation.
- [RFC 5321 - Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — SMTP commands, responses, and mailbox verification behavior.
- [RFC 8314 - TLS for Email Submission and Access](https://www.rfc-editor.org/rfc/rfc8314) — Implicit TLS for SMTP submission on port 465 and STARTTLS on port 587.
- [RFC 9114 - HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — HTTP semantics mapped over the QUIC transport protocol.
- [RFC 1035 - Domain Names](https://www.rfc-editor.org/rfc/rfc1035) — DNS message format and protocol behavior.
- [RFC 3414 - User-based Security Model (USM) for SNMPv3](https://www.rfc-editor.org/rfc/rfc3414) — SNMPv3 authentication and privacy model.
- [Net-SNMP `snmpwalk` Manual](https://www.net-snmp.org/docs/man/snmpwalk.html) — Command-line options for querying SNMP objects.
- [Samba `smbclient` Manual](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) — SMB share listing and client operations.
- [Microsoft SMB Feature Descriptions](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-feature-descriptions) — SMB dialect capabilities, signing, and encryption.
- [Microsoft SMB Security Hardening](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening) — SMB security configuration and signing guidance.
- [Microsoft RootDSE Documentation](https://learn.microsoft.com/en-us/windows/win32/adschema/rootdse) — RootDSE purpose and directory-server attributes.
- [MySQL 8.4 Connection Options](https://dev.mysql.com/doc/refman/8.4/en/connection-options.html) — MySQL client connection and TLS options.
- [PostgreSQL `psql` Reference](https://www.postgresql.org/docs/current/app-psql.html) — PostgreSQL interactive client options.
- [Redis CLI Documentation](https://redis.io/docs/latest/develop/tools/cli/) — Redis command-line client behavior and examples.
- [ffuf](https://github.com/ffuf/ffuf) and [WhatWeb](https://github.com/urbanadventurer/WhatWeb) — Project documentation for web content discovery and technology fingerprinting.
- [IANA Service Name and Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — Registered service and transport-port assignments.
- [Metasploit FTP Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/ftp/ftp_version.rb) — Official source for the FTP banner scanner module.
- [Metasploit SMB Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smb/smb_version.md) — Module documentation and example usage.
- [Metasploit SSH Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/ssh/ssh_version.rb) — Official source for SSH service/version detection.
- [Metasploit Documentation: Running Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html) — Module search, `info`, `show options`, and auxiliary module execution.
- [Metasploit Documentation: Importing Data](https://docs.rapid7.com/metasploit/importing-data/) — Supported report formats, including Nmap XML.
- [Metasploit Framework database command dispatcher](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/db.rb) — Framework database commands, including `db_import`, `hosts`, `services`, and `db_nmap`.
- [Metasploit Documentation: Pivoting in Metasploit](https://docs.metasploit.com/docs/using-metasploit/intermediate/pivoting-in-metasploit.html) — AutoRoute, route management, SOCKS proxy, and external-tool routing.
- [Metasploit TCP Port Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/portscan/tcp.md) — Full TCP connect scan behavior and options.
- [Metasploit UDP Sweep](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/discovery/udp_sweep.md) — UDP discovery probes for common services; not a full UDP port-range scan.
- [Metasploit SYN Port Scanner source](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/portscan/syn.rb) — Raw SYN packet scanning implementation.
- [Metasploit SMB Share Enumeration](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smb/smb_enumshares.md) — Share discovery and access information.
- [Metasploit SSH Version Scanner documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/ssh/ssh_version.md) — SSH version and algorithm checks.
- [Metasploit SMTP Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smtp/smtp_version.md) — SMTP banner retrieval.
- [Metasploit HTTP Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/http/http_version.md) — HTTP server version identification.
- [Metasploit MySQL Enumeration Guide](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Metasploit-Guide-MySQL.md) — Current module families and MySQL version enumeration.
- [Metasploit FTP Login Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/ftp/ftp_login.rb) — FTP authentication checks; review lockout and logging side effects.
- [Metasploit SSH Login Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/ssh/ssh_login.md) — SSH authentication testing and supported credential inputs.
- [Metasploit SMB Login Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smb/smb_login.md) — SMB authentication testing and credential reporting.
- [Metasploit MySQL Login Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/mysql/mysql_login.md) — MySQL authentication testing.
- [Nmap `smb-enum-users`](https://nmap.org/nsedoc/scripts/smb-enum-users.html) — SMB account enumeration; categorized as `auth,intrusive`.
- [Microsoft: Detect, enable, and disable SMBv1, SMBv2, and SMBv3](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3) — Current SMBv1 installation defaults and compatibility guidance.
- [RFC 9846 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846.html) — Current TLS 1.3 specification; published July 2026 and obsoletes RFC 8446.
- [RFC 5936 — DNS Zone Transfer Protocol (AXFR)](https://www.rfc-editor.org/rfc/rfc5936.html) — AXFR behavior and access-control recommendations.
- [RFC 4511 — Lightweight Directory Access Protocol (LDAP): The Protocol](https://www.rfc-editor.org/rfc/rfc4511.html) — LDAPv3 operations and message protocol.
- [RFC 5531 — ONC Remote Procedure Call Protocol](https://www.rfc-editor.org/rfc/rfc5531.html) — ONC RPC protocol specification.
- [RFC 8881 — NFS Version 4 Minor Version 1 Protocol](https://www.rfc-editor.org/rfc/rfc8881.html) — NFSv4.1 protocol specification.
- [Microsoft Remote Desktop Protocol: Basic Connectivity and Graphics Remoting](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/) — Current MS-RDPBCGR protocol specification.
- [Microsoft: About Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/about-windows-remote-management) — WinRM and WS-Management overview.
- [OWASP WSTG: Fingerprint Web Server](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server/) — Current web-server fingerprinting objective and methods.
