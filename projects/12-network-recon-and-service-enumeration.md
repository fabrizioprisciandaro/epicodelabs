# 12 — Network Reconnaissance & Service Enumeration

**Track:** Penetration Testing / Network Security · **Tools:** Nmap, Kali Linux, Metasploitable2

## Objective
Identify reachable hosts, exposed ports, and service information on an intentionally vulnerable lab target, then interpret the results as an input to security assessment.

## Activities documented
- Host and service discovery using Nmap.
- Operating-system fingerprinting using `-O`.
- SYN scanning using `-sS`.
- Service/version identification using `-sV` in related lab exercises.
- Review of exposed services on the Metasploitable2 training host.

## Security relevance
The exercise demonstrates how network reconnaissance can establish an initial view of an asset's exposed attack surface. In a defensive workflow, discovered services should be validated against an approved asset inventory, business need, and hardening baseline.

## Limitations and authorisation
The target was a deliberately vulnerable virtual machine in a controlled training environment. The techniques must only be used on systems for which explicit authorisation and scope have been established. The report does not evidence a production penetration test.

**Skills evidenced:** Nmap · port scanning · service enumeration · OS fingerprinting · attack-surface discovery · technical reporting.
