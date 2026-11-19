# Data sources

This page lists the main public sources of vulnerability data and what each one offers.

## Summary

| Source | Offers | Format |
| --- | --- | --- |
| NVD API 2.0 | CVEs with CVSS, CWE and CPE configurations | JSON over HTTP |
| CVE List V5 | Every CVE record, as published by its CNA | JSON files in a Git repository |
| CISA KEV | CVEs known to be exploited in the wild | JSON or CSV |
| Exploit-DB | Public exploits, with the CVEs they target | CSV in a Git repository |

## NVD API 2.0

- **Endpoint:** `https://services.nvd.nist.gov/rest/json/cves/2.0`
- **Documentation:** <https://nvd.nist.gov/developers/vulnerabilities>
- **Useful parameters:** `cpeName` or `virtualMatchString` to search by product, `lastModStartDate` and `lastModEndDate` to fetch only the CVEs modified in a period, and `startIndex` and `resultsPerPage` to page through the results (up to 2,000 per page).
- **Rate limit:** about 5 requests every 30 seconds without an API key, and about 50 with a free key.

The NVD contains a few hundred thousand CVEs, so downloading all of it takes many paged requests.

## CVE List V5

- **Repository:** <https://github.com/CVEProject/cvelistV5>
- One JSON file per CVE, in the CVE JSON 5 format.
- The `affected` field describes products and versions as the CNA wrote them (`version`, `lessThan`, `lessThanOrEqual`, `versionType`). It does not use CPE names, and the quality varies from one CNA to another.

## CISA KEV

- **Catalog:** <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>
- A list, maintained by the US cybersecurity agency, of CVEs that attackers are actually exploiting.
- A CVE in this list is a strong sign that it is exploitable in practice.

## Exploit-DB

- **Repository:** <https://gitlab.com/exploit-database/exploitdb>
- The `files_exploits.csv` file lists every exploit, and its `codes` column includes the CVE identifiers it targets.

Next: [Glossary](Glossary).
