# Google Dorking (Google Hacking)

Advanced search operators for Open Source Intelligence (OSINT),
passive reconnaissance, and information exposure assessment.

## 1. Introduction

Google Dorking, also known as Google Hacking, is a search
technique that uses advanced Google search operators to
retrieve specific information from indexed web content.

A Google Dork is a search query constructed using one or
more operators to narrow search results.

Google Dorking is commonly used during the information
gathering phase of penetration testing and OSINT investigations.

It can help identify:

- Publicly available documents.
- Indexed websites and subdomains.
- Application documentation.
- Publicly disclosed technologies.
- Historical or outdated content.
- Unintentionally exposed information.
- References to an organization's infrastructure.

Google Dorking is not a vulnerability scanner and does not
directly exploit a system.

## 2. How Google Search Works

Google Search operates through three main stages:

| Stage | Description |
|---|---|
| Crawling | Googlebot discovers and retrieves web resources. |
| Indexing | Google processes the collected content and may store information about it in its search index. |
| Serving search results | Google retrieves and ranks relevant results for a user's query. |

The search index does not contain every resource available
on the Internet.

A resource may exist without being indexed, and an indexed
result may refer to outdated or removed content.

## 3. Passive Reconnaissance

Google Dorking is generally considered passive reconnaissance
with respect to the target because the search query is sent
to Google's infrastructure.

However, opening a result or downloading a document may
generate a request to the target website.

| Technique | Type |
|---|---|
| Searching Google's index | Passive reconnaissance with respect to the target |
| Visiting a discovered URL | Direct interaction with the target |
| Performing a port scan | Active reconnaissance |
| Reviewing an archived page | Passive with respect to the original target |

Passive reconnaissance does not necessarily mean anonymous
activity.

## 4. Search Operators

Search operators modify or restrict search results.

They are entered directly into the Google search bar.
Do not insert spaces between an operator's colon and its value.

### Officially documented operators

| Operator | Description | Example |
|---|---|---|
| `site:` | Restricts results to a domain, URL, or URL prefix. | `site:example.com` |
| `filetype:` | Filters results by file format. | `filetype:pdf` |
| `" "` | Searches for an exact phrase. | `"network security"` |
| `-` | Excludes a term or phrase. | `Linux -Ubuntu` |
| `OR` | Searches for alternative terms. | `Linux OR Debian` |
| `before:` | Filters results by an earlier date. | `before:2025-01-01` |
| `after:` | Filters results by a later date. | `after:2025-01-01` |

### Additional operators

The following operators are described in the OWASP Web
Security Testing Guide. Their behavior and availability
should be checked against the current search engine.

| Operator | Description | Example |
|---|---|---|
| `intitle:` | Searches for a term in the page title. | `intitle:"documentation"` |
| `inurl:` | Searches for a term in the URL. | `inurl:docs` |
| `intext:` | Searches for a term in the page content. | `intext:"network security"` |

## 5. Practical Examples

The domain example.com is used as a documentation
placeholder. These examples demonstrate search syntax
rather than actual assessment findings.

### Searching within a specific domain

```text
site:example.com
```

Restricts results to indexed resources associated with
the specified domain.

### Finding PDF documents

```text
site:example.com filetype:pdf
```

Searches for indexed PDF documents within the domain.

### Finding specific documents

```text
site:example.com filetype:pdf "security policy"
```

Combines domain restriction, file format, and an exact
phrase.

### Excluding irrelevant results

```text
site:example.com -careers
```

Excludes results containing the specified term.

### Searching for non-www results

```text
site:example.com -site:www.example.com
```

May reveal indexed pages associated with other hostnames.

This is not a complete subdomain enumeration technique.

### Searching within a URL

```text
site:example.com inurl:docs
```

Looks for indexed URLs containing the specified term.

### Filtering by date

```text
site:example.com "security" after:2025-01-01
```

Restricts the search using Google's date information.

The date filter does not guarantee that the document
was originally published on that date.

### Searching within a date range

```text
site:example.com after:2025-01-01 before:2026-01-01
```

Combines two date filters to narrow the results.

## 6. Public Documentation Examples

The following queries can be used to practise searching
public cybersecurity documentation.

```text
site:nist.gov filetype:pdf "zero trust"
```

```text
site:owasp.org "information gathering"
```

```text
site:developers.google.com "robots.txt"
```

These examples illustrate how search operators can support
technical research and the collection of public references.

## 7. Information Disclosure

Information disclosure occurs when data is made accessible
to individuals who should not have access to it.

Search engines may index resources that were unintentionally
published or inadequately protected.

An authorized security assessment may examine whether
the organization has exposed:

- Confidential documentation.
- Internal application information.
- Infrastructure details.
- Outdated resources.
- Sensitive configuration information.
- Credentials or other secrets.

An indexed resource is not automatically a vulnerability.

The sensitivity of the information, current accessibility,
authorization requirements, and business impact must be
evaluated before classifying a finding.

## 8. robots.txt and noindex

### robots.txt

The robots.txt file provides crawling instructions to
compatible search engine crawlers.

It is not an authentication or access-control mechanism.

A URL excluded from crawling can still appear in search
results if Google discovers references to it elsewhere.

### noindex

The noindex directive tells compatible search engines
not to include a resource in their search results.

For HTML resources, it can be implemented with a meta tag:

```html
<meta name="robots" content="noindex">
```

It can also be implemented through an HTTP response header:

```http
X-Robots-Tag: noindex
```

The crawler must be able to retrieve the directive.

Neither robots.txt nor noindex prevents unauthorized
users from directly accessing a resource.

Confidential resources require proper access controls.

## 9. Limitations

Google Dorking has several limitations:

- Search engines do not index every existing resource.
- Results can contain outdated information.
- Search results may vary over time.
- Search operators may change or become unsupported.
- The site: operator does not provide a complete asset inventory.
- Absence of results does not prove that a resource is secure.
- Search results must be independently evaluated.

The cache: operator is no longer supported by Google.
The related: operator has also been discontinued.

## 10. Defensive Countermeasures

Organizations can reduce unintended information exposure by:

- Enforcing authentication and authorization.
- Reviewing publicly accessible resources.
- Removing confidential files from public web directories.
- Reviewing metadata before publishing documents.
- Monitoring their own indexed content.
- Revoking and rotating accidentally exposed credentials.
- Using Google Search Console to manage indexing and removals.

Removing a URL from search results does not remove
the underlying resource from the web server.

The exposure must be corrected at its source.

## 11. Reporting Findings

During an authorized assessment, findings should be
documented in a structured format.

| Field | Description |
|---|---|
| Query | Search expression used during the assessment. |
| URL | Location of the discovered resource. |
| Date | Date of observation. |
| Evidence | Relevant evidence with sensitive data redacted. |
| Impact | Potential consequences of the exposure. |
| Remediation | Recommended corrective actions. |

## 12. References

- [Google Search Help - Refine Google searches](https://support.google.com/websearch/answer/2466433)
- [Google Advanced Search](https://www.google.com/advanced_search)
- [Google Search Central - Search operators](https://developers.google.com/search/docs/monitor-debug/search-operators)
- [Google Search Central - How Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Google Search Central - Robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [Google Search Central - Block indexing with noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
- [Google Search Central - Remove information](https://developers.google.com/search/docs/crawling-indexing/remove-information)
- [OWASP WSTG - Search Engine Reconnaissance](https://wstg.owasp.org/latest/05-Information_Gathering/01-Conduct_Search_Engine_Reconnaissance_for_Information_Leakage/)
