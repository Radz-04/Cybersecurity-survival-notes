# DNS (Domain Name System)

The **Domain Name System (DNS)** is a distributed naming system that translates human-readable domain names into information used by networked devices.

The most common use of DNS is resolving domain names to IP addresses. For example, instead of remembering an IP address, a user can access a website by entering a domain name such as `example.com`.

However, DNS is not limited to website resolution. It also provides information about mail servers, name servers, domain aliases, and other services.

DNS is a fundamental part of network communication because applications commonly rely on it to locate remote services.

## Domain Names and DNS Hierarchy

DNS uses a hierarchical and distributed namespace organized as a tree.

A domain name is made up of different labels separated by dots (`.`). Each label represents a level within the DNS hierarchy.

Consider the following domain name:

`admin.tryhackme.com `

Its components are:

| Component | Value | Description |
| --- | --- | --- |
| Subdomain | `admin` | Identifies a subdivision of the domain. |
| Second-Level Domain (SLD) | `tryhackme` | The registered domain name directly below the TLD. |
| Top-Level Domain (TLD) | `com` | The highest-level domain in this example. |

The DNS hierarchy also includes the **root domain**, represented by a dot (`.`), which is at the top of the namespace.

A fully qualified domain name (FQDN) identifies a complete name within the DNS hierarchy.

For example:

`admin.tryhackme.com.`

The final dot represents the DNS root. It is commonly omitted when users write domain names.

### Root Domain

The **root domain** is the highest level of the DNS hierarchy.

It is represented by a single dot (`.`) and is managed through the root DNS infrastructure.

Root name servers provide information about the authoritative name servers responsible for Top-Level Domains (TLDs).

They do not normally provide the final IP address of the requested website.

### Top-Level Domain (TLD)

A **Top-Level Domain (TLD)** is the rightmost label of a domain name, located directly below the root.

For example, in `google.com`, `.com` is the TLD.

TLDs are commonly divided into the following categories:

#### Generic Top-Level Domains (gTLDs)

Generic Top-Level Domains are not associated with a specific country.

Examples include:

- `.com` — Originally intended for commercial organizations.
- `.org` — Originally intended for organizations.
- `.net` — Originally intended for network-related entities.
- `.info` — Information-related websites.
- `.edu` — Educational institutions, subject to registration requirements.

There are also many newer generic TLDs, such as `.app`, `.online`, and `.shop`.

#### Country Code Top-Level Domains (ccTLDs)

Country Code Top-Level Domains are associated with specific countries or territories.

Examples include:

- `.it` — Italy.
- `.uk` — United Kingdom.
- `.us` — United States.
- `.de` — Germany.
- `.fr` — France.

Some ccTLDs have registration restrictions, while others are available under different policies.

### Second-Level Domain (SLD)

A **Second-Level Domain (SLD)** is the label directly to the left of the TLD.

For example, in `google.com`:

- `google` is the Second-Level Domain.
- `.com` is the Top-Level Domain.

Second-Level Domains are commonly registered through domain registrars.

The organization or individual registering a domain can manage its DNS records and create additional subdomains.

### Subdomains

A **subdomain** is a domain located below another domain in the DNS hierarchy.

It appears to the left of the parent domain and is separated by a dot.

For example, in:

`admin.tryhackme.com`

- `admin` is the subdomain.
- `tryhackme` is the Second-Level Domain.
- `.com` is the TLD.

Other examples include:

- `www.example.com`
- `mail.example.com`
- `blog.example.com`
- `shop.example.com`

Subdomains can be used to organize different services or sections of a website.

For example, an organization might use:

| Subdomain | Possible purpose |
| --- | --- |
| `www.example.com` | Main website |
| `mail.example.com` | Mail service |
| `vpn.example.com` | VPN service |
| `dev.example.com` | Development environment |

The label `admin` in `admin.tryhackme.com` is a separate DNS label. It does not automatically mean that the service is an administrative interface.

### Domain Name Rules

A domain name is composed of labels, and each label has a maximum length of 63 octets.

The complete DNS name has a maximum wire-format length of 255 octets.

For conventional hostnames, labels generally use:

- Letters (`a-z`).
- Numbers (`0-9`).
- Hyphens (`-`).

A conventional hostname label cannot start or end with a hyphen.

DNS comparisons are case-insensitive, meaning `EXAMPLE.COM` and `example.com` refer to the same DNS name.

Internationalized domain names can also contain characters outside the basic ASCII alphabet. These names are represented in DNS using an ASCII-compatible encoding called Punycode.

## DNS Components

DNS resolution involves different components that work together to find the requested information.

| Component | Description |
| --- | --- |
| DNS Client / Stub Resolver | Sends DNS queries on behalf of applications running on a device. |
| Recursive Resolver | Receives queries from clients and performs the resolution process on their behalf. |
| Root Name Server | Provides referrals to the name servers responsible for TLDs. |
| TLD Name Server | Provides information about the authoritative name servers for domains within its TLD. |
| Authoritative Name Server | Stores and provides the DNS records for the zones it manages. |

### DNS Client / Stub Resolver

A **stub resolver** is the component on a client device responsible for sending DNS queries to a configured DNS resolver.

For example, when a user opens a website, the operating system or application can request the IP address associated with the domain name.

The stub resolver sends the query to a recursive resolver, which attempts to obtain the requested information.

### Recursive Resolver

A **recursive resolver** receives DNS queries from clients and attempts to return the final answer.

It can:

- Check its local cache.
- Query other DNS servers when the requested information is not cached.
- Follow referrals through the DNS hierarchy.
- Return the final answer or an error to the client.

Public DNS resolvers are commonly provided by organizations such as Google and Cloudflare. Organizations can also operate their own recursive resolvers.

### Root Name Servers

Root name servers are responsible for the root zone of the DNS hierarchy.

When a recursive resolver needs information about a TLD and does not already have it cached, it can query a root name server.

The root server responds with a referral to the name servers responsible for that TLD.

There are 13 named root server identities, identified by letters from A to M. These identities are implemented through many instances distributed around the world.

### TLD Name Servers

TLD name servers provide information about domains registered under a specific Top-Level Domain.

For example, when resolving `example.com`, the recursive resolver can query a `.com` TLD name server.

The TLD server provides a referral to the authoritative name servers responsible for `example.com`.

### Authoritative Name Servers

An **authoritative name server** contains the original DNS information for the zones it manages.

It can provide records such as:

- A
- AAAA
- CNAME
- MX
- TXT
- NS

When a recursive resolver reaches the appropriate authoritative server, it can request the record associated with the domain name.

The authoritative server returns the information available in its zone.

## How DNS Resolution Works

DNS resolution is the process of finding the information associated with a domain name.

Consider a user who wants to access:

`www.example.com`

The following example describes a typical resolution process when the recursive resolver does not already have the required information cached.

1. **DNS Query:** The browser or operating system needs the IP address associated with `www.example.com`. The stub resolver sends a query to its configured recursive resolver.
2. **Cache Check:** The recursive resolver checks whether it already has a valid answer in its cache.
3. **Root Server Query:** If the required information is not available, the resolver queries a root name server. The root server provides a referral to the appropriate TLD name servers.
4. **TLD Server Query:** The resolver queries a TLD name server, such as one responsible for `.com`. The TLD server provides a referral to the authoritative name servers for `example.com`.
5. **Authoritative Server Query:** The resolver queries an authoritative name server for the requested record.
6. **DNS Response:** The authoritative server returns the requested information, such as an A record containing an IPv4 address.
7. **Caching:** The recursive resolver stores the response according to its TTL, when applicable, and returns the answer to the client.
8. **Connection:** The client can use the returned IP address to establish communication with the destination server.

The process can be represented as:

```text
Client / Stub Resolver
          |
          | Recursive Query
          v
   Recursive Resolver
          |
          | Iterative Query
          v
      Root Server
          |
          | Referral to .com
          v
      TLD Server
          |
          | Referral to example.com
          v
 Authoritative Server
          |
          | DNS Record
          v
   Recursive Resolver
          |
          | DNS Response
          v
Client / Stub Resolver
          |
          v
   Destination IP Address
```

**Important:** Root and TLD servers normally provide referrals to the next level of the hierarchy. The authoritative server provides the requested record when it manages the relevant zone.

## Recursive and Iterative Queries

DNS uses different query behaviors depending on the role of the client and server.

### Recursive Query

A **recursive query** requests a final answer from the DNS server.

The server receiving the query is expected to resolve the requested name or return an error if it cannot.

For example, a computer usually sends a recursive query to its configured DNS resolver.

### Iterative Query

An **iterative query** allows a DNS server to return the best information it currently has.

If the server does not have the requested record, it can return a referral to another DNS server that may provide the answer.

Recursive resolvers commonly use iterative queries when contacting root, TLD, and authoritative name servers.

## DNS Caching and TTL

DNS caching temporarily stores previously obtained DNS information to reduce resolution time and network traffic.

When a resolver receives a DNS response, it can store the resource records in its cache.

If another client requests the same information while the cached record is still valid, the resolver can return the cached answer without repeating the entire resolution process.

### Time To Live (TTL)

The **Time To Live (TTL)** specifies how long a DNS record can remain in a cache.

TTL values are expressed in seconds.

For example:

| TTL | Duration |
| --- | --- |
| 60 | 1 minute |
| 300 | 5 minutes |
| 3600 | 1 hour |
| 86400 | 24 hours |

If a record has a TTL of 3600 seconds, a resolver can cache it for up to one hour.

After the TTL expires, the cached record is no longer considered valid and the resolver must obtain updated information before using it again.

A shorter TTL can allow DNS changes to be reflected more quickly, while a longer TTL can reduce the number of DNS queries.

**Important:** DNS caching can occur in multiple places, including operating systems, browsers, recursive resolvers, and other DNS infrastructure.

## DNS Record Types

DNS is not only used to resolve domain names into IP addresses. It supports multiple resource record types, each providing different information.

A DNS resource record generally contains:

| Field | Description |
| --- | --- |
| Name | The domain name associated with the record. |
| Type | The type of DNS record. |
| TTL | The amount of time the record can be cached. |
| Class | The DNS record class, commonly `IN` for Internet. |
| RDATA | The information stored in the record. |

The following are some of the most common DNS record types.

### A Record

An **A record** maps a domain name to an IPv4 address.

For example:

```text
example.com.    IN    A    192.0.2.10
```

In this example, `example.com` resolves to the IPv4 address `192.0.2.10`.

A records are commonly used to direct users to web servers and other network services.

### AAAA Record

An **AAAA record** maps a domain name to an IPv6 address.

For example:

```text
example.com.    IN    AAAA    2001:db8::10
```

The main difference between A and AAAA records is the IP version they reference:

- A records contain IPv4 addresses.
- AAAA records contain IPv6 addresses.

### CNAME Record

A **Canonical Name (CNAME) record** creates an alias from one domain name to another canonical domain name.

For example:

```text
store.example.com.    IN    CNAME    shops.example.net.
```

In this example, `store.example.com` is an alias for `shops.example.net`.

When a resolver receives this CNAME record, it can perform another DNS lookup for the canonical name to obtain the requested address record.

Another common use is configuring `www.example.com` as an alias of `example.com`, depending on the DNS provider and domain configuration.

**Important:** A CNAME points to another domain name, not directly to an IP address. A CNAME also has restrictions: a name configured with a CNAME generally cannot have other ordinary data records at the same name.

### MX Record

A **Mail Exchange (MX) record** identifies the mail servers responsible for receiving email for a domain.

For example:

```text
example.com.    IN    MX    10 mail.example.com.
example.com.    IN    MX    20 backup.example.com.
```

MX records include a priority value.

The lower the numerical value, the higher the preference.

In this example:

- `mail.example.com` has priority `10` and is preferred.
- `backup.example.com` has priority `20` and is used as a lower-preference alternative.

If the preferred mail server is unavailable, the sending mail system can attempt delivery to another server according to the MX priorities and its delivery rules.

### TXT Record

A **Text (TXT) record** stores text associated with a domain name.

TXT records are commonly used for domain verification and email security configurations.

Examples include:

- **SPF:** Publishes information about which mail servers are authorized to send email for a domain.
- **DKIM:** Publishes public-key information used by receiving mail systems to verify DKIM signatures.
- **DMARC:** Publishes a domain's email authentication and reporting policy.
- **Domain verification:** Allows third-party services to verify control of a domain.

Example:

```text
example.com.    IN    TXT    "v=spf1 include:_spf.example.net -all"
```

This is an illustrative SPF record. The actual value must match the domain's email infrastructure.

TXT records can contain different kinds of text data and are not limited to email configuration.

### NS Record

A **Name Server (NS) record** identifies the authoritative name servers for a DNS zone.

For example:

```text
example.com.    IN    NS    ns1.example.net.
example.com.    IN    NS    ns2.example.net.
```

These records indicate which name servers are responsible for providing authoritative DNS information for the zone.

NS records are important for DNS delegation.

### SOA Record

A **Start of Authority (SOA) record** contains administrative information about a DNS zone.

It includes fields such as:

- Primary name server.
- Responsible party's email address, represented in DNS name format.
- Serial number.
- Refresh interval.
- Retry interval.
- Expire interval.
- Minimum TTL-related field.

The serial number is particularly important when zone information is transferred between primary and secondary authoritative servers.

### PTR Record

A **Pointer (PTR) record** is used for reverse DNS lookups.

While A and AAAA records map names to IP addresses, PTR records map IP addresses back to domain names.

For example, a reverse DNS query for an IPv4 address uses the `in-addr.arpa` namespace.

An IPv6 reverse lookup uses the `ip6.arpa` namespace.

PTR records are commonly used in network troubleshooting and email infrastructure checks.

### SRV Record

A **Service (SRV) record** specifies the hostname and port where a particular service is available.

It can include:

- Priority.
- Weight.
- Port.
- Target hostname.

SRV records allow clients to discover services without requiring a fixed server hostname or port to be hardcoded into the application.

### CAA Record

A **Certification Authority Authorization (CAA) record** specifies which Certificate Authorities (CAs) are authorized to issue TLS certificates for a domain.

It helps domain owners control which certificate authorities can issue certificates for their domain.

For example:

```text
example.com.    IN    CAA    0 issue "letsencrypt.org"
```

This illustrative record authorizes Let's Encrypt to issue certificates for the domain, subject to the CA's validation procedures.

## DNS Zones and Delegation

A **DNS zone** is an administratively managed portion of the DNS namespace.

A zone contains DNS records for the domain names it manages.

A domain and a DNS zone are related concepts, but they are not always identical.

A domain can contain multiple delegated subdomains, each managed as a separate zone.

### DNS Delegation

**Delegation** allows responsibility for a subdomain to be assigned to different authoritative name servers.

For example, an organization might manage:

`example.com`

and delegate:

`dev.example.com`

to a separate DNS administration team.

The parent zone contains delegation information pointing to the authoritative name servers responsible for the child zone.

This allows different teams or organizations to manage separate parts of the DNS namespace.

## DNS Ports and Transport Protocols

Traditional DNS uses port `53` for communication.

DNS queries and responses can be transported over both UDP and TCP.

| Transport | Port | Purpose |
| --- | --- | --- |
| UDP | 53 | Commonly used for standard DNS queries and responses. |
| TCP | 53 | Used when TCP transport is required, including certain larger responses and zone transfers. |
| TCP | 853 | Default port for DNS over TLS (DoT). |
| TCP/UDP | 443 | Commonly used by DNS over HTTPS (DoH), depending on the HTTP version and transport. |
| UDP | 853 | Default port for DNS over QUIC (DoQ). |

### DNS over UDP

UDP is commonly used for traditional DNS queries because it has low transport overhead.

A client sends a query to a DNS server, which returns a response.

If a UDP response is truncated or cannot be delivered in the required form, the client or resolver may retry using TCP.

### DNS over TCP

TCP is also an important part of DNS.

It is used for operations such as:

- DNS zone transfers.
- Responses that require TCP.
- Queries and responses where reliable stream transport is needed.

DNS over TCP is not obsolete and should not be automatically blocked.

## DNS Security

DNS is a critical network service, but traditional DNS traffic does not provide encryption or cryptographic authentication by itself.

This creates opportunities for attackers to monitor, manipulate, or abuse DNS communication.

### DNS Spoofing

**DNS spoofing** is an attack in which an attacker provides forged DNS information to redirect a client to an incorrect destination.

For example, a user may request the IP address associated with a legitimate website but receive an attacker-controlled address instead.

This can redirect the user to a malicious website designed to steal credentials or distribute malware.

### DNS Cache Poisoning

**DNS cache poisoning** occurs when false DNS information is inserted into a resolver's cache.

If successful, the resolver may return the forged information to clients until the affected cache entry expires or is removed.

This can redirect users to attacker-controlled systems without modifying the original authoritative DNS records.

### DNSSEC

**Domain Name System Security Extensions (DNSSEC)** adds cryptographic mechanisms to DNS to help verify the authenticity and integrity of DNS data.

DNSSEC uses digital signatures to allow validating resolvers to check whether DNS responses are authentic and have not been modified.

Some important DNSSEC record types include:

- **DNSKEY:** Publishes public keys used for DNSSEC validation.
- **RRSIG:** Contains a digital signature associated with a DNS record set.
- **DS:** Links a child zone to its parent zone in the DNSSEC chain of trust.
- **NSEC / NSEC3:** Provide authenticated information about the non-existence of DNS names or records.

DNSSEC helps protect against certain forms of DNS data manipulation.

However, DNSSEC does not encrypt DNS queries or hide the domain names being requested.

### DNS over TLS (DoT)

**DNS over TLS (DoT)** protects DNS communication by sending DNS messages through an encrypted TLS connection.

DoT uses TCP port `853` by default.

Its main purpose is to protect DNS queries and responses from being read or modified while travelling between the client and the recursive resolver.

### DNS over HTTPS (DoH)

**DNS over HTTPS (DoH)** sends DNS queries through HTTPS.

It allows DNS traffic to be transported through encrypted HTTPS connections, commonly using port `443`.

DoH provides confidentiality and integrity for DNS communication between the client and the DoH resolver.

Because it uses HTTPS, DoH traffic can be harder to distinguish from ordinary web traffic when inspecting network captures.

### DNS over QUIC (DoQ)

**DNS over QUIC (DoQ)** transports DNS messages using the QUIC protocol.

It provides encrypted DNS communication using QUIC, normally over UDP port `853`.

### DNSSEC vs. DoT vs. DoH

These technologies address different security requirements.

| Technology | Main purpose |
| --- | --- |
| DNSSEC | Verifies the authenticity and integrity of DNS data. |
| DoT | Encrypts DNS communication using TLS. |
| DoH | Encrypts DNS communication through HTTPS. |
| DoQ | Encrypts DNS communication through QUIC. |

DNSSEC protects DNS data, while DoT, DoH, and DoQ protect DNS communication in transit.

They can complement each other.

## DNS Troubleshooting and Enumeration

DNS troubleshooting is an important task in networking and cybersecurity.

Tools such as `dig` and `nslookup` allow administrators and security analysts to query DNS servers and inspect DNS records.

### Using dig

`dig` is a command-line utility used to query DNS servers and retrieve DNS information.

A basic query can be performed with:

```bash
dig example.com
```

This requests the default record type, which is A when no type is specified.

### Querying Specific Record Types

Different DNS record types can be queried by specifying the record type.

**A record:**

```bash
dig example.com A
```

**AAAA record:**

```bash
dig example.com AAAA
```

**MX records:**

```bash
dig example.com MX
```

**NS records:**

```bash
dig example.com NS
```

**TXT records:**

```bash
dig example.com TXT
```

**SOA record:**

```bash
dig example.com SOA
```

**CNAME record:**

```bash
dig www.example.com CNAME
```

### Querying a Specific DNS Resolver

A DNS query can be sent to a specific resolver by using the `@` symbol.

For example:

```bash
dig @1.1.1.1 example.com
```

This sends the query to the DNS resolver at `1.1.1.1`.

Another example:

```bash
dig @8.8.8.8 example.com
```

This sends the query to Google's public DNS resolver.

### Reverse DNS Lookup

A reverse DNS lookup can be performed using the `-x` option.

For example:

```bash
dig -x 192.0.2.10
```

This requests the PTR record associated with the IPv4 address.

### Tracing DNS Resolution

The `+trace` option can be used to follow the DNS resolution process through the hierarchy.

```bash
dig +trace example.com
```

This helps identify the referrals returned by root, TLD, and authoritative name servers.

It is useful for understanding DNS delegation and troubleshooting resolution problems.

### Using nslookup

`nslookup` is another command-line utility available on Linux and Windows.

Basic query:

```bash
nslookup example.com
```

Querying a specific DNS server:

```bash
nslookup example.com 1.1.1.1
```

Querying MX records:

```bash
nslookup -type=MX example.com
```

Querying NS records:

```bash
nslookup -type=NS example.com
```

### Useful DNS Commands

| Command | Purpose |
| --- | --- |
| `dig example.com` | Query the default DNS record. |
| `dig example.com A` | Retrieve IPv4 records. |
| `dig example.com AAAA` | Retrieve IPv6 records. |
| `dig example.com MX` | Retrieve mail server records. |
| `dig example.com NS` | Retrieve name server records. |
| `dig example.com TXT` | Retrieve TXT records. |
| `dig -x 192.0.2.10` | Perform a reverse DNS lookup. |
| `dig +trace example.com` | Trace DNS resolution through the hierarchy. |
| `nslookup example.com` | Perform a basic DNS lookup. |

### Analyzing DNS Traffic with Wireshark

Wireshark can be used to capture and analyze DNS traffic.

A useful display filter is:

```text
dns
```

To inspect traditional DNS traffic using port 53:

```text
udp.port == 53 || tcp.port == 53
```

When analyzing a DNS exchange, look for:

1. The queried domain name.
2. The requested record type.
3. The DNS server receiving the query.
4. The response code.
5. The returned DNS records.
6. The TTL values.

Common DNS response codes include:

| Response Code | Meaning |
| --- | --- |
| NOERROR | The query completed without a DNS error. |
| NXDOMAIN | The requested domain name does not exist. |
| SERVFAIL | The server failed to complete the query. |
| REFUSED | The server refused to process the query. |

**Important:** Encrypted DNS protocols such as DoT, DoH, and DoQ change how DNS traffic appears in a network capture. Without the appropriate decryption or endpoint visibility, the DNS query contents may not be directly readable.

## Practical Example: Investigating a Domain

When investigating a domain during a networking or cybersecurity exercise, several DNS queries can help identify its configuration.

For example:

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com SOA
dig +trace example.com
```

These commands can help identify:

- IPv4 and IPv6 addresses.
- Mail servers.
- Authoritative name servers.
- Published TXT information.
- DNS zone information.
- The delegation path used during resolution.

DNS enumeration can provide useful information during reconnaissance.

However, DNS records alone do not prove that a service is active, vulnerable, or accessible. Further validation is required.

