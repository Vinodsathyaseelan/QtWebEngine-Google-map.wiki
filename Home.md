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
Ripple is a modular Firebolt® gateway serve as the central access point for Firebolt Apps to use Firebolt APIs and Services. It’s written in Rust, accept handshake request with services, and exposes a standardized API layer to apps. Services are independently deployable, systemd-based components that provide specific Firebolt public or private API functionalities. The gateway routes requests to providers (Thunder plugins, HTTP/WS services) through pluggable **brokers**.

**Highlights**
- **Rust, no runtime**: small footprint, memory‑safe
- **Extensible**: load device/operator‑specific extensions
- **Brokers**: Thunder (default), WebSocket, HTTP
- **Config‑driven**: device/app/extension manifests
- **Capabilities & grants**: privacy‑aware API surface

> Tagline: _“let’s ripple better”_

---

## Screenshots / Diagrams
See [[Architecture]] for Mermaid diagrams. Add device‑specific images in `images/`.
