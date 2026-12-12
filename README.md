# Cybersecurity Lab Portfolio

**Fabrizio Prisciandaro** · Cybersecurity Specialist & Ethical Hacking training · EPICODE

A curated portfolio of practical cybersecurity labs covering vulnerability assessment, security awareness, network controls and infrastructure, SOC monitoring, network and endpoint analysis, malware analysis, controlled penetration-testing exercises, and introductory OSINT / threat intelligence.

> **Scope and accuracy.** The case studies describe educational exercises performed in controlled training environments and are based on the submitted EPICODE lab reports. They are not client engagements, production assessments, independent audits, certifications, or evidence of professional penetration-testing engagements. Each page distinguishes documented activity from interpretation, limitations, and suggested follow-up.

## Portfolio overview

| Area | Case study | Tools / methods |
|---|---|---|
| GRC / Vulnerability Management | [Vulnerability Assessment with Nessus](projects/01-vulnerability-assessment-nessus.md) | Nessus Essentials, finding triage, risk prioritisation |
| GRC / Security Awareness | [Phishing Simulation & Human Risk](projects/02-phishing-awareness-human-risk.md) | Phishing indicators, social-engineering awareness, preventive controls |
| Network Security / Controls | [Firewall Controls with pfSense](projects/03-firewall-controls-pfsense.md) | pfSense, virtual lab networking, firewall rules |
| Network Infrastructure | [DHCP, DNS & Inter-Subnet Routing](projects/04-network-infrastructure-dhcp-dns.md) | Cisco Packet Tracer, IPv4, DHCP, DNS, routing |
| SOC / Network Analysis | [Network Traffic Analysis with Wireshark](projects/09-network-traffic-analysis-wireshark.md) | Wireshark, tcpdump, PCAP, TCP streams |
| SOC / Monitoring | [Kibana, Sguil & Alert Investigation](projects/10-security-monitoring-kibana-sguil.md) | Kibana, Security Onion, Sguil |
| SOC / Malware Analysis | [Malware Analysis & Behavioural Review](projects/11-malware-analysis-and-threat-behaviour.md) | ANY.RUN, Windows artefacts, behavioural triage |
| Network Security | [Network Reconnaissance & Service Enumeration](projects/12-network-recon-and-service-enumeration.md) | Nmap, host discovery, service identification |
| Penetration Testing | [Controlled Exploitation Labs](projects/13-controlled-exploitation-labs.md) | Metasploit, designated training targets |
| CTI / OSINT | [Information Gathering & OSINT](projects/07-information-gathering-osint.md) | Search operators, Maltego Community Edition |
| CTI / Threat Investigation | [Malware Analysis & IOC Extraction](projects/08-malware-ioc-extraction.md) | ANY.RUN, hashes, historical indicators |

## How to review

- **GRC / Risk:** start with Nessus, Phishing Awareness, and pfSense.
- **SOC:** review Wireshark, Kibana/Sguil, and malware-behaviour analysis.
- **Junior CTI:** review OSINT and Malware Analysis & IOC Extraction.
- **Network Security / Penetration Testing:** review DHCP/DNS, Nmap, and the controlled Metasploit labs.

Each case study summarises the objective, documented activities, security relevance, evidence, and limitations. The [`docs/`](docs/README.md) folder contains concise technical sheets; [`evidence/original-reports/`](evidence/README.md) contains selected original lab reports with screenshots and tool output.

## Skills represented

- Vulnerability assessment and severity-based finding triage
- Security controls, firewall policy, and network segmentation concepts
- Phishing indicators, social-engineering awareness, and human-risk considerations
- IPv4 subnetting, DHCP, DNS, and inter-subnet routing
- Packet-level traffic review and protocol analysis
- SIEM / network-security monitoring concepts and alert triage
- Static and dynamic malware-analysis concepts, process and registry review
- Nmap reconnaissance, service enumeration, and controlled exploitation concepts
- OSINT collection, entity mapping, and confidence-aware IOC handling
- Technical documentation and evidence-based reporting

## Tools and technologies

**Nessus Essentials · pfSense · Cisco Packet Tracer · Nmap · Wireshark · tcpdump · Kibana · Security Onion · Sguil · ANY.RUN · VirusTotal · Maltego Community Edition · Metasploit · Kali Linux · VirtualBox · Metasploitable2 · DVWA · Python · HTML/CSS**

## Evidence quality and limitations

- Nessus findings relate to an intentionally vulnerable Metasploitable training host; remediation and retesting are not claimed.
- The phishing exercise documents scenario design and analysis; no real campaign delivery, credential collection, or employee metrics are claimed.
- DHCP/DNS and firewall configurations were demonstrated in virtual lab environments, not production networks.
- OSINT material includes simulated or unverified results; these are not presented as verified intelligence. Unnecessary personal details are omitted.
- Malware indicators are historical artefacts from specific lab reports, not claims of current malicious activity.
- Exploitation exercises concern designated training targets; no real-world access or client engagement is implied.
- Recommendations and suggested follow-up actions are not represented as completed remediation unless the source report documents them.

## Repository structure

```text
.
├── README.md
├── projects/       # Recruiter-oriented case studies
├── docs/           # Curated technical sheets (PDF)
├── data/           # Evidence index and dataset notes
└── evidence/       # Selected original EPICODE lab reports
```

## About

Cybersecurity training combined with international operational and management experience. Professional interests include GRC, IT risk, security governance, vulnerability management, SOC operations, and junior Cyber Threat Intelligence.

## Disclaimer

All activities are presented for educational and portfolio purposes. Only assess, scan, test, or analyse systems for which explicit authorisation has been granted. This repository does not constitute a formal audit, certification, or professional security assessment.
