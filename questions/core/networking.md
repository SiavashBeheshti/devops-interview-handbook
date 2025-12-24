# Networking

## DevOps Engineer

#### Q: Explain the OSI model in a practical way.

**Answer:**
- It’s a mental model to locate problems:
  - L2: switching, VLANs, MAC
  - L3: IP routing
  - L4: TCP/UDP (ports)
  - L7: HTTP, DNS, TLS, gRPC
- In practice you often jump between “IP reachability”, “port open”, and “application protocol works”.

**Follow-ups:**
- Give an example where `ping` works but HTTP doesn’t.

#### Q: TCP vs UDP — when do you choose each?

**Answer:**
- TCP: reliable, ordered, congestion control; common for HTTP/1.1, HTTP/2, SSH, databases.
- UDP: lower overhead, app controls reliability; common for DNS, QUIC (HTTP/3), streaming/telemetry.

**Follow-ups:**
- How does QUIC change the “TCP vs UDP” conversation?

#### Q: What is DNS, and how do you troubleshoot a DNS outage?

**Answer:**
- DNS maps names to records (A/AAAA/CNAME/TXT/SRV, etc.) with caching via TTL.
- Troubleshoot:
  - Check resolution path: `dig <name>`, `dig @<resolver> <name>`, `nslookup`.
  - Validate authoritative records, TTLs, and propagation.
  - Confirm network access to resolver (UDP/TCP 53) and that applications aren’t using a different resolver.

**Follow-ups:**
- What’s a negative cache (NXDOMAIN caching)?
- Why does DNS sometimes “work on host but not in containers”?

#### Q: What’s the difference between a forward proxy and a reverse proxy?

**Answer:**
- Forward proxy: represents the client to servers (egress control, caching).
- Reverse proxy: represents servers to clients (load balancing, TLS termination, routing).

**Follow-ups:**
- Where does an API gateway fit?

#### Q: Explain NAT and why it’s used.

**Answer:**
- NAT rewrites addresses/ports; common forms: SNAT (outbound), DNAT (inbound).
- Used for IPv4 conservation, hiding internal addressing, and enabling private networks to reach the internet.

**Follow-ups:**
- What breaks when you have multiple layers of NAT?

#### Q: What does `traceroute` show, and when can it lie?

**Answer:**
- It shows the path (hops) by manipulating TTL and observing ICMP/time exceeded responses.
- Can be misleading if ICMP is filtered/rate-limited, or if paths are asymmetric.

**Follow-ups:**
- How would you debug reachability when traceroute is blocked?

#### Q: How do you check if a port is open and a service is listening?

**Answer:**
- Local: `ss -lntup` (or `netstat`), confirm process and bound address (0.0.0.0 vs 127.0.0.1).
- Remote: `nc -vz host port` or `curl -v` for HTTP.
- Validate firewall/security groups and routing.

**Follow-ups:**
- Why can “port open” still fail at the app layer?

#### Q: What is TLS termination and where is it commonly done?

**Answer:**
- TLS termination is where encrypted traffic is decrypted (and optionally re-encrypted upstream).
- Often at load balancers/reverse proxies/ingress controllers for certificate management and routing.

**Follow-ups:**
- When is end-to-end encryption required, and how do you implement it?

## Senior DevOps Engineer

#### Q: Explain how a Kubernetes Service routes traffic at a high level (ClusterIP).

**Answer:**
- Service creates a virtual IP; traffic is forwarded to Pod endpoints via kube-proxy (iptables/ipvs) or eBPF dataplane.
- Load balancing is typically per-connection, not per-request.
- Health is represented by Endpoints/EndpointSlices; readiness gates which pods receive traffic.

**Follow-ups:**
- What failure modes exist with conntrack under high throughput?

#### Q: What’s the difference between L4 and L7 load balancing?

**Answer:**
- L4: routes based on IP/port; fast and protocol-agnostic (TCP/UDP).
- L7: routes based on application data (Host/path/headers); enables retries, auth, WAF, but adds complexity/latency.

**Follow-ups:**
- What do “retries” imply for idempotency and duplicate processing?

#### Q: Describe BGP in cloud networking and why teams use it.

**Answer:**
- BGP advertises routes between networks; in cloud it’s used for dynamic routing (VPN/Direct Connect/ExpressRoute).
- Enables resilient, multi-path connectivity and more flexible routing policies than static routes.

**Follow-ups:**
- How do you avoid asymmetric routing issues?

#### Q: How do you design network segmentation for a multi-tenant platform?

**Answer:**
- Separate blast radius with VPC/VNet projects/accounts or strong logical segmentation (subnets, SGs, NACLs).
- Default deny, explicit ingress/egress; least privilege between tiers.
- Enforce policy with IaC and continuous validation (policy-as-code).

**Follow-ups:**
- What’s your approach to egress control (allow lists, proxies, private endpoints)?


