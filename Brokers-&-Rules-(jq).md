# Brokers & Rules (jq)

## Brokers
Ripple uses **brokers** to talk to providers:
- **Thunder** (default)
- **WebSocket**
- **HTTP**

Authentication can be enforced per endpoint (e.g., bearer tokens injected via headers or query).

## Rules engine (jq)
Many Thunder↔︎Firebolt translations are simple JSON shape changes. Use **jq** filters to transform requests, responses, and events near the broker boundary.

### Example ideas
- **Time zone mapping**: map a Firebolt method to a Thunder API and extract the `.timezone` field from the response.
- **Secure storage get/set**: remap fields to include `namespace` (e.g., `$context.appId`) and coerce success responses to `null` or to a structured error.

> Store jq rules in a config section associated with a brokered endpoint, and reference by API name. Keep them versioned alongside manifests.
