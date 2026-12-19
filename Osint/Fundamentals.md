# OSINT Fundamentals

## 1. What is OSINT?

**Open-Source Intelligence (OSINT)** is the process of turning information obtained from openly accessible sources into intelligence that answers a specific question or supports a decision. It involves collecting, evaluating, analysing and reporting information, rather than simply finding it online.

The term *open source* refers to the accessibility of the information, not to open-source software. Sources may be freely available, available through a public subscription, or accessible through legitimate public records services. OSINT is not limited to the Internet.

Examples of open sources include news articles, public websites, academic papers, government publications, maps, public technical records and publicly available multimedia.

OSINT does not require exploiting a vulnerability or gaining unauthorised access to a system.

### Data, information and intelligence

| Term | Description | Example |
| --- | --- | --- |
| Data | An individual observation or raw value. | A date shown in a public security advisory. |
| Information | Data interpreted in its context. | The date is the publication date of the advisory. |
| Intelligence | Evaluated information that addresses a defined requirement. | The advisory concerns a product used by the organisation and should be assessed by the patch management team. |

A large collection of search results is not necessarily intelligence. The relevance, reliability and implications of those results must be assessed.

## 2. Why is OSINT useful?

OSINT is used in several disciplines:

| Field | Application |
| --- | --- |
| Cybersecurity | Identify publicly exposed organisational information and monitor relevant security advisories. |
| Penetration testing | Understand an authorised assessment's environment before technical testing. |
| Cyber threat intelligence (CTI) | Examine public threat reports and investigate indicators in their proper context. |
| Incident response | Establish context for an incident using public advisories and reputable threat reports. |
| Journalism and fact-checking | Check the origin, date and context of public claims or media. |
| Business intelligence | Research industry developments and publicly documented organisations. |
| Digital privacy | Understand and reduce the information exposed by one's own digital footprint. |

In cybersecurity, OSINT is useful to both defenders and authorised security testers. It can reveal information that an organisation did not intend to make broadly visible, or help a security team understand external risks. A finding alone does not establish that a system is vulnerable or has been compromised.

## 3. Open-source information categories

| Source category | Examples |
| --- | --- |
| Traditional media | Newspapers, radio, television and magazines. |
| Internet content | Public websites, blogs, forums, public social media posts and online video. |
| Government and public records | Official reports, public tenders, legislation and public registers. |
| Scientific and academic sources | Research papers, conferences and university publications. |
| Commercial information | Publicly offered market reports, licensed datasets and commercial imagery. |
| Grey literature | Technical manuals, working papers, preprints and institutional reports. |

In technical investigations, additional source types include DNS records, domain registration information, security advisories, certificate transparency records and published project documentation. Their relevance depends on the investigation's scope.

## 4. OSINT and reconnaissance

Reconnaissance is the stage of an assessment in which information is collected to understand the environment being assessed. OSINT is one of the methods that can support reconnaissance.

### Passive reconnaissance

Passive reconnaissance gathers information without directly probing the system being assessed. It may rely on search engine indexes, previously collected technical datasets, public reports or third-party archives.

For example, searching Google for public documentation related to an authorised domain is usually passive with respect to the target domain. The request goes to Google, not directly to the target's server.

### Active reconnaissance

Active reconnaissance involves direct interaction with the assessed environment, such as a port scan or a direct service probe. These activities can be logged by the target and require appropriate authorisation.

| Activity | Classification in a network assessment |
| --- | --- |
| Reviewing a public security advisory hosted by a vendor | Passive with respect to the assessed system. |
| Searching an indexed copy of a public page | Passive with respect to the page's origin server. |
| Opening a live public page | Ordinary direct web interaction; it can generate logs on the hosting infrastructure. |
| Running a port scan against an assessed server | Active reconnaissance, outside ordinary open-source collection. |

The terminology depends on the discipline. In investigative OSINT, *active research* may also refer to engaging with people or accounts, rather than just observing their public content. OSINT and passive reconnaissance therefore overlap, but are not exact synonyms.

Passive does not mean anonymous, invisible or free of legal restrictions. A third-party search provider can log queries even when the target is not contacted.

## 5. The intelligence cycle

A practical OSINT investigation can be organised as an iterative cycle. Different organisations may use slightly different names for its stages.

```text
Requirements -> Collection -> Processing -> Analysis -> Reporting
      ^                                                   |
      +-------------------- Feedback ---------------------+
```

1. **Requirements:** define the question, scope, permitted sources and intended recipient of the findings.
2. **Collection:** locate relevant material and record its origin and time of retrieval.
3. **Processing:** organise records, remove duplicates, normalise dates and separate relevant observations from unrelated material.
4. **Analysis:** evaluate source reliability, compare independent evidence and identify possible alternative explanations.
5. **Reporting:** communicate the answer, supporting sources, uncertainties and any recommended action.
6. **Feedback:** update the research question or gather additional evidence when the initial findings are incomplete.

Start with a question, not a tool. For example: *Which official advisory confirms that this product version is no longer supported?*

## 6. Common OSINT techniques and resources

| Technique | Purpose |
| --- | --- |
| Advanced search (Google Dorking) | Refine indexed search results using search operators. |
| Public records research | Find and evaluate official publications and records. |
| Domain and DNS research | Understand publicly documented domain and infrastructure information within scope. |
| Web archive research | Compare historical versions of public web content. |
| Image and video verification | Investigate whether public media has been reused, edited or presented in a misleading context. |
| Metadata analysis | Examine descriptive or technical information embedded in files. |
| Geolocation | Assess where public or authorised training media was captured, using appropriate geographic evidence. |
| Digital footprint review | Evaluate one's own or an authorised organisation's public exposure. |
| Breach exposure checks | Determine whether an owned account or authorised domain appears in a legitimate breach notification service. |

Google Dorking is one technique within OSINT, not a synonym for the entire discipline. Search engines do not index everything, and an indexed document is not automatically suitable for publication or reuse.

Further reading: [Information Gathering](../Penetration-Testing/Information-Gathering.md) and [DNS](../Networking/DNS.md).

## 7. OSINT Framework

[OSINT Framework](https://osintframework.com/) is a directory that organises open-source research tools and resources into a navigable tree. It helps researchers select a resource based on the type of information they need.

It is not a single intelligence database, nor is it an automated tool that performs all of the searches for the researcher. External services have their own functionality, pricing, limitations and terms of use.

The directory includes resources for areas such as web searches, domain research, metadata, images, public records and other forms of open-source research.

### Framework labels

| Label | Meaning |
| --- | --- |
| `(T)` | Software that needs to be installed and executed locally. |
| `(D)` | A Google Dork. |
| `(R)` | Registration is required. |
| `(M)` | A link in which the search value must be manually substituted. |

A resource listed in the framework is not necessarily free in every feature, independently verified or appropriate for every investigation. Check its official documentation and privacy practices before using it.

### Examples of resources

| Resource | Purpose | Important limitation |
| --- | --- | --- |
| Google Search | Find indexed public pages and documents. | Results can be incomplete or out of date. |
| Wayback Machine | View archived versions of public websites. | Snapshots may be incomplete or missing. |
| ICANN Lookup | Consult available public domain registration data. | Registration details may be redacted. |
| ExifTool | Read metadata in owned or authorised files. | Metadata can be absent, modified or misleading. |
| Have I Been Pwned | Review exposure affecting one's own accounts or an authorised domain. | The database does not cover every breach. |
| OSINT Framework | Find relevant research resources. | External resources may change or become unavailable. |

Data published separately can sometimes create privacy risks when combined. Treat tool results as leads, not proof; do not assume that a username match identifies the same person.

## 8. Metadata and media verification

**Metadata** is information describing a file or its contents. A photograph may contain EXIF fields describing its creation date, camera settings or device. Some files can also include location-related data. Documents may contain author, application or creation information.

Metadata is not always present. Applications may remove or modify it, and timestamps or other fields may be incorrect. The metadata of a downloaded copy may differ from that of the original file.

For privacy, inspect copies of your own images and documents before publishing them. Remove unnecessary sensitive fields, review the visible content and check the final file again. Removing metadata does not remove sensitive information that is visibly present in an image.

When verifying public media, consider its original context, whether earlier publications exist and whether independent sources support the claimed event. Use public landmarks or authorised challenge material for geolocation practice rather than private residences or personal routines.

## 9. Source evaluation and verification

Publicly available information is not necessarily correct. A source may be outdated, mistaken, incomplete, misattributed, deliberately manipulated or generated by AI.

| Criterion | Question |
| --- | --- |
| Provenance | Who published the material, and where did it originate? |
| Authority | Is the source in a position to know the information? |
| Recency | When was the information published or last updated? |
| Context | Does the material actually support the claim being made? |
| Independence | Do corroborating sources rely on separate evidence? |
| Integrity | Has the material been altered, reuploaded or taken out of context? |
| Relevance | Does the finding answer the original research question? |

**Misinformation** is incorrect or misleading information shared without necessarily intending to deceive. **Disinformation** is misleading information deliberately spread to deceive or manipulate.

Common errors include treating two copies of the same article as independent confirmation, assuming a shared username proves identity, or assuming that a search engine result is still current. Distinguish an observed fact from an inference and explain any remaining uncertainty.

Example confidence scale (illustrative, not a universal standard):

- **High:** strong and relevant evidence from reliable sources, with no major unresolved contradictions.
- **Medium:** credible evidence exists, but important details are not fully corroborated.
- **Low:** evidence is weak, incomplete or inconsistent.

## 10. Recording and reporting findings

Keep a simple research log with the source URL, date and time in UTC, the observation, its relevance and the limitations of the finding. Record the original source where possible, rather than relying solely on a screenshot.

```text
Research question:
Scope:
Source / URL:
Retrieved at (UTC):
Observed information:
Corroborating sources:
Assessment:
Confidence and limitations:
Recommended action:
```

For formal investigations, preservation of original evidence, documented handling and cryptographic integrity checks may be necessary. A file hash can help determine whether bytes have changed since acquisition; it does not prove that the original content was truthful.

Reports should contain only the material needed by the intended audience. Redact personal or sensitive information that is not necessary to support the conclusion.

## 11. Practical example: verifying a public technical claim

**Question:** Are `example.com` and `example.org` intended to be used in documentation?

1. Search for relevant public documentation, for example:

   ```text
   site:iana.org "Example Domains"
   ```

2. Read the primary source: [IANA — Example Domains](https://www.iana.org/help/example-domains).
3. Compare the explanation with the standards referenced on that page, such as RFC 2606.
4. Record the URL, retrieval time and relevant observation.
5. Report the answer, including any limitations.

**Expected conclusion:** IANA maintains these domains for illustrative use in documentation. They are not domains that anyone can register or transfer. The presence of an example web page is not evidence that the domains provide a production service.

This small exercise demonstrates how a search result becomes a supported finding through verification and documentation. No scanning or exploitation is required.

## 12. Legal, ethical and privacy considerations

Information being publicly accessible does not mean every form of collection, storage or redistribution is permitted. Consider applicable law, purpose, authorisation, access restrictions, privacy and possible harm.

- Define and respect the scope of the investigation.
- Use your own data, authorised assets or suitable training material for practice.
- Collect only the information necessary to answer the research question.
- Avoid accessing restricted material, private accounts or stolen credentials.
- Do not publish private personal information or use findings to harass, impersonate or target individuals.
- Treat unexpected exposure of sensitive information as a reason to stop unnecessary collection and follow an appropriate disclosure process.
- Store research material securely and apply suitable retention and deletion practices.

For defensive self-assessment, review the visibility of your own profiles, published documents, old accounts, sharing permissions and potential breach notifications. Reduce unnecessary exposure, use unique passwords and enable MFA where appropriate.

## References

- [Wikipedia — Open-source intelligence](https://en.wikipedia.org/wiki/Open-source_intelligence)
- [ODNI — Intelligence Community OSINT Strategy 2024–2026](https://www.dni.gov/files/ODNI/documents/IC_OSINT_Strategy.pdf)
- [SANS Institute — What is OSINT?](https://www.sans.org/blog/what-is-open-source-intelligence)
- [OHCHR and UC Berkeley — Berkeley Protocol on Digital Open Source Investigations](https://www.ohchr.org/sites/default/files/2022-04/OHCHR_BerkeleyProtocol.pdf)
- [OSINT Framework](https://osintframework.com/)
- [Google Search Central — Search operators](https://developers.google.com/search/docs/monitor-debug/search-operators)
- [IANA — Example Domains](https://www.iana.org/help/example-domains)
- [Have I Been Pwned — Frequently asked questions](https://haveibeenpwned.com/FAQs)
