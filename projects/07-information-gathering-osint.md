# 07 — Information Gathering & OSINT

**Track:** Junior CTI / Reconnaissance · **Tools:** Google search operators, Maltego Community Edition · **Source lab:** M2S1L1

## Objective
Practise open-source information gathering and visual entity correlation as an initial reconnaissance activity within a penetration-testing workflow.

## Scenario and method
The original exercise used a public figure as its search target and included related corporate entities. This portfolio retains the methodology while omitting unnecessary personal details.

Two approaches were documented:
1. Manual searches using targeted queries and search operators.
2. Visual correlation using a Maltego Community Edition graph named `jeff_bezos_osint`, initially based on a Person entity.

## Activities documented
- Searches for public identity and biographical references.
- Domain and corporate-relationship research.
- Queries for publicly mentioned email addresses and social/professional profiles; a search result does not verify ownership, validity, or current status.
- Document discovery using operators such as `filetype:pdf`.
- Maltego transformations exploring relationships among people, profiles, domains, DNS names, websites, MX records, netblocks, IP addresses, social entities, and locations.
- Review of external breach/leak sources where API availability permitted; some results were explicitly simulated.

## Output and analytical value
The exercise organised results into categories such as public identity, corporate relationships, social profiles, domains, DNS/MX data, IP addresses, and web documents. Maltego was used to visualise entity relationships and support exploratory correlation.

## CTI relevance
Query design, OSINT collection, entity mapping, DNS/mail footprinting, and evidence qualification are transferable to early-stage CTI research and attack-surface reconnaissance.

## Limitations and responsible use
The source report does not provide a complete evidentiary chain for every relationship. Some leak-related results were simulated or unverified. This was an information-gathering/reconnaissance exercise, **not** a complete CTI report: it did not document a threat campaign, threat-actor attribution, or structured TTP/impact assessment. A public portfolio should not reproduce unnecessary personal data or present simulated findings as verified intelligence.

**Skills evidenced:** OSINT collection · search operators · Maltego CE · entity/relationship mapping · DNS and MX reconnaissance · evidence qualification · privacy-aware reporting.
