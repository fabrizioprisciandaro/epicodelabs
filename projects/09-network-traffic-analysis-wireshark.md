# 09 — Network Traffic Analysis with Wireshark

**Track:** SOC / Network Security · **Tools:** Wireshark, tcpdump · **Sources:** submitted Wireshark and packet-analysis lab reports

## Objective
Capture and inspect network traffic to understand protocol behaviour, identify information exposed by cleartext communications, and reconstruct selected network conversations.

## Activities documented
- Capturing traffic with `tcpdump` and saving packet captures for offline analysis.
- Filtering and reviewing HTTP and HTTPS traffic in Wireshark.
- Inspecting HTTP POST requests and identifying credentials transmitted in cleartext in the intentionally vulnerable training scenario.
- Following TCP streams to review client/server exchanges.
- Reviewing packet-capture evidence and distinguishing protocol-level observations from assumptions about malicious intent.

## Security relevance
The exercises illustrate why cleartext protocols expose sensitive information, how packet captures support troubleshooting and incident investigation, and why analysts must preserve evidence context when interpreting network activity.

## Limitations
The activity took place in training environments and against designated test resources. The portfolio does not claim that a real user's credentials were collected or that a live incident was investigated. Packet visibility depends on the capture point, protocol, encryption, and available session context.

**Skills evidenced:** Wireshark · tcpdump · PCAP analysis · HTTP/HTTPS inspection · TCP stream analysis · protocol fundamentals · SOC evidence handling.
