# Architecture

Ripple sits between Firebolt apps and platform providers, translating API calls and enforcing capabilities and grants.

```mermaid
flowchart LR
  subgraph Apps
    A1[Firebolt App 1]
    A2[Firebolt App 2]
  end

  A1 -- JSON-RPC/WS --> G[ Ripple (Gateway) ]
  A2 -- JSON-RPC/WS --> G

  subgraph Brokers
    B1[Thunder]
    B2[WebSocket]
    B3[HTTP]
  end

  G <--> B1
  G <--> B2
  G <--> B3

  subgraph Providers
    P1[Thunder Plugins]
    P2[Internal WS Services]
    P3[Backend HTTP APIs]
  end

  B1 <--> P1
  B2 <--> P2
  B3 <--> P3
```

## Runtime pieces
- **Gateway Main**: starts services, loads extensions
- **Extensions**: device/operator logic implementing **contracts**
- **IEC**: inter‑extension comms via typed requests/events
- **Manifests**: bootstrap configs (device, app library, extension list)

See also: [[SDK & Contracts]], [[Manifests]], [[Brokers & Rules (jq)]].
