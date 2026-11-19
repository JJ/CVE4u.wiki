# Data sources

This page lists the main public sources of vulnerability data and what each one offers.

## Summary

| Source | Offers | Format |
| --- | --- | --- |
| CVE.org | The official CVE records, as published by their CNAs | Web page, JSON API and JSON files in a Git repository |
| NVD API 2.0 | CVEs with CVSS, CWE and CPE configurations | JSON over HTTP |
| CISA KEV | CVEs known to be exploited in the wild | JSON or CSV |
| Exploit-DB | Public exploits, with the CVEs they target | CSV in a Git repository |

## CVE.org

CVE.org is the official website of the CVE program.
It is the original source of every CVE record: the NVD and the rest of the sources start from these records.
The same records can be read in three ways.

### Record page

- **URL:** `https://www.cve.org/CVERecord?id=<CVE-ID>`, for example <https://www.cve.org/CVERecord?id=CVE-2021-41773>.
- Shows the record in a readable form: description, affected products and versions, references, and the CNA that published it.
- Made for people to read, not for programs.

### CVE Services API

- **URL:** `https://cveawg.mitre.org/api/cve/<CVE-ID>`, for example <https://cveawg.mitre.org/api/cve/CVE-2021-41773>.
- Returns the same record as JSON, in the CVE JSON 5 format. It is what the record page uses behind the scenes.
- Reading published records does not need an account.

### CVE List V5

- **Repository:** <https://github.com/CVEProject/cvelistV5>
- Every CVE record, one JSON file per CVE, in the CVE JSON 5 format. Useful to download all the records at once instead of asking for them one by one.

### What a record contains

- The `cna` container holds what the CNA published. Its `affected` field describes products and versions as the CNA wrote them (`version`, `lessThan`, `lessThanOrEqual`, `versionType`). It does not use CPE names, and the quality varies from one CNA to another.
- Some records also have `adp` containers (Authorized Data Publishers): extra data added by other organizations. For example, CISA adds CVSS scores, CWE identifiers and CPE names to many records.
- CVSS scores and CWE identifiers appear only when the CNA or an ADP provides them; that is why the NVD is often used to fill the gaps.

## NVD API 2.0

- **Endpoint:** `https://services.nvd.nist.gov/rest/json/cves/2.0`
- **Documentation:** <https://nvd.nist.gov/developers/vulnerabilities>
- **Useful parameters:** `cpeName` or `virtualMatchString` to search by product, `lastModStartDate` and `lastModEndDate` to fetch only the CVEs modified in a period, and `startIndex` and `resultsPerPage` to page through the results (up to 2,000 per page).
- **Rate limit:** about 5 requests every 30 seconds without an API key, and about 50 with a free key.

The NVD contains a few hundred thousand CVEs, so downloading all of it takes many paged requests.

## CISA KEV

- **Catalog:** <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>
- A list, maintained by the US cybersecurity agency, of CVEs that attackers are actually exploiting.
- A CVE in this list is a strong sign that it is exploitable in practice.

## Exploit-DB

- **Repository:** <https://gitlab.com/exploit-database/exploitdb>
- The `files_exploits.csv` file lists every exploit, and its `codes` column includes the CVE identifiers it targets.

Next: [Glossary](Glossary).
