# Cybersecurity: data sources

Written by `python catalog.py render` from `sources.json`. Do not edit by hand.

14 sources. 11 answered a request made without an account or key.

| Source | What it holds | Run by | Role | Works without an account | Checked |
|---|---|---|---|---|---|
| [CVE List](https://github.com/CVEProject/cvelistV5) | The original CVE records | CVE Program | authority | [Yes](https://cveawg.mitre.org/api/cve/CVE-2021-44228) | 2026-12-25 |
| [Exploit Prediction Scoring System](https://api.first.org/epss) | Daily estimate of the chance that a CVE will be exploited in the next 30 days | FIRST | authority | [Yes](https://api.first.org/data/v1/epss?cve=CVE-2021-44228) | 2026-12-25 |
| [GitHub Advisory Database](https://docs.github.com/en/rest/security-advisories/global-advisories) | Reviewed advisories for open source packages | GitHub | aggregator | [Yes](https://api.github.com/advisories?per_page=1) | 2026-12-25 |
| [HackerOne](https://api.hackerone.com/) | Bug bounty programs and disclosed reports | HackerOne | aggregator | Not tested | 2026-12-25 |
| [Have I Been Pwned](https://haveibeenpwned.com/API/v3) | Known data breaches and exposed passwords | Have I Been Pwned | aggregator | [Yes](https://haveibeenpwned.com/api/v3/breach/Adobe) | 2026-12-25 |
| [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Vulnerabilities known to be exploited, with due dates | US CISA | authority | [Yes](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) | 2026-12-25 |
| [LevelBlue Open Threat Exchange](https://otx.alienvault.com/api) | Threat indicators shared by its members | LevelBlue | aggregator | [Yes](https://otx.alienvault.com/api/v1/indicators/domain/example.com/general) | 2026-12-25 |
| [MISP](https://www.misp-project.org/feeds/) | Software and feeds for sharing threat indicators | MISP Project | aggregator | [Yes](https://www.circl.lu/doc/misp/feed-osint/manifest.json) | 2026-12-25 |
| [MITRE ATT&CK](https://attack.mitre.org/resources/attack-data-and-tools/) | Attacker tactics and techniques | MITRE | authority | [Yes](https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master/index.json) | 2026-12-25 |
| [National Vulnerability Database](https://nvd.nist.gov/developers/vulnerabilities) | CVE records with severity, weakness and product data | US NIST | authority | [Yes](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-44228) | 2026-12-25 |
| [OSV](https://google.github.io/osv.dev/api/) | Vulnerabilities in open source packages, by version | Google and open source contributors | aggregator | [Yes](https://api.osv.dev/v1/vulns/GHSA-jfh8-c2jp-5v3q) | 2026-12-25 |
| [Recorded Future](https://docs.recordedfuture.com/reference) | Commercial threat intelligence | Recorded Future | aggregator | Not tested | 2026-12-25 |
| [Shodan](https://developer.shodan.io/api) | Internet-facing devices and services | Shodan | authority | [Yes](https://internetdb.shodan.io/1.1.1.1) | 2026-12-25 |
| [URLhaus](https://urlhaus.abuse.ch/api/) | Addresses used to spread malware | abuse.ch | aggregator | Not tested | 2026-12-25 |

## What the columns mean

- **authority**: publishes the original record.
- **aggregator**: collects records from others.
- **Works without an account**: one request, with no account or key, was answered on
  the date shown. It does not mean every part of the service is free, and it says
  nothing about reuse rights. Read the source's own terms before using its data.
- **Not tested**: we have no address that reliably answers a program without an account.

Being listed is not a recommendation, and the order is alphabetical.
