# Domain concepts

This page explains the concepts used when working with public vulnerability data.

## CVE

A **CVE** (Common Vulnerabilities and Exposures) is a unique identifier for a publicly known vulnerability, such as `CVE-2021-41773`: the prefix, the year the identifier was reserved, and a sequence number.

The CVE program is run by MITRE, and the identifiers are assigned by organizations called CNAs (CVE Numbering Authorities), usually the vendors themselves.
A CVE record contains the identifier, a description in English, the affected products, and references (links to advisories, patches and reports).

## NVD

The **NVD** (National Vulnerability Database) is run by NIST, in the United States.
It takes every CVE record and *enriches* it with data that the CVE record alone often lacks:

| Data | What it is |
| --- | --- |
| CVSS score | How severe the vulnerability is. See [CVSS](#cvss). |
| CWE | What kind of weakness it is. See [CWE](#cwe). |
| Configurations | Exactly which products and versions are affected, written as CPE names and version ranges. See [CPE](#cpe) and [Version ranges](#version-ranges). |

Some CVEs have no configurations in the NVD yet: the NVD adds them some time after the CVE is published, sometimes weeks later.

## CPE

A **CPE** (Common Platform Enumeration) name is a standard way to name a piece of software or hardware.
It is a string of fields separated by colons:

```text
cpe:2.3:a:apache:http_server:2.4.49:*:*:*:*:*:*:*
        │ │      │           │
        │ │      │           └── version
        │ │      └── product
        │ └── vendor
        └── part: a = application, o = operating system, h = hardware
```

The remaining fields (update, edition, language…) are usually `*`, which means "any".
Some examples:

| Software | CPE vendor | CPE product |
| --- | --- | --- |
| Apache HTTP Server | `apache` | `http_server` |
| OpenSSH | `openbsd` | `openssh` |
| vsftpd | `beasts` | `vsftpd` |
| Linux kernel | `linux` | `linux_kernel` (part `o`) |

The names in CPE are not the names tools print: `nmap` says *Apache httpd*, CPE says `apache:http_server`.
NIST publishes the official list of CPE names, the *CPE dictionary*.

## Version ranges

A CVE rarely lists every affected version one by one.
Instead, the NVD describes the affected versions with a CPE name whose version is `*` plus up to two limits:

| Field | Meaning |
| --- | --- |
| `versionStartIncluding` | The first affected version. |
| `versionStartExcluding` | The versions after this one are affected, but not this one. |
| `versionEndIncluding` | The last affected version. |
| `versionEndExcluding` | The first version that is **not** affected anymore (usually the version with the fix). |

A missing limit means the range is open on that side.
This is how such an entry looks in the NVD data:

```json
{
  "vulnerable": true,
  "criteria": "cpe:2.3:a:apache:http_server:*:*:*:*:*:*:*:*",
  "versionStartIncluding": "2.4.0",
  "versionEndExcluding": "2.4.51"
}
```

A CVE can have several ranges.
For example, `CVE-2024-6387` (known as *regreSSHion*) affects OpenSSH versions before 4.4p1 and versions from 8.5p1 up to, but not including, 9.8p1: two separate ranges for the same product.

The NVD groups these entries in *configurations*.
Most of them simply say "any of these products and ranges is vulnerable".
Some combine conditions, such as "this application is vulnerable only when it runs on this operating system"; in those, the entries marked `"vulnerable": false` describe the platform, not a vulnerable product.

## Software versions

To know whether a version is inside a range, versions have to be compared.
Real versions are not always clean numbers:

| Version | Where it comes from |
| --- | --- |
| `2.4.49` | Apache httpd |
| `7.4p1` | OpenSSH (portable release 1 of 7.4) |
| `1.0.2k` | OpenSSL (letter releases) |
| `5.4.0-42-generic` | Ubuntu Linux kernel |
| `1:7.4p1-10+deb9u7` | Debian package (epoch, upstream version, package revision) |

Two common mistakes when comparing them:

- **Comparing them as text:** `"2.4.9" > "2.4.10"` is true as text, but 2.4.9 is the older version.
- **Using Python's `packaging.version`:** it follows Python's own version format (PEP 440) and rejects or misreads versions such as `7.4p1` or `1.0.2k`.

A widespread approach is the one Debian uses: split the version into numeric and non-numeric segments and compare them one by one, numbers as numbers and the rest as text.

### Backports

Distributions such as Debian or Ubuntu often fix a vulnerability in an old version without changing its upstream version number; this is called a **backport**.
For example, `OpenSSH 7.4p1 Debian 10+deb9u7` may already include fixes that the original `7.4p1` lacks.
This means a version can look vulnerable according to the NVD ranges and still be fixed; the package revision (`10+deb9u7`) and the distribution's own security tracker are the way to know.

## CVSS

The **CVSS** (Common Vulnerability Scoring System) gives each vulnerability a score from 0.0 to 10.0.
The score comes with a severity level:

| Score | Severity |
| --- | --- |
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

The score is computed from a *vector*, a string that describes the vulnerability.
For example, in CVSS v3.1 the vector `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` means: exploitable over the network (`AV:N`), easy to exploit (`AC:L`), no account needed (`PR:N`), no user interaction (`UI:N`), and high impact on confidentiality, integrity and availability.
There are several versions of CVSS; v3.1 is the most widespread and v4.0 is the newest. Older CVEs may only have a v2 score.

## CWE

A **CWE** (Common Weakness Enumeration) identifier says what *kind* of mistake causes the vulnerability.
Some common ones in CTFs:

| CWE | Weakness | What the attacker usually gets |
| --- | --- | --- |
| CWE-22 | Path traversal | Reading files outside the allowed folder |
| CWE-78 | OS command injection | Running commands on the machine |
| CWE-89 | SQL injection | Reading or changing the database |
| CWE-94 | Code injection | Running code on the machine |
| CWE-287 | Improper authentication | Logging in without valid credentials |

## Exploit

An **exploit** is a program or a set of steps that takes advantage of a vulnerability.
A *public exploit* or *proof of concept* (PoC) is one that anyone can download.
Exploit-DB and GitHub are the usual places to find them, and their entries normally mention the CVE identifier.
A severe CVE without a public exploit is much harder to use than one with it.

## A complete example

A scan reports `Apache httpd 2.4.49`.

1. In CPE terms, the product is `apache:http_server` and the version is `2.4.49`.
2. The NVD has, among others, these CVEs for that product:
   - `CVE-2021-41773`: path traversal (CWE-22), CVSS 7.5. It affects 2.4.49 and was fixed in 2.4.50. With some server configurations it also allows running commands.
   - `CVE-2021-42013`: the fix in 2.4.50 was incomplete, so this CVE affects 2.4.49 and 2.4.50. CVSS 9.8. Fixed in 2.4.51.
3. Version 2.4.49 is inside the affected versions of both, so both apply to the machine.
4. Both have public exploits and both are in the CISA KEV catalog (see [Data sources](Data-sources#cisa-kev)).

Next: [Data sources](Data-sources).
