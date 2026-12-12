# 10 — Security Monitoring & Alert Investigation with Kibana and Sguil

**Track:** SOC / Security Operations · **Tools:** Kibana, Elastic/ELK concepts, Security Onion, Sguil, Wireshark

## Objective
Review security events and network evidence in monitoring interfaces, filter relevant traffic, and investigate alerts to understand the activity represented by the telemetry.

## Activities documented in the submitted exercises
- Using Kibana to filter and review HTTP/DNS event data associated with a simulated SQL-injection investigation.
- Identifying source and destination IP addresses, destination port, event timestamp, and event classification from the displayed logs.
- Reviewing Security Onion/Sguil alerts and opening event transcripts to inspect client/target interaction.
- Using Wireshark to inspect a selected network conversation and correlate the transcript with packet-level evidence.

## Analyst workflow demonstrated
1. Establish the relevant time window and scope.
2. Filter telemetry to the protocol or event of interest.
3. Extract observable fields and preserve their context.
4. Review the alert transcript or packet stream for corroborating evidence.
5. Separate confirmed observations from hypotheses and document unanswered questions.

## Security relevance
The exercises demonstrate foundational SIEM/NIDS alert triage, log filtering, network-event interpretation, and evidence correlation. These activities are relevant to entry-level SOC monitoring and incident investigation.

## Limitations
The exercises use training datasets and simulated attack scenarios. They do not establish that a real environment was compromised, nor do they document production alert tuning, automated response, or a full incident-response lifecycle.

**Skills evidenced:** Kibana · log filtering · Security Onion · Sguil · alert triage · HTTP/DNS analysis · packet correlation · incident documentation.
