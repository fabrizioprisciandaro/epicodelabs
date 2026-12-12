# 03 — Firewall Controls & Network Segmentation with pfSense

**Track:** GRC / Security Controls · **Tools:** pfSense, VirtualBox, Kali Linux, Metasploitable2, DVWA

## Objective
Configure a virtual firewall/router with separated lab networks and a rule intended to restrict access from Kali Linux to the DVWA web application hosted on Metasploitable2.

## Lab design
- pfSense configured with a WAN-facing interface and two internal interfaces.
- One internal segment connected to the Kali Linux test machine.
- A separate internal segment connected to Metasploitable2.
- VirtualBox internal networks used to keep the lab segments distinct.
- A firewall rule configured to restrict the specified traffic path.

## Control rationale
The exercise demonstrates a basic preventive security control: network boundaries and firewall policy can restrict unnecessary connectivity between systems. In a business environment, such a rule must be based on approved network-flow requirements and must preserve legitimate traffic.

## Validation approach
A complete control test should record source, destination, protocol, and port; verify interface and rule order; test the prohibited connection; test required permitted connections; and review firewall logs. These are validation criteria, not claims that every test was independently evidenced in the supplied report.

## Outcome and relevance
The lab connects firewall configuration with preventive control design, network segmentation, and the need for evidence-based validation. It is relevant to security governance and control assessment.

## Limitations
This is a VirtualBox training environment. The portfolio does not present it as a production firewall deployment or claim a verified business control outcome.

**Skills evidenced:** pfSense · firewall policy · network segmentation · VirtualBox lab design · preventive controls · control-validation concepts.
