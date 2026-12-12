<div align="center">

<img src="./assets/whale-banner.svg" alt="PhilipusDitus — Software Engineer & Roblox Systems Developer" width="100%" />

<br /><br />

**PhilipusDitus** — Software Engineer working with `C# / .NET`, `SQL Server`, and `Vue / PrimeVue`, and Roblox Developer with `7+ years` building server-authoritative `Luau` systems. Founder at **ATLAS**, previously built the **Fury Tank System** at **Tridon**.

<br />

<img src="https://img.shields.io/badge/Founder-ATLAS-3a5e88?style=flat-square&labelColor=0d1620" alt="Founder at ATLAS" />
<img src="https://img.shields.io/badge/Luau-7%2B%20Years-4b6a7c?style=flat-square&labelColor=0d1620" alt="Luau 7+ Years" />
<img src="https://img.shields.io/badge/Stack-C%23%20%2F%20.NET%20%26%20SQL%20Server-5c2d91?style=flat-square&labelColor=0d1620" alt="C# / .NET & SQL Server" />
<img src="https://img.shields.io/badge/Edge-Cloudflare%20Workers%20%26%20TS-b8863b?style=flat-square&labelColor=0d1620" alt="Cloudflare Workers & TypeScript" />

</div>

---

## Focus Areas

<table>
  <tr>
    <td width="50%" valign="top">

### Enterprise & Edge Engineering
* **Production Backends & Web Apps:** Designing and optimizing backend services in **C# / .NET** with **SQL Server**, paired with frontends in **Vue**, **PrimeVue**, **JavaScript**, and **Vite** for professional and private client work.
* **Edge & Mobile Tooling:** Shipping edge APIs, operator consoles, and mobile tools with **TypeScript**, **React**, **Cloudflare Workers / D1 / KV**, and **Kotlin / Jetpack Compose**.

    </td>
    <td width="50%" valign="top">

### Roblox Systems & Security Tooling
* **Server-Authoritative Luau:** **7+ years** of Roblox Studio engineering focused on scalable, performance-driven **Luau** architecture, custom Studio plugins, **VFX**, responsive UI, and built assets.
* **Commercial Protection Pipeline:** Building and running an in-house **Lua/Luau obfuscation** and **fail-closed licensing** stack for commercial Roblox products.

    </td>
  </tr>
</table>

---

## ATLAS Ecosystem

```mermaid
flowchart LR
    OBS["Obsidian<br/>Lua/Luau AST Obfuscator<br/>(6 RBX Tiers · EncryptDispatch)"]
    SEN["Sentinel<br/>MBT / IFV Tank Chassis<br/>(Behavior Trees · Ballistics)"]
    JAN["ATLAS Janus<br/>Luau Gate Engine<br/>(Whitelist:Gate · GuardRemote)"]
    CF[("Cloudflare Worker + D1 + KV<br/>License API & Rate Limiter")]
    CON["Operator Console<br/>React 18 · TypeScript · Vite"]
    BOT["Discord Control Plane<br/>Ed25519 Slash Commands"]

    OBS -->|"Protects"| JAN
    SEN -->|"Gated End-to-End"| JAN
    JAN <-->|"HMAC-SHA256 v2"| CF
    CON <-->|"Bearer REST API"| CF
    BOT <-->|"Ed25519 & Webhooks"| CF

    classDef core fill:#0d1620,stroke:#5f87a8,stroke-width:1.5px,color:#e4edf2;
    classDef edge fill:#142230,stroke:#cbb17a,stroke-width:2px,color:#f2f6f9;
    class OBS,SEN,JAN,CON,BOT core;
    class CF edge;
```

### ATLAS Janus — Fail-Closed Roblox Licensing System
`Luau` · `TypeScript` · `Cloudflare Workers` · `D1 (SQLite)` · `KV` · `React 18` · `HMAC-SHA256`

Server-authoritative license gating for commercial Roblox products (`Bootstrap`, `LicenseState`, `Whitelist:Gate`, `Whitelist:GuardRemote`, `Whitelist:Check`). Strictly **fail-closed** by design: missing, expired, or revoked licenses, timeouts, unreachable backends, or tampered modules terminate execution with no soft-fail or demo fallback.

* **Backend & Protocol:** A **Cloudflare Worker + D1 + KV** API verifying **HMAC-SHA256** signed game-server requests (including signature v2 coverage of per-product version maps) with fail-closed D1 per-IP and per-creator rate limiting.
* **Control Surfaces:** An **Ed25519-verified Discord slash-command** control plane for day-to-day operations alongside a **React 18 + TypeScript + Vite** operator console for bulk license, product, and startup management with CSV export and live stats.
* **Verification & Licensing:** Tested with 39 SQL assertions against real SQLite; shipped obfuscated via **Obsidian** under the source-available **ATLAS Janus License**.

---

### Obsidian — Roblox-Focused Lua/Luau Obfuscator
`Lua 5.1 / Luau` · `AST Pipeline` · `Custom VM` · `wasmoon` · `MCP`

Built on [Prometheus](https://github.com/prometheus-lua/Prometheus) by *levno-710 / Elias Oelschner* (MIT) and extended into a Roblox Luau protector via a pure-Lua AST pipeline (`tokenize → Lua 5.1/Luau parse → transform → anti-shadowing rename → unparse`).

* **10 Presets (6 RBX Tiers):** Spans from `FeatherRBX` (~1.2× runtime, no VM, entangled strings + flattening) and size-first `CompactRBX` (~1.3×) through `LiteRBX`, `WeakRBX`, `MediumRBX`, and `StrongRBX`.
* **Protection Passes:** Custom bytecode virtualization (`Vmify` with `mixed` / `tree` / `linear` dispatch and decoy `JunkBlocks`), compile-time affine-bijection `EncryptDispatch` (`f(N) = N·K + C`, zero runtime cost), hash-chained and opt-in per-use-site (`onsite`) string decryption, capability-gated Roblox-safe `AntiTamper`, watermark tripwires, and size-guarded `CompressOutput`.
* **Tooling & QA:** Shared core powering a binary-safe **CLI**, an in-browser **React + Vite + wasmoon** UI, and an **MCP server** — verified by a Lune real-Luau regression pass and an automated attacker-probe resistance suite.

---

### Sentinel — Military Tank Chassis
`Luau` · `Behavior Trees` · `Ballistics` · `ATLAS Janus`

A data-driven MBT/IFV vehicle chassis supporting multiple vehicle variants from a single codebase, featuring a custom **AI behavior-tree library**, **ballistics simulation**, and server-authoritative networking — gated end-to-end by **ATLAS Janus**.

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages & Runtimes** | `C#` · `.NET` · `Luau` · `Lua` · `TypeScript` · `JavaScript` · `Kotlin` · `Node.js` |
| **Frontend & Mobile** | `Vue` · `PrimeVue` · `React` · `Vite` · `Jetpack Compose` · `HTML5` |
| **Data, Edge & Roblox** | `SQL Server` · `Cloudflare Workers` · `Cloudflare D1` · `Cloudflare KV` · `Roblox Studio` · `GitLab` · `Swagger` |

---

<div align="center">

**ATLAS** · [PhilipusDitus](https://github.com/Fleckensalze)

</div>
