# Ripple (Firebolt Gateway)

> **Open‑source, Rust‑based application gateway for RDK video devices** — discover, launch, and manage apps via the Firebolt API, with a modular extension model.

**Repo:** https://github.com/rdkcentral/Ripple  
**Docs (RDK Wiki):** https://wiki.rdkcentral.com/display/RDK/Ripple

---

## Quick links
- **Start here** → [[Getting Started]] · [[Developer Setup]]  
- **Architecture** → [[Architecture]] · [[SDK & Contracts]] · [[Manifests]] · [[Brokers & Rules (jq)]]  
- **Operate** → [[Debugging]] · [[Troubleshooting]] · [[FAQ]]  
- **Project** → [[Release Notes]] · [[Roadmap]] · [[Contributing]]

---

## What is Ripple?
Ripple is the Firebolt® gateway for RDK‑V. It’s written in Rust, loads dynamic extensions, and exposes a standardized API layer to apps. The gateway routes requests to providers (Thunder plugins, HTTP/WS services) through pluggable **brokers**.

**Highlights**
- ✅ **Rust, no runtime**: small footprint, memory‑safe
- 🧩 **Extensible**: load device/operator‑specific extensions
- 🔌 **Brokers**: Thunder (default), WebSocket, HTTP
- ⚙️ **Config‑driven**: device/app/extension manifests
- 🔒 **Capabilities & grants**: privacy‑aware API surface

> Tagline: _“let’s ripple better”_

---

## Screenshots / Diagrams
See [[Architecture]] for Mermaid diagrams. Add device‑specific images in `images/`.
