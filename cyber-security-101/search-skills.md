# Search Skills

## Shodan

Shodan is a specialized search engine that indexes publicly accessible devices, services, and their associated information across the internet.

### Key Search Filters

- `country:IE` – Filter devices by country.
- `port:22` – Filter devices by open port.
- `org:Amazon` – Filter by organization.
- `asn:AS7224` – Filter by Autonomous System Number.
- `hostname:example.com` – Filter by hostname or domain.

**Security Application:** Attack surface identification and exposed service discovery. An exposed service is not necessarily vulnerable, and search results may be outdated.

## VirusTotal

VirusTotal aggregates results from multiple antivirus engines and security scanners to help identify potential threats.

### Key Capabilities

- Multi-engine malware detection.
- Analysis of files, URLs, domains, IP addresses, and file hashes.
- Threat intelligence gathering and IOC investigation.

**Security Application:** Malware triage and threat investigation. Detection counts alone should not determine whether an artifact is malicious.

## Vulnerability Databases (CVE)

Common Vulnerabilities and Exposures (CVE) provides unique identifiers for publicly disclosed cybersecurity vulnerabilities.

### Key Concepts

- **CVE:** Identifies publicly disclosed vulnerabilities.
- **CVSS:** Measures vulnerability severity on a scale of 0–10.
- **Attack Complexity:** Measures the conditions required for successful exploitation.
- **Availability Impact:** Measures how exploitation affects system or service availability.
- **ExploitDB:** Provides publicly available exploits and proof-of-concept (PoC) code.

**Security Application:** Vulnerability identification, assessment, and remediation prioritization. CVSS severity alone does not determine overall risk.

## Key Takeaways

- Shodan supports attack surface identification.
- VirusTotal assists with threat investigation.
- CVE and CVSS support vulnerability management.
- Security findings should be validated using multiple sources.