# SDK & Contracts

- A **contract** is a typed unit of work (request/response/event) implemented by an extension.
- The **extension manifest** declares:
  - `fulfills`: contracts this extension implements
  - `uses`: other contracts it may call (permission model)

**Why contracts?**
- Standard shapes for interop across operators/devices  
- Clear permissions & isolation between extensions  
- Hot‑swap implementations without changing app code

**IEC (Inter‑Extension Communication)**
- Extensions register processors for the contracts they fulfill
- Gateway routes messages based on the manifest map
