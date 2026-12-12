# 04 — Network Infrastructure: DHCP, DNS & Inter-Subnet Routing

**Track:** Network Security / Infrastructure · **Tool:** Cisco Packet Tracer · **Source:** `Report rete DHCP con DNS.pdf`

## Objective
Design and validate a small routed network composed of two IPv4 subnets, with dynamic host configuration and DNS service availability.

## Topology and configuration documented
- Two separate Class C `/24` subnets: `10.1.1.0/24` and `192.168.1.0/24`.
- A router provides the Layer 3 boundary between the broadcast domains.
- Each subnet has a DHCP service configured with a maximum pool size of 100 clients.
- A DNS server is configured with a static address (`10.1.1.5`) in the `10.1.1.0/24` segment.
- The report shows router interfaces configured as `10.1.1.1/24` and `192.168.1.1/24`.

## Validation documented
The report includes screenshots of host DHCP configuration, DHCP pool settings, router interface configuration, and connectivity tests. It records dynamically assigned client addresses `10.1.1.21` and `192.168.1.21`, and ping tests between hosts in the two subnets and to the DNS server.

## Security and operational relevance
The exercise demonstrates subnetting, separation of broadcast domains, centralised address assignment, gateway configuration, DNS service configuration, and basic connectivity validation. These are foundational concepts for understanding network architecture, asset connectivity, and the placement of security controls.

## Limitations
This is a Packet Tracer simulation. The report documents configuration and connectivity tests; it does not evidence production deployment, DHCP security hardening, DNS security controls, access-control lists, monitoring, or resilience/failover testing.

**Skills evidenced:** IPv4 subnetting · DHCP configuration · DNS configuration · router interfaces · inter-subnet routing · network troubleshooting · Packet Tracer documentation.
