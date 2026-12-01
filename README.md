# Scenario 2: Application Gateway Private Link + Azure Firewall

**Same source IP, one shared egress policy.** Two isolated Azure VNets with overlapping address ranges reached the internet through one Azure Firewall. Application Gateway identified the originating VNet through Private Link; Firewall enforced one shared allowlist but could not attribute individual decisions to either VNet.

## Architecture overview

```mermaid
flowchart LR
    subgraph A["Isolated VNet A"]
        CA["Client A"] --> EA["Private Endpoint A"]
    end
    subgraph B["Isolated VNet B: same address range"]
        CB["Client B: same source IP"] --> EB["Private Endpoint B"]
    end
    subgraph HUB["Shared hub"]
        AG["Application Gateway Standard_v2<br/>Native Private Link and private TCP listener"]
        FW["Azure Firewall Standard<br/>Explicit proxy"]
        AG -->|"Relays HTTP CONNECT over TCP"| FW
    end
    EA -->|"Approved connection A"| AG
    EB -->|"Approved connection B"| AG
    FW -->|"Shared hostname allowlist"| WEB["Internet"]
```

The spokes were not peered. Workloads reached the explicit proxy through their local Private Endpoint; the design does not provide transparent internet egress.

## From VNet to Firewall policy and logs

```mermaid
flowchart TB
    A["VNet A / approved endpoint A"] --> AG["Shared TCP listener"]
    B["VNet B / approved endpoint B"] --> AG
    AG -.-> AL["Gateway access log: LinkID A or B<br/>Maps to the approved endpoint and its VNet"]
    AG -->|"New TCP connection from a gateway instance"| FW["Firewall applies one shared policy"]
    FW -.-> FL["Firewall log: gateway source, destination and action<br/>No original client IP or LinkID"]
```

The TCP listener's legacy `AzureDiagnostics` access records contained `linkId_d`, which maps to the approved private endpoint connection. The resource-specific `AGWAccessLogs` records in this lab did not retain the ID. Neither log mode provided a populated backend source port for the tested TCP listener. The logged `clientPort_d` is the frontend client port, not the gateway-to-Firewall port. The [Firewall application-rule schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azfwapplicationrule) records the gateway-side `SourceIp` and `SourcePort`, FQDN and decision; it has no LinkID or raw PROXY header to parse. Time and destination alone do not reliably join concurrent requests.

## Observed results

| Origin | `example.com` through the proxy | Unapproved hostnames | Direct HTTPS |
|---|---|---|---|
| VNet A | Allowed | Denied | Blocked |
| VNet B | Allowed | Denied | Blocked |

Both spokes received a certificate-verified HTTP 200 from the allowed origin. The test confirmed both named and default denies. A Premium rule with TLS inspection enabled did not decrypt HTTPS inside explicit CONNECT in this test and did not add VNet identity to the Firewall logs.

## TLS, mTLS and caller identity

The working path is plaintext CONNECT to the proxy, then TLS from the client to the origin inside the tunnel. A gateway TLS listener with [strict mTLS](https://learn.microsoft.com/en-us/azure/application-gateway/mutual-authentication-overview) can authenticate callers using an HTTPS proxy, but the gateway still opens a separate backend connection to Firewall. That native mTLS path was not tested end to end. App Gateway's HTTP(S) Private Link header is not emitted by a TCP/TLS listener.

An isolated TCP-fixture test sent a TLS ClientHello from each spoke. Enabling [Layer 4 client IP preservation](https://learn.microsoft.com/en-us/azure/application-gateway/proxy-protocol-header) prepended PROXY v1 with the same overlapping client IP and different client source ports, but no LinkID. It did not change the socket source seen by the backend. In the follow-up with Azure Firewall Premium as the actual backend, both spokes received CONNECT 400 with PROXY v1 enabled, even for an allowed origin. The baseline with PROXY v1 disabled returned CONNECT 200 and a certificate-verified origin HTTP 200; the named deny returned CONNECT 470. The four baseline Firewall rule records showed one gateway-side source address and no TLS inspection.

A useful enhancement would carry a service-authenticated Private Link ID to Firewall for policy and logging, or expose a common backend flow ID for audit correlation alone.

**When to use it:** This fits a common allowlist with VNet attribution at the gateway. If Firewall must apply different policies by spoke, evaluate separate gateways in distinct hub subnets feeding one shared Firewall. That variant was not tested here.

References: [Application Gateway Private Link](https://learn.microsoft.com/en-us/azure/application-gateway/private-link), [TCP/TLS proxy](https://learn.microsoft.com/en-us/azure/application-gateway/tcp-tls-proxy-overview), and [Azure Firewall explicit proxy](https://learn.microsoft.com/en-us/azure/firewall/explicit-proxy).
