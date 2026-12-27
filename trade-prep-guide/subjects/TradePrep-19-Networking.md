# TradePrep  /  Computer Networking

Subject 19  •  12 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [19.01–07  From an order message to an Ethernet frame](#ch-19-01)

- [19.08–13  IPv4, IPv6 and subnet arithmetic](#ch-19-08)

- [19.14–20  Routing, switching, translation and sockets](#ch-19-14)

- [19.21–24  TCP establishment and byte accounting](#ch-19-21)

- [19.25–31  Windows, retransmission and small writes](#ch-19-25)

- [19.32–35  Socket state and half-open recovery](#ch-19-32)

- [19.36–39  UDP distribution and market data fan-out](#ch-19-36)

- [19.40–44  Name service, address configuration and TLS](#ch-19-40)

- [19.45–50  Firewalls, proxies and private links](#ch-19-45)

- [19.51–57  Latency budgets, loss and packet size](#ch-19-51)

- [19.58–64  Interpreting connection errors and trace evidence](#ch-19-58)

- [19.65–67  FIX outages, multicast loss and latency engineering](#ch-19-65)

---

<a id="ch-19-01"></a>

## 19.01–07  From an order message to an Ethernet frame

A gateway sends a FIX order to another network. Identify which address stays associated with the destination and which changes along the path.

### How do the OSI and TCP/IP models help diagnose a failure?

**Syllabus**  19.01  Networking fundamentals · 19.02  OSI model · 19.03  TCP/IP model · 19.04  Encapsulation

A network connects endpoints over links using agreed addressing and protocol rules. The OSI model separates physical signaling, data link, network, transport, session, presentation and application concerns. The Internet model commonly groups these into link, internet, transport and application. They are diagnostic models. A concrete protocol like TLS need not fit neatly in one theoretical layer.

**Encapsulation**  FIX fields → Optional TLS records → TCP byte segments → IP packets → Link frames → Signals

Each layer adds information used by its peer. TCP can split one message into several segments or carry adjacent messages together. IP delivers between networks. Ethernet frames carry the next local transfer. The receiver removes the corresponding headers and reconstructs a stream before application framing. A FIX session rejection is evidence that several lower layers already worked.

**Networking fundamentals**  An application record can span many TCP segments, and one read can contain parts of adjacent records. Ethernet delivery is local to each link. IP provides routed delivery. TCP supplies an ordered byte stream. A FIX decoder must retain partial frames and extract complete messages using the protocol’s own framing.

**Interview follow-up**  Can a successful link test prove an order reached the broker?

No. Physical connectivity establishes only a prerequisite. Verify routing, transport, security, session, application identity and outcome separately.

### How does the sender learn the Ethernet destination?

**Syllabus**  19.05  Ethernet · 19.06  MAC addresses · 19.07  ARP

A switch learns source MAC addresses per local forwarding domain and forwards frames by destination. A host uses its routing table to decide whether the next hop is the peer or a router. For IPv4 on Ethernet, Address Resolution Protocol maps the local next-hop IP to a link-layer address, with a cache to avoid resolving it for every packet. A request is normally broadcast locally and a reply supplies the mapping. Remote hosts do not require end-to-end MAC resolution.

At a routed hop the router forwards the IP packet in another frame. The new link addresses depend on the next segment. Ordinary forwarding changes hop lifetime but generally retains the original IP endpoints absent translation.

**Interview follow-up**  What if the router is reachable but the remote service is not?

Local link and next-hop resolution are working for that path. Investigate onward routes, return path, policy and listener state using approved telemetry.

### Quick revision

Name the application record, transport connection, IP destination and immediate link neighbor separately.

### Solved practice

**An Ethernet host sends to a remote subnet through gateway G. Whose MAC appears on the first frame?**

Hint — Resolve the next hop selected by routing.

**Solution**  The destination MAC is G’s local interface. The destination IP remains the remote host in this unmodified example. The next router builds a fresh frame.

### Further reading

- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [IETF / ARP](https://www.rfc-editor.org/rfc/rfc826.html)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-19-08"></a>

## 19.08–13  IPv4, IPv6 and subnet arithmetic

Use documentation addresses for pencil-and-paper examples. The goal is to reason about routing scope without probing any infrastructure.

### What differs between address families?

**Syllabus**  19.08  IPv4 · 19.09  IPv6 fundamentals · 19.10  Public and private IP addresses

IPv4 carries 32-bit addresses commonly written as four decimal octets. Private IPv4 blocks are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. A public unicast address can be globally routed subject to policy. Outside the private blocks there are also loopback, documentation, link-local and other special-use addresses. Private addressing does not provide access control by itself.

IPv6 has 128-bit addresses written in hexadecimal groups. A single double colon compresses a run of zero groups. Link-local communication has interface scope. IPv6 uses Neighbor Discovery over ICMPv6 instead of ARP and has multicast without IPv4-style broadcast. A dual-stack client may choose a different family than a manual test.

**Interview follow-up**  Why can a hostname work for one process but time out for another?

Compare resolver answers, address selection, selected family, source namespace, listener binding and actual route. Do not assume both chose IPv4.

### How do you calculate a subnet without memorizing a table?

**Syllabus**  19.11  Subnet masks · 19.12  CIDR · 19.13  Subnet calculations

Classless inter-domain routing (CIDR) specifies the number of leading network bits. For IPv4 /26 leaves six host bits and a mask of 255.255.255.192. There are 64 addresses. Bitwise AND with the mask yields the network. Set every host bit to one for the conventional directed broadcast. For 192.0.2.142/26, the block begins at 128 and ends at 191, with conventional host addresses .129 through .190.

In an ordinary IPv4 subnet usable host count is often 2 raised to host bits minus two. A /31 point-to-point link can use both endpoints under its specific rules and /32 describes a single address. IPv6 has no equivalent subtraction for broadcast.

~~~python
from ipaddress import ip_interface, ip_network
host = ip_interface("192.0.2.142/26")
print(host.network,host.network.broadcast_address)
print(ip_network("2001:db8:1::/64").num_addresses)
~~~

**Interview follow-up**  Why is comparing the first three octets insufficient?

It assumes /24. With /26, .126 and .130 share the first three octets but belong to different prefixes.

### Quick revision

Convert the prefix into host bits and block size. Apply special-use and link rules after the arithmetic.

### Solved practice

**Find the range for 198.51.100.77/28 and decide if .81 is on that subnet.**

Hint — A /28 has blocks of 16.

**Solution**  The block is .64 through .79, ordinary hosts .65 through .78. Address .81 belongs to the next block starting .80. Consult the route table for actual forwarding.

### Further reading

- [IETF / IPv6](https://www.rfc-editor.org/rfc/rfc8200.html)
- [IETF / IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861.html)
- [IETF / Private IPv4 space](https://www.rfc-editor.org/rfc/rfc1918.html)
- [IETF / Classless routing](https://www.rfc-editor.org/rfc/rfc4632.html)
- [IETF / IPv4 point-to-point links](https://www.rfc-editor.org/rfc/rfc3021.html)

---

<a id="ch-19-14"></a>

## 19.14–20  Routing, switching, translation and sockets

A service reaches its database locally, but the broker sees a different source address. Trace the path and its stateful devices before changing application settings.

### How does a host choose between a gateway and a more specific route?

**Syllabus**  19.14  Default gateway · 19.15  Routing

For a selected routing table, the most specific matching prefix normally wins. A directly connected route can send to an on-link neighbor. A remote prefix identifies a next hop. The default route covers otherwise unmatched destinations. Equal-length paths may depend on metrics and multipath policy. Source-based policy can select another table entirely.

A 192.0.2.128/25 route through A beats a 192.0.2.0/24 route through B for .150. A default via C loses to both. Verify the selected source address and return path. A successful outbound transmission does not prove return policy admits the response.

**Interview follow-up**  Can asymmetric routing break an otherwise reachable flow?

Yes. A stateful intermediary on only one leg may lack the connection state needed to accept return traffic.

### What do VLANs and NAT change?

**Syllabus**  19.16  Switching · 19.17  VLANs · 19.18  NAT

Switching forwards link frames. A virtual LAN separates logical link-layer domains even on a shared switch. Hosts on different VLANs usually need routed connectivity and appropriate policies. Access ports commonly present one network to the endpoint while trunks carry tagged traffic for multiple networks.

Network address translation changes addresses, and port translation can let many internal connections share an external address. A counterparty may see the translated source. Translation depends on state, available ports and idle lifetimes. Correlate inside and outside tuples and timestamps when a session fails after quiet periods.

**Interview follow-up**  Does putting two hosts in one VLAN guarantee application access?

No. IP settings, host policy, bind address, transport and authorization still matter. A VLAN is a link boundary.

### How do ports and sockets identify a connection?

**Syllabus**  19.19  Ports · 19.20  Sockets

A port is a transport-layer number. TCP and UDP have separate port spaces. A socket is an operating-system endpoint with protocol, addresses, buffers and state. A TCP connection is distinguished by the local and remote addresses and ports within its protocol and network context. A listening socket accepts separate connected sockets sharing its local service port.

A client usually obtains an ephemeral source port. Creating a new connection per message can consume ephemeral ports and intermediary state. Pooling helps if health, idle expiry and identity boundaries are managed.

**Interview follow-up**  How can one server port serve thousands of clients?

Accepted sockets differ by peer addresses or ports. The listener remains available for additional connections within backlog and resource limits.

### Quick revision

Trace the selected route, link domain, translation and full endpoint tuple in both directions.

### Solved practice

**After a failover the broker sees a new source address. The application’s local IP is unchanged. What do you compare?**

Hint — Look at the egress path.

**Solution**  Check active route and translated source on both gateways against the broker’s approved identity. Use controlled change management for the intended egress path and validate both primary and failover.

### Further reading

- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / Classless routing](https://www.rfc-editor.org/rfc/rfc4632.html)

---

<a id="ch-19-21"></a>

## 19.21–24  TCP establishment and byte accounting

A TCP acknowledgement arrives before the trading acknowledgement. They prove different facts about the same request.

### Why does TCP need a handshake?

**Syllabus**  19.21  TCP · 19.22  Three-way handshake

TCP provides a bidirectional ordered byte stream with retransmission and duplicate handling within a connection. The peers establish initial sequence positions independently. Suppose client initial sequence is 1000 and server 7000. The client sends SYN 1000. The server sends SYN-ACK 7000 acknowledging 1001. The client replies ACK 7001 with sequence 1001. Each SYN consumes one sequence number. Options can negotiate capabilities such as maximum segment size and scaling.

**After transport establishment**  TLS if configured → FIX Logon → Sequence synchronization → Application readiness → New order

**Interview follow-up**  Can the first ACK be lost?

Yes. The peer can retransmit its SYN-ACK if still awaiting confirmation. Packet evidence must distinguish retransmitted transport state from repeated application requests.

### How do data acknowledgements and graceful close work?

**Syllabus**  19.23  TCP connection termination · 19.24  TCP sequence and acknowledgement

The client sends 120 bytes starting at sequence 1001. A cumulative ACK of 1121 means all preceding bytes through 1120 were received contiguously by the peer transport. Pure ACKs consume no application sequence space. Out-of-order bytes beyond a hole do not advance the cumulative ACK beyond the hole, although selective acknowledgements may describe received blocks.

A FIN closes one sending direction and consumes one sequence number. The other direction can continue. A typical close has two FINs and corresponding ACKs, which may be combined. An abrupt reset can discard outstanding data. Neither a transport ACK nor graceful close establishes a committed execution.

**Interview follow-up**  What if the server crashes after acknowledging bytes but before processing?

The sender has an uncertain application outcome. Query the durable business ID or use the agreed recovery protocol. A new connection starts a fresh transport sequence space.

### Quick revision

TCP orders bytes within a connection. Preserve application framing, session state and economic identity above it.

### Solved practice

**After the 120 bytes the client sends 80 more bytes and then FIN. Which cumulative ACK covers all of it?**

Hint — Begin at 1001 and count both data and FIN.

**Solution**  1001 + 120 + 80 + 1 = 1202. A pure acknowledgement from the client would not increase this value.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-19-25"></a>

## 19.25–31  Windows, retransmission and small writes

A feed works on a local test machine but delivers poor throughput across a wide-area link. Determine whether the receiver, sender or path limits progress.

### Which window limits in-flight data?

**Syllabus**  19.25  Flow control · 19.26  Congestion control · 19.27  Retransmission · 19.28  Window sizes

Flow control protects the receiver using an advertised receive window. Congestion control protects the path using the sender’s congestion window. The usable in-flight allowance is bounded by both, with already outstanding bytes consuming that allowance. A zero receive window can mean the application is not draining its socket. A congestion response can reduce throughput even when the receiver advertises ample space.

Bandwidth-delay product estimates data needed in flight. A 100 Mbit/s path with 40 ms round-trip time needs about 4 Mbits or 500,000 bytes to fill it. With only 100,000 bytes effectively in flight the idealized ceiling is about 20 Mbit/s before overhead and loss.

Duplicate acknowledgements, selective reports or timeout-based detection can drive retransmission. A lost earlier byte can hold back later application delivery even after later segments arrive. Inspect sender metrics, packet evidence and receiver processing rather than treating every retransmit as proof of physical failure.

**Interview follow-up**  What if the receive window repeatedly closes?

Measure application reads, worker saturation, pauses and socket queue growth. Enlarging the buffer can delay recurrence without fixing the slow consumer.

### Should a low-latency gateway enable TCP_NODELAY?

**Syllabus**  19.29  TCP keepalive · 19.30  Nagle's algorithm · 19.31  TCP_NODELAY

Nagle’s algorithm can hold small new writes while previous data is unacknowledged, reducing small packets. Delayed ACK behavior can interact with this and produce a visible pause on some request patterns. TCP_NODELAY disables Nagle on the socket. It cannot remove user-space buffering, TLS batching, scheduling or congestion limits. Measure representative traffic, packets per message and latency percentiles before and after.

TCP keepalive can probe an otherwise idle connection if enabled and configured. Its timers may be much longer than trading tolerances. An application heartbeat or FIX TestRequest checks the session and supports a different deadline. Tune consistently with network devices and counterparty policy.

**Interview follow-up**  Can TCP keepalive prove the matching engine is healthy?

No. The remote network stack may acknowledge probes while business processing is stalled. Check application timestamps and progress.

### Quick revision

Distinguish receiver limits, path congestion, missing-byte delivery, socket batching and business heartbeat expiry.

### Solved practice

**At 1 Gbit/s and 2 ms RTT, what window is needed under ideal conditions? What if only 64 KiB is available?**

Hint — Convert bits to bytes.

**Solution**  The product is 250,000 bytes. A 65,536-byte window gives about 262 Mbit/s under the simplified model. Compare actual congestion and receive windows before changing configuration.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IETF / TCP congestion control](https://www.rfc-editor.org/rfc/rfc5681.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-19-32"></a>

## 19.32–35  Socket state and half-open recovery

Thousands of sockets appear after a deployment. Inspect the state distribution and its rate of change before calling it a leak.

### What do TIME_WAIT and CLOSE_WAIT reveal?

**Syllabus**  19.32  TCP connection states · 19.33  TIME_WAIT · 19.34  CLOSE_WAIT

LISTEN waits for peers. SYN-SENT and SYN-RECEIVED describe establishment. ESTABLISHED permits both directions. The side initiating an ordinary close typically passes through FIN-WAIT-1, FIN-WAIT-2 and TIME-WAIT. The peer seeing FIN enters CLOSE-WAIT until its application closes, then LAST-ACK. Simultaneous close can follow another path.

TIME-WAIT allows handling delayed segments and retransmitted FINs. Many short connections can create a large healthy population. Persistent growing CLOSE-WAIT often indicates the local application holds sockets after receiving EOF. Compare accepted and closed counts, descriptor owners, error paths and pool eviction.

**Interview follow-up**  Why avoid forcibly recycling TIME_WAIT as a first fix?

It serves transport correctness. Reduce unnecessary churn with suitable connection reuse and assess actual source-port pressure first.

### What makes a connection half-open?

**Syllabus**  19.35  Half-open connections

A crash or loss of intermediary state may leave one end believing an established connection is usable while the other no longer has matching state. An idle descriptor can look established until a write, keepalive or application deadline reveals failure. This differs from an intentional half-close where one direction ends gracefully and the other can still send.

Detect missed heartbeats, mark the session unavailable, establish a replacement under single ownership, reconcile incoming and outgoing sequences and investigate live orders independently. A reconnect alone does not authorize resending.

**Interview follow-up**  What if the connection closes while a cancel is pending?

A trade may have filled before the cancel. Query the order chain and executions, and retain the pending exposure until a definitive outcome is obtained.

### Quick revision

Count sockets by state and duration. Determine which side still owes an application close or a business response.

### Solved practice

**The server sees CLOSE_WAIT rise by 60 per minute while TIME_WAIT stays flat. Which code path deserves inspection?**

Hint — Who has already sent FIN?

**Solution**  Inspect the local EOF, timeout and exception cleanup paths. Confirm sockets are returned or closed and descriptors plateau under repeated disconnect tests.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-19-36"></a>

## 19.36–39  UDP distribution and market data fan-out

One publisher needs to distribute the same price update to many consumers. The delivery model determines where recovery must live.

### When do datagrams help?

**Syllabus**  19.36  UDP · 19.37  Unicast

UDP preserves datagram boundaries and has little connection state. It offers no built-in guarantee of delivery, order, duplicate suppression or congestion recovery. A receive buffer too small for a datagram can truncate it rather than leaving a readable stream suffix. Applications must detect loss, control rate and design recovery. Unicast sends to a particular destination, useful for snapshots or a targeted retransmission.

**Interview follow-up**  Why might a fast feed choose UDP over TCP?

A feed protocol can detect a gap and recover only the missing information or refresh state, while other instruments continue where permitted. The cost moves into sequence handling, capacity engineering and correctness controls.

### What differs between broadcast and multicast?

**Syllabus**  19.38  Broadcast · 19.39  Multicast

IPv4 broadcast targets a local broadcast audience. Multicast addresses a group whose receivers subscribe on the intended interface. Switch snooping and multicast routing influence distribution. A publisher can send one update and let the network replicate toward interested receivers. Joining a group does not ensure delivery, entitlement or adequate receive capacity.

Keep an expected position per defined feed channel. If redundant A and B lines carry the same event IDs, take the first valid delivery, fill gaps from the peer and compare conflicting copies. If neither covers the gap, hold dependent publication and install an authoritative snapshot with a matching boundary.

**Interview follow-up**  Why is receiving some symbols insufficient proof of full health?

Symbols can be split across channels or subscriptions. Measure continuity, heartbeat and freshness by actual partition and source.

### Quick revision

Datagrams preserve messages but leave sequence recovery to the application. Identify exactly which stream can repair which gap.

### Solved practice

**Line A has 51, 53 and line B has 51, 52, 53. What reaches the book?**

Hint — Assume identical channel IDs and matching payloads.

**Solution**  Apply 51, 52 and 53 once each. Hold early 53 until 52 arrives. Record line-specific loss on A even though the combined publication stayed complete.

### Further reading

- [IETF / UDP usage guidelines](https://www.rfc-editor.org/rfc/rfc8085.html)
- [IETF / IP multicast host extensions](https://www.rfc-editor.org/rfc/rfc1112.html)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)

---

<a id="ch-19-40"></a>

## 19.40–44  Name service, address configuration and TLS

A hostname resolves and TCP connects, yet the HTTPS order endpoint is unusable. These are separate protocol stages.

### What do DNS, DHCP and ICMP each establish?

**Syllabus**  19.40  DNS · 19.41  DHCP · 19.42  ICMP

DNS maps names to records such as IPv4 A and IPv6 AAAA. A stub resolver asks a recursive service which can use cached results or follow referrals to authoritative servers. TTL controls cache lifetime under applicable rules. NXDOMAIN means the name was reported nonexistent, while a timeout or SERVFAIL points to a different failure. Local caching and split DNS can change the answer by environment.

DHCP commonly supplies IPv4 address, subnet, gateway, lease and resolver settings through discover, offer, request and acknowledgement. Lease renewal can change effective settings. ICMP carries diagnostic and error information including reachability and packet-size feedback. Echo replies are useful evidence but can be filtered independently of application traffic.

**Interview follow-up**  Why does a changed DNS record not move an existing FIX session?

Resolution selected an address when the connection was established. The active stream retains its endpoint until reconnect or explicit failover.

### Which checks make HTTPS more than an open TCP port?

**Syllabus**  19.43  HTTP and HTTPS · 19.44  TLS handshake and certificate validation

HTTP exchanges method, target, headers, status and content. HTTPS protects the exchange with TLS. In a typical full TLS 1.3 handshake the client advertises supported parameters and server name, the server selects parameters and proves its authenticated identity, and the peers verify handshake completion before normal protected application traffic. Mutual TLS can also require a client certificate.

Use a maintained TLS library. Validate the service identity against the expected hostname, trust path, validity time and usage policy. Check the selected endpoint, certificate chain supplied, trust configuration, client clock and required client identity. Keep verification enabled. A successful handshake still leaves HTTP authentication and application authorization.

**Interview follow-up**  How can two clients see different certificate results?

Different trust stores, clocks, server names, proxies or backend certificate deployments. Compare sanitized issuer, names, validity and selected endpoint.

### Quick revision

Separate address configuration, resolution, network reachability, authenticated channel and application response.

### Solved practice

**Every endpoint resolves, but one backend starts failing certificate checks after a rollout. What would you compare?**

Hint — Isolate by endpoint without losing the expected hostname.

**Solution**  Compare the deployed chain, hostname coverage, trust path and time on the affected backend. Restore the approved certificate bundle, then verify the normal hostname path through all backends.

### Further reading

- [IETF / DNS concepts](https://www.rfc-editor.org/rfc/rfc1034.html)
- [IETF / DHCP](https://www.rfc-editor.org/rfc/rfc2131.html)
- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)

---

<a id="ch-19-45"></a>

## 19.45–50  Firewalls, proxies and private links

An integration crosses several administrative boundaries. Draw two directions of traffic and mark whether each intermediary forwards packets or terminates a connection.

### How do a firewall and proxy differ?

**Syllabus**  19.45  Firewalls · 19.46  Proxies · 19.47  Reverse proxies

A firewall applies policy to traffic. A stateful firewall tracks permitted flows and can expire idle state. A forward proxy acts on behalf of clients and may enforce outbound access policy. A reverse proxy accepts traffic for origin services, can terminate TLS and route by hostname or path. A connection-terminating proxy creates separate client-facing and backend connections, so one TCP ACK does not prove receipt by the origin.

**Example path**  Client → Egress policy → Private link → Reverse proxy → Backend session → Order service

Correlate trusted request IDs and timings on both legs. Accept forwarded client identity only from configured trusted intermediaries. Distinguish a proxy-generated error from a response produced by the order service.

**Proxies**  A forwarding proxy may choose an upstream on behalf of a client. A reverse proxy accepts traffic for a service and selects a backend. Trace the two connection legs separately, including timeouts and identity. A healthy client connection can coexist with a failing upstream pool. Preserve a request ID across both legs.

**Interview follow-up**  Why might the client see a timeout while the backend completes?

A proxy can exhaust its response deadline after forwarding the request. Query the durable business ID before considering another attempt.

### What does a leased link change compared with a VPN?

**Syllabus**  19.48  VPN · 19.49  Leased lines · 19.50  Load balancers

A VPN provides a logical private path over another network, commonly with encryption and additional header overhead. A leased circuit provides contracted connectivity and capacity but does not itself guarantee payload encryption, zero loss or independent physical diversity. Check actual route diversity, failover behavior and effective packet size.

A layer-four load balancer usually selects a backend by flow. A layer-seven proxy can route individual application requests. Long-lived FIX sessions require backend ownership, consistent sequence state and controlled drain. A TCP health probe can admit a process whose session store is unavailable. Prefer role-aware readiness.

**Interview follow-up**  Why might two separately purchased links fail together?

They can share conduit, building entry, power or provider equipment. Validate physical and logical diversity and exercise failover.

### Quick revision

Track connection termination, policy state, deadlines and ownership at every hop.

### Solved practice

**An idle session fails after exactly ten minutes behind a new proxy. What evidence supports a timer mismatch?**

Hint — Check each leg’s last traffic and closure times.

**Solution**  Compare proxy idle policy, application heartbeat interval, observed packets and reason logs. Align approved timers, then test idle periods longer than the former cutoff and confirm sequence continuity.

### Further reading

- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-19-51"></a>

## 19.51–57  Latency budgets, loss and packet size

A 1 Gbit/s link carries only 100 Mbit/s on average, yet opening bursts create delays. Look at queueing and packet rate on short intervals.

### How do bandwidth and latency interact?

**Syllabus**  19.51  Network latency · 19.52  Jitter · 19.53  Bandwidth · 19.54  Throughput

Latency includes propagation, serialization, processing and queueing. Jitter measures variation in delay, so name the statistic used. Bandwidth is available bit rate. Throughput is delivered rate and goodput counts useful payload after overhead and retransmission. Sending 1,500 bytes at 1 Gbit/s requires about 12 microseconds of serialization ignoring additional framing. A 1 MB queue ahead adds roughly 8 ms at the same rate.

Use synchronized points for one-way measurement or measure round trip with a monotonic local clock. A round trip divided by two assumes symmetry. Compare percentiles, sample counts and market phase. Correlated bursts can dominate client experience while average utilization remains low.

**Interview follow-up**  Can you add median network time and p99 processing time to get p99 end-to-end?

No. Quantiles of separate distributions do not compose that way. Trace the same events and compute the end-to-end distribution.

### Why do small requests succeed while larger ones stall?

**Syllabus**  19.55  Packet loss · 19.56  MTU · 19.57  Fragmentation

Loss can trigger TCP retransmission and in-order delay or a UDP sequence hole. The maximum transmission unit (MTU) limits the IP packet size carried by a link. A tunnel can reduce effective path MTU. With a 1,500-byte IP MTU and ordinary 20-byte IPv4 and 8-byte UDP headers, the largest unfragmented UDP payload is 1,472 bytes. Options, IPv6 headers and encapsulation change the budget.

IPv4 can fragment when allowed. IPv6 routers do not fragment forwarded packets and senders must account for path size. Losing one fragment can invalidate the entire datagram. If required size feedback is lost, larger transfers may stall. Compare known payload sizes and approved path telemetry before adjusting the sender.

**Fragmentation**  A tunnel reduces the available payload size. Large packets can fail where small probes pass. Check the effective path MTU and negotiated TCP segment size using approved evidence. IPv6 routers do not fragment forwarded packets. Path MTU discovery relies on appropriate feedback, and the sender must adapt packet size.

**Interview follow-up**  How do you distinguish receive overload from upstream loss?

Compare redundant receivers, source sequences, interface drops, kernel socket overflow and consumer backlog for the same interval. Packet capture itself can drop under load.

### Quick revision

Quantify rates and units. Separate propagation from queueing and packet-size effects.

### Solved practice

**Traffic arrives at 1.4 Gbit/s for 10 ms into a 1 Gbit/s egress. Estimate excess bytes and drain time after arrivals stop.**

Hint — Use excess rate times burst duration.

**Solution**  0.4 Gbit/s for 0.01 s produces 4 Mbits, or 500,000 bytes. At 1 Gbit/s it drains in 4 ms if the queue can hold it. A smaller queue loses traffic.

**A 25 ms round trip permits 250,000 bytes in flight. Estimate the window-limited throughput.**

Hint — Divide bytes by seconds before converting to bits.

**Solution**  250,000/0.025 is 10 million bytes per second or 80 Mbit/s. This is an upper bound from the window alone, before other flow and congestion constraints.

### Five-stage interview · A larger link does not cure tail latency

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. What distinguishes bandwidth from observed order latency?

Bandwidth is a capacity rate. A request also pays serialization, propagation, queueing, protocol and application time. Specify direction, message size, warm or new connection and the percentile before comparing paths.

#### 2. How long does 1,500 bytes take on a 100 Mbit/s link?

Multiply by eight and divide 12,000 bits by 100 million bits per second. Serialization is 120 microseconds before framing overhead. A 1 Gbit/s link reduces it to 12 microseconds. This saves 108 microseconds per such transmission, far below a 20 ms spike.

#### 3. What window can sustain 100 Mbit/s over a 40 ms round trip?

The bandwidth-delay product is 4 million bits or 500,000 bytes. With only 64,000 bytes in flight, the simple window bound is 1.6 MB/s, about 12.8 Mbit/s. Loss, congestion control and application pacing can lower this further.

#### 4. How do you separate a queued request from network loss?

Join send, receive and application timestamps by request ID. Use monotonic local durations, bound cross-host clock error and compare retransmissions, socket queues and worker wait. If the receiver processes 18 ms after arrival, the link cannot explain that interval.

#### 5. Would batching reduce the slowest acknowledgment?

It can cut syscall overhead and improve throughput under load. Low-rate traffic may wait for a batch to fill. Compare capped batch age and size under quiet and burst tests, tracking p50, p99, loss and oldest unacknowledged order together.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IETF / UDP usage guidelines](https://www.rfc-editor.org/rfc/rfc8085.html)
- [IETF / IPv6](https://www.rfc-editor.org/rfc/rfc8200.html)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="ch-19-58"></a>

## 19.58–64  Interpreting connection errors and trace evidence

Use recorded or authorized diagnostic evidence. The same phrase “network issue” can describe a lookup error, explicit refusal, vanished connection or application delay.

### How do you distinguish timeout, refusal, reset and broken pipe?

**Syllabus**  19.58  Network timeouts · 19.59  Connection refused · 19.60  Connection reset · 19.61  Broken pipe · 19.62  DNS resolution failures

| Observation | Evidence to request | Business implication |
|---|---|---|
| Resolution fails | Exact name, resolver, record type, reply code and cache age | A new connection may never have started |
| Connect times out | Selected destination, elapsed budget, retransmission and policy evidence | No timely completion. Silent drop, path loss and congestion remain possible |
| Connection refused | Immediate transport refusal, often a reset in response to SYN | Check intended listener, binding and active reject policy |
| Established connection resets | Direction and time of reset, proxy and process logs | Previously sent bytes may already have produced a business effect |
| Broken pipe on write | Earlier EOF or socket error, local send state | Write cannot proceed normally. Check what earlier data was accepted |

A read timeout after a request differs from a connect timeout. It leaves the remote result uncertain. Preserve the request key and check peer records. Never infer an absent order merely from a local exception.

**Interview follow-up**  Can a reset identify exactly which application failed?

No. A peer, intermediary or local stack can trigger termination. Compare both ends and transport-terminating hops before assigning cause.

### How would you interpret a short authorized trace?

**Syllabus**  19.63  Packet capture interpretation in authorized environments · 19.64  Network troubleshooting tools

Use the resolver’s answer, local route and socket tables, application timings and an approved minimal packet summary. ss can show pending data and state. ip shows local addressing and route selection. dig covers DNS questions. curl can time an authorized HTTP health check. In an existing Wireshark or tcpdump summary, locate the correct connection and compare sequence ranges, acknowledgements, retransmits, windows and resets. Account for offloading, capture drops and clock skew.

~~~text
0 ms   client SYN
3 ms   peer SYN ACK
4 ms   client ACK
8 ms   client data 120 bytes
11 ms  peer ACK of 120 bytes
510 ms client application deadline
~~~

The transport handshake is short and the peer TCP stack acknowledged bytes. Nothing proves business processing or the cause of the missing response. Compare gateway queue, proxy upstream duration, engine logs and any independent execution copy. Protect traces as sensitive material.

**Interview follow-up**  Which single follow-up is most valuable?

Ask whether the durable client request ID was recorded at the authoritative order service and which event followed it.

### Quick revision

Classify by stage and time. State both what the trace establishes and which hypotheses remain open.

### Solved practice

**The client times out at 510 ms. A drop copy reports a fill at 650 ms. Should the desk resubmit?**

Hint — The response path and execution path differ.

**Solution**  No. Reconcile the fill against the original request, remaining quantity and any pending cancel. Restore missing report delivery and explain the late response separately.

### Further reading

- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / DNS concepts](https://www.rfc-editor.org/rfc/rfc1034.html)
- [curl / Command options](https://curl.se/docs/manpage.html)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-19-65"></a>

## 19.65–67  FIX outages, multicast loss and latency engineering

A busy morning produces two alarms. Broker orders stop acknowledging and a display misses prices. Resist treating simultaneous symptoms as one proven cause.

### How would you handle a FIX connection loss after send?

**Syllabus**  19.65  FIX connectivity case studies

At 09:30:01 order C17 leaves the local session. A reset follows before the ExecutionReport. Stop automatic resubmission, preserve the outbound message and last inbound sequence, identify potentially live orders and inform trading control. Compare independent broker or drop-copy evidence. Establish a single active session owner and recover the agreed sequence range. Apply replayed effects once. If a fill occurred, reconcile quantity, position and allocation before enabling normal flow.

**Interview follow-up**  What if a new TCP connection appears healthy?

Check Logon acceptance, inbound and outbound sequence agreement, test-request behavior, store ownership and business state. A healthy new socket cannot resolve the old order by itself.

### Where would you look for a multicast gap on one host?

**Syllabus**  19.66  Market data multicast case studies

A and B streams on host H miss sequences 90–95 while another receiver has both. Start near H’s shared path. Compare interface drops, ring overflow, socket receive errors, CPU affinity, consumer pauses and application queue age. Recover the authoritative range or install a snapshot and replay subsequent contiguous events. Validate instrument state against an independent source. If every receiver misses the same data, inspect publisher and shared distribution evidence.

**Interview follow-up**  Why can two redundant lines fail on the same host?

They may share a receive queue, CPU, process, switch or storage dependency. Measure independence through the full ingest path.

### Which changes lower latency without compromising recovery?

**Syllabus**  19.67  Low-latency trading infrastructure

Map timestamped boundaries from network interface to parser, risk decision, journal, routing and reply. Consider co-location for propagation, CPU and memory locality, receive queue placement, reduced allocations, efficient message batching and bounded queues. Busy polling can trade dedicated CPU for wakeup latency. Interrupt coalescing can reduce overhead yet delay sparse events. Evaluate one change at a time under representative bursts.

Measure p50, p99, p99.9, worst interval, drops, cost per message and recovery time. Generate input at the intended rate even while the system stalls so the test records missed work. Reconcile identifiers and verify controls and failover after any tuning.

**Interview follow-up**  How would you explain your own role in an interview?

Use a real incident you can substantiate. Separate evidence you collected, decisions you owned, changes approved by others and the metric proving recovery. Use this case only as a hypothetical.

### Quick revision

Protect live orders and mark uncertain prices stale. Tune latency only after preserving correctness and recovery.

### Solved practice

**After tuning, median latency falls from 60 to 35 microseconds, p99 rises from 300 to 900 and gaps appear. Would you ship?**

Hint — Check the stated service objective and correctness gate.

**Solution**  Hold the change. Gap-free recovery and tail targets are unmet. Reproduce the burst, isolate scheduling and queue behavior and compare on the same input before reconsidering.

### Further reading

- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

### Mock interview • The missing acknowledgement

K17’s request bytes and the gateway’s TCP ACK are visible at the client-facing capture point by 4 ms. The gateway queued the response at 27 ms. A same-host monotonic trace shows its congested response worker first wrote at 780 ms. The proxy’s client deadline was 500 ms.

#### Scenario • Where was the observed delay and what can the packet trace establish?

The measured queue-to-first-write interval is 753 ms. The first write began 280 ms after the deadline. The early TCP acknowledgement establishes receipt of request bytes at that transport endpoint. It does not establish execution or delivery of an application reply. I would correlate the same request at the proxy, verify clock domains and compare partition 3 dequeue spans with normal traffic. This supports a local response delay without claiming there were no other faults.

**Follow-up**  Why can the earlier CPU evidence and the confirmed broker fills coexist?

Outbound dispatch and client response delivery can use different work queues. A fast dispatch can create live exposure while a saturated response worker leaves the caller uncertain.
