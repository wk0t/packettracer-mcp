<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="Packet Tracer MCP — 87 tools for Cisco Packet Tracer" src="docs/assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Tests](https://img.shields.io/github/actions/workflow/status/wk0t/packettracer-mcp/tests.yml?style=flat-square&labelColor=0d1117&label=tests)](https://github.com/wk0t/packettracer-mcp/actions/workflows/tests.yml)
[![Tools](https://img.shields.io/badge/MCP%20tools-87-0d1117?style=flat-square&labelColor=0d1117&color=14b8a6)](docs/tools.md)
[![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.0.1-0d1117?style=flat-square&labelColor=0d1117&color=38bdf8)](#first-run)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0d1117?style=flat-square&labelColor=0d1117&color=64748b)](#limits-and-help)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e)](LICENSE)

<p>
  <a href="#architecture">Architecture</a> &nbsp;&middot;&nbsp;
  <a href="#first-run">First Run</a> &nbsp;&middot;&nbsp;
  <a href="#capabilities">Capabilities</a> &nbsp;&middot;&nbsp;
  <a href="#complete-a-lab">Lab Workflow</a> &nbsp;&middot;&nbsp;
  <a href="#documentation">Docs</a> &nbsp;&middot;&nbsp;
  <a href="#limits-and-help">Limits</a>
</p>

</div>

---

A local **Model Context Protocol (MCP)** server exposing **87 tools** for **Cisco Packet Tracer**: build topologies, push IOS configuration, verify connectivity, parse course assignments, and work safely on `.pkt` / `.pka` activities.

Validated on **Windows x64 with Cisco Packet Tracer 9.0.1**. Compatible with any MCP client supporting local `stdio` servers.

## Architecture

```mermaid
flowchart LR
    CLIENT["MCP Client\n(Claude, Codex, IDE...)"] <-->|stdio JSON-RPC| SRV["server.py\n87 MCP Tools"]
    SRV <-->|IPC :39000| PKT["pktctl 0.2.2\nNative Engine"]
    SRV -.->|Scoped controls| UI["windows_ui.py\nWindow Inspect / Capture"]
    SRV <-->|Read / Copy / Report| CW["coursework.py\nPDF · DOCX · Backups"]
    PKT <--> PT["Cisco Packet Tracer 9.0.1"]
```

## First Run

### 1. Install

Install **Cisco Packet Tracer 9.0.1** and [**uv**](https://docs.astral.sh/uv/getting-started/installation/), then run in PowerShell:

```powershell
git clone https://github.com/wk0t/packettracer-mcp.git
cd packettracer-mcp
.\install.ps1
```

Default install path: `%LOCALAPPDATA%\PacketTracerMCP`. The installer sets up Python, pinned dependencies, the verified native engine (`pktctl`), and local configuration. Existing IPC credentials are preserved and client settings are left for you to merge.

> See [`docs/installation.md`](docs/installation.md) for ZIP download, prerequisite checks, custom directories, cached archives, and expected output.

### 2. Register in Cisco Packet Tracer

1. Open **Extensions &rarr; IPC &rarr; Configure Apps &rarr; Add** and select `<installation directory>\registration\packettracer-mcp.pta`.
2. Enable listening on port **`39000`** under **Extensions &rarr; IPC &rarr; Options**.
3. Quit Packet Tracer normally once to save the registration, then reopen it and finish any Cisco sign-in.

This step is required once per set of IPC credentials ([detailed steps](docs/installation.md#register-in-cisco)).

### 3. Connect and Verify

Open `<installation directory>\mcp-config.json`, manually merge its `packettracer` entry into your MCP client's local configuration (preserving other servers), and reload.

- **Tool discovery**: expect **87 tools**.
- **Health check**: call `status` — expect `connected: true` and the Packet Tracer version.
- **CLI check**: verify directly from PowerShell via the [installation check](docs/validation.md#check-an-installed-connector).

Try a safe read-only first prompt:

> *Check Packet Tracer's connection, then list the devices and links in the open network. Do not make changes.*

## Capabilities

| Area | What you can do |
| :--- | :--- |
| **Topology** | Create and move devices, connect cables, inspect ports, and install modules |
| **Configuration** | Apply IOS commands, IPv4/IPv6 addressing, wireless settings, and server services |
| **Verification** | Inspect command output, `ping`, `traceroute`, routing state, and simulation events |
| **Activities (`.pka`)** | Read `.pka` instructions and accessible assessment results; save safe working copies |
| **Course files** | Read PDF, DOCX, and text assignments; plan VLSM; create backups and structured reports |
| **Cisco interface** | Inspect and capture Cisco windows; click, type, send keys, drag, and scroll |
| **Advanced IPC** | Explore the Cisco IPC API with `describe_ipc`, then invoke methods via `call_ipc` |

> Full signatures, arguments, and constraints are documented in [`docs/tools.md`](docs/tools.md). Workflow instructions are injected at MCP initialization; an optional standalone [`SKILL.md`](SKILL.md) is also included.

## Complete a Lab

Recommended 5-step workflow preserving original assignment files:

| Step | Tools | Goal |
| :--- | :--- | :--- |
| **1. Read assignment** | `tp_lister` &rarr; `tp_lire` | Locate the lab and read in full (continuing from `next_offset`) |
| **2. Isolate copy** | `tp_preparer` &rarr; `open_network` | Create a working copy and open its `working_file` |
| **3. Inspect first** | topology / port tools | Review instructions, devices, ports, and links before editing |
| **4. Configure &amp; verify** | IOS tools &rarr; `fast_forward` | Apply changes, inspect `completed` / command output, converge protocols, verify connectivity |
| **5. Save &amp; report** | `save_network` &rarr; `tp_rapport` | Save output and log evidence keeping passed, failed, and unavailable checks distinct |

- **Originals** default to `%USERPROFILE%\Downloads`.
- **Working copies, backups, and reports** default to `%USERPROFILE%\Documents\PacketTracer-TP`.
- Wrapped open/new calls back up the current network; wrapped saves back up existing outputs.

## Repository Layout

```text
server.py              MCP stdio server entrypoint (87 tools)
coursework.py          Assignment reader (PDF/DOCX/TXT), VLSM helper, backups & reports
windows_ui.py          Scoped Windows UI inspection and control helpers
doctor.py              Environment & IPC diagnostics
install.ps1 / .py      Local installer (%LOCALAPPDATA%\PacketTracerMCP)
SKILL.md               Optional reusable agent workflow skill
docs/                  Installation, tool reference, schemas, configuration, validation
tests/                 Offline pytest suite + live smoke/E2E scripts
```

## Documentation

- [`docs/installation.md`](docs/installation.md) — full setup, custom paths, and Cisco IPC registration
- [`docs/tools.md`](docs/tools.md) — complete reference for all 87 tools ([`docs/tool-schemas.json`](docs/tool-schemas.json))
- [`docs/configuration.md`](docs/configuration.md) — configuration options and troubleshooting
- [`docs/validation.md`](docs/validation.md) — installation checks and test suite

## Limits and Help

- Validated on **Windows x64** with **Cisco Packet Tracer 9.0.1**.
- Some actions require visible Cisco windows with proper focus; Cisco sign-in may require manual input.
- Certain operations that rewrite `.pkt` snapshots are unavailable on `.pka` activities; protected assessments may require the author's password.
- Document extraction does not perform OCR or interpret diagrams.
- A successful tool call does not by itself prove a network check passed — always inspect the returned result.

> [!CAUTION]
> Keep generated `settings.json` and `.pta` IPC credentials private and out of version control.

## License

[MIT](LICENSE). The native engine is [**pktctl 0.2.2**](https://github.com/TantiE100/pktctl/releases/tag/v0.2.2), maintained by Santi E.; checksum and license details are documented in [`THIRD_PARTY.md`](THIRD_PARTY.md). Cisco Packet Tracer is installed separately and is not redistributed. Unofficial integration, not endorsed by Cisco.
