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

The gateway's `AzureDiagnostics` records contained distinct LinkIDs, which map to the approved endpoint connections. In the retest, `AGWAccessLogs` did not retain LinkID. Neither gateway log mode provided the outbound source port needed to match a gateway session to an individual Firewall decision.

## Observed results

| Origin | `example.com` through the proxy | Unapproved hostnames | Direct HTTPS |
|---|---|---|---|
| VNet A | Allowed | Denied | Blocked |
| VNet B | Allowed | Denied | Blocked |

Both spokes received a certificate-verified HTTP 200 from the allowed origin. The test confirmed both named and default denies. A Premium rule with TLS inspection enabled did not decrypt HTTPS inside explicit CONNECT in this test and did not add VNet identity to the Firewall logs.

**When to use it:** This fits a common allowlist with VNet attribution at the gateway. If Firewall must apply different policies by spoke, evaluate separate gateways in distinct hub subnets feeding one shared Firewall. That variant was not tested here.

References: [Application Gateway Private Link](https://learn.microsoft.com/en-us/azure/application-gateway/private-link), [TCP/TLS proxy](https://learn.microsoft.com/en-us/azure/application-gateway/tcp-tls-proxy-overview), and [Azure Firewall explicit proxy](https://learn.microsoft.com/en-us/azure/firewall/explicit-proxy).
