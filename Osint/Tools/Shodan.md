# Shodan

## Introduction

[Shodan](https://www.shodan.io/) is a search engine for Internet-connected devices and services.

Unlike traditional search engines, which primarily index web pages, Shodan collects information about network services accessible over the Internet.

It can provide information about:

- Web servers
- Routers and network devices
- IoT devices
- Mail servers
- Databases
- VPN services
- Industrial Control Systems (ICS)
- SSL/TLS certificates

Shodan is used in OSINT, penetration testing, threat intelligence, vulnerability management and attack surface management.

---

## How Shodan Works

Shodan uses automated scanners to communicate with Internet-facing services and collect information about them.

The collected information is stored as structured records called banners and indexed in a searchable database.

Depending on the service, Shodan can collect information about:

- IP addresses
- Open ports
- Network protocols
- Software products and versions
- Hostnames
- Organizations and network providers
- Geographic location
- SSL/TLS certificates
- Potential vulnerabilities

Shodan indexes individual network services rather than only individual devices. A single IP address can therefore be associated with multiple banners.

### Passive and Active Reconnaissance

Searching information already indexed by Shodan is generally considered passive reconnaissance from the analyst's perspective because the analyst does not directly communicate with the target.

However, Shodan itself uses active scanning to collect information.

Shodan also supports on-demand scanning, which generates network traffic towards the requested systems.

---

## Service Banners

A banner contains information describing a network service.

Banner contents depend on the protocol and the information returned by the service.

Web service banners may contain HTTP headers and information about the web server. Other protocols may expose software versions, supported features or configuration details.

### Banner Properties

| Property | Description |
|---|---|
| `ip_str` | IP address |
| `port` | Service port |
| `transport` | Transport protocol |
| `data` | Information collected from the service |
| `product` | Identified software product |
| `version` | Identified software version |
| `org` | Organization associated with the IP address |
| `hostnames` | Associated hostnames |
| `asn` | Autonomous System Number |
| `location` | Geographic information |
| `timestamp` | Time when the information was collected |

Not every property is available for every banner.

By default, ordinary keyword searches are performed against the `data` property. Search filters allow other properties to be queried.

---

## Search Syntax

Shodan filters follow this syntax:

```text
filter:value
```

There must be no space between the filter name and its value.

Values containing spaces must be enclosed in quotation marks.

Multiple filters separated by spaces narrow down the results using AND logic.

Comma-separated values allow multiple alternatives within the same filter.

Advanced Boolean queries using explicit AND/OR operators and parentheses with filters or phrases require a Corporate or Enterprise plan.

---

## Search Filters

### Network and Geographic Filters

| Filter | Description |
|---|---|
| `ip` | Search for a specific IP address |
| `net` | Search within an IP network range |
| `hostname` | Search by hostname |
| `port` | Filter by service port |
| `org` | Filter by organization |
| `isp` | Filter by Internet Service Provider |
| `asn` | Filter by Autonomous System Number |
| `country` | Filter by two-letter country code |
| `city` | Filter by city |
| `region` | Filter by region |

### Software and Service Filters

| Filter | Description |
|---|---|
| `product` | Filter by software product |
| `version` | Filter by software version |
| `os` | Filter by identified operating system |
| `device` | Filter by device type |
| `cpe` | Filter by Common Platform Enumeration |
| `shodan.module` | Filter by Shodan collection module |

A port number alone does not reliably identify a service. Services can also run on non-standard ports.

### HTTP Filters

| Filter | Description |
|---|---|
| `http.title` | Search page titles |
| `http.html` | Search HTML content |
| `http.status` | Filter by HTTP response status code |
| `http.component` | Search identified web technologies |
| `http.favicon.hash` | Search by favicon hash |
| `http.waf` | Search identified Web Application Firewalls |

### SSL/TLS Filters

| Filter | Description |
|---|---|
| `has_ssl` | Filter services containing SSL/TLS information |
| `ssl.version` | Filter by SSL/TLS protocol version |
| `ssl.cert.subject.cn` | Search certificate subject Common Names |
| `ssl.cert.issuer.cn` | Search certificate issuer Common Names |
| `ssl.cert.expired` | Identify certificates reported as expired |
| `ssl.cert.fingerprint` | Search certificate fingerprints |

### Vulnerability Filters

| Filter | Description |
|---|---|
| `has_vuln` | Filter services with vulnerability information |
| `vuln` | Search by vulnerability identifier |

The `vuln` filter is restricted to higher API plans.

The complete list of available filters is maintained in the
[official Filter Reference](https://www.shodan.io/search/filters).

---

## Host Information

Shodan allows users to retrieve information associated with an IP address.

Depending on the available data, a host page can display:

- Observed ports and services
- Service banners
- Hostnames
- Network information
- Geographic information
- Software products and versions
- SSL/TLS certificate information
- Associated vulnerabilities

The information represents services observed during previous scans and does not guarantee their current availability.

---

## Vulnerability Assessment

Shodan can associate vulnerability information with collected service banners.

### CVE

Common Vulnerabilities and Exposures (CVE) provides standardized identifiers for publicly known cybersecurity vulnerabilities.

A CVE identifier allows security professionals to reference a particular vulnerability consistently across security products, advisories and databases.

### CVSS

The Common Vulnerability Scoring System (CVSS) provides a standardized method for describing vulnerability characteristics and severity.

CVSS scores should be considered alongside exposure, exploitability and the importance of the affected asset.

### Verified and Unverified Vulnerabilities

Shodan distinguishes between two types of vulnerability findings:

- **Verified vulnerabilities:** vulnerabilities that Shodan has confirmed through its verification mechanisms.
- **Unverified vulnerabilities:** potential vulnerabilities inferred from collected service metadata.

Unverified findings may contain false positives.

For example, software may have received security patches without changing the externally advertised version.

A vulnerability listed by Shodan should not automatically be considered proof that a system can be compromised.

Additional verification is necessary.

---

## Command-Line Interface (CLI)

Shodan provides a command-line interface through its official Python package.

Python and pip must be available on the system.

### Installation

Inside an activated Python virtual environment, install the package using:

```bash
pip install -U shodan
```

Display the available commands:

```bash
shodan
```

Initialize the CLI using the API key available in your Shodan account:

```bash
shodan init YOUR_API_KEY
```

Never publish API keys in GitHub repositories, screenshots or shared configuration files.

### Main Commands

| Command | Description |
|---|---|
| `shodan info` | Display account information |
| `shodan myip` | Display the public IP address |
| `shodan host` | Retrieve information about an IP address |
| `shodan count` | Count matching search results |
| `shodan search` | Query the Shodan database |
| `shodan download` | Download search results |
| `shodan parse` | Extract information from downloaded data |
| `shodan stats` | Generate statistics |
| `shodan convert` | Convert downloaded data into other formats |

The available options for individual commands can be displayed using `--help`.

### Search Options

| Option | Description |
|---|---|
| `--fields` | Select the properties displayed |
| `--limit` | Limit the number of returned results |
| `--separator` | Define the separator between displayed properties |

### Downloading and Processing Data

The `download` command saves search results in a compressed JSON file.

The `parse` command extracts selected properties from downloaded data.

The `convert` command supports formats including CSV, XLSX and KML.

Keeping the original JSON file preserves collected information that may be lost during format conversion.

---

## Facets

Facets provide statistical information about matching search results.

While filters restrict the results of a query, facets summarize how those results are distributed across selected properties.

They can be used to analyze the distribution of:

- Countries
- Organizations
- Ports
- Software products

The `shodan stats` command provides access to facet analysis from the command line.

---

## Shodan API

Shodan provides REST APIs that allow applications to access its data programmatically.

The REST API base URL is:

```text
https://api.shodan.io
```

### Main REST API Endpoints

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/shodan/host/{ip}` | Retrieve host information |
| GET | `/shodan/host/search` | Search indexed services |
| GET | `/shodan/host/count` | Count matching results |
| GET | `/shodan/host/search/filters` | List available search filters |
| GET | `/shodan/host/search/facets` | List available facets |

API access and available features depend on the account and subscription plan.

### API Credits

Shodan distinguishes between:

- **Query credits:** used for retrieving search results.
- **Scan credits:** used for requesting on-demand scans.

One query credit provides access to up to 100 results.

With the CLI or API, filtered searches and requests beyond the first page can consume query credits.

One scan credit allows one IP address to be scanned.

The exact available credits depend on the account plan.

---

## Shodan Products

| Product | Description |
|---|---|
| [Search Engine](https://www.shodan.io/) | Search indexed Internet-facing services |
| [Shodan Monitor](https://monitor.shodan.io/) | Monitor the external exposure of assets |
| [Shodan Maps](https://maps.shodan.io/) | Geographic visualization of collected data |
| [Shodan Images](https://images.shodan.io/) | Browse collected service screenshots and images |
| [Shodan Trends](https://trends.shodan.io/) | Analyze historical changes in Internet exposure |
| [InternetDB](https://internetdb.shodan.io/) | Retrieve summarized network information associated with IP addresses |

---

## Shodan vs Google vs Nmap

| Feature | Shodan | Google | Nmap |
|---|---|---|---|
| Primary purpose | Discover indexed network services | Search web content | Network discovery and security auditing |
| Information source | Previously collected service data | Indexed web content | Network probes |
| Service identification | Supported | Not its primary purpose | Supported |
| Live network scanning | Optional on-demand scanning | No | Supported |

Shodan and Nmap are complementary tools.

Shodan provides information previously collected about Internet-facing services, while Nmap can communicate directly with authorized targets to investigate their current network exposure.

---

## Defensive Use Cases

Shodan can assist security teams with:

- Identifying exposed organizational assets.
- Maintaining an inventory of Internet-facing services.
- Detecting unexpected network services.
- Identifying potentially outdated software.
- Reviewing SSL/TLS certificate information.
- Investigating potential vulnerabilities.
- Monitoring changes in external exposure.
- Supporting vulnerability assessments.

Shodan findings should be compared with internal asset inventories and verified through authorized security assessments.

---

## Limitations

Shodan does not provide a complete or guaranteed real-time representation of the Internet.

According to the official documentation:

- The main search engine and standard IP lookups use a 30-day data window.
- Historical IP lookups can provide up to 90 days of data, subject to result limits.
- Shodan Trends provides long-term historical information.
- Shodan Monitor uses a separate 48-hour data window.

Other limitations include:

- Incomplete or outdated service information.
- Incorrect software identification.
- False-positive vulnerability associations.
- Approximate geographic information.
- Services that are inaccessible to Internet scanners.
- Account and subscription restrictions.

The absence of results does not prove that a system is secure.

---

## Defensive Countermeasures

Organizations can reduce unnecessary Internet exposure by:

- Disabling unnecessary services.
- Restricting access through firewalls.
- Applying security updates.
- Avoiding direct exposure of administrative interfaces.
- Using secure remote access solutions.
- Implementing strong authentication and MFA.
- Monitoring Internet-facing assets.
- Reviewing firewall and access control configurations.

The objective is to reduce actual attack surface, not simply to prevent systems from appearing in Shodan.

---

## References

- [Shodan Official Website](https://www.shodan.io/)
- [Shodan Help Center](https://help.shodan.io/)
- [Shodan Book](https://book.shodan.io/)
- [Search Query Syntax](https://book.shodan.io/getting-started/query-syntax/)
- [Filter Reference](https://www.shodan.io/search/filters)
- [Command-Line Interface](https://help.shodan.io/command-line-interface/0-installation)
- [Vulnerability Assessment](https://help.shodan.io/mastery/vulnerability-assessment)
- [Data Timeframes](https://help.shodan.io/mastery/data_timeline)
- [REST API Documentation](https://developer.shodan.io/api)
- [CVE Program](https://www.cve.org/)
- [FIRST - CVSS](https://www.first.org/cvss/)
- [Nmap Official Documentation](https://nmap.org/book/intro.html)
