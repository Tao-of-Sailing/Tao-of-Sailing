<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banners/banner-profile-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banners/banner-profile-light.png" />
    <img alt="航道 Tao.S · Light on the helm, moving with the wind." src="./assets/banners/banner-profile-light.png" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Tao-of-Sailing/rea-video-free"><img src="https://img.shields.io/badge/Skill-rea--video--free-5C95A8?style=flat-square&labelColor=1D2F38" alt="rea-video-free" /></a>
  <a href="https://github.com/Tao-of-Sailing/standalone-doc-skill"><img src="https://img.shields.io/badge/Skill-standalone--doc--skill-5C95A8?style=flat-square&labelColor=1D2F38" alt="standalone-doc-skill" /></a>
  <a href="https://github.com/Tao-of-Sailing/pump-phm-simulator-demo"><img src="https://img.shields.io/badge/Demo-pump--phm--simulator--demo-5C95A8?style=flat-square&labelColor=1D2F38" alt="pump-phm-simulator-demo" /></a>
  <a href="https://github.com/Tao-of-Sailing/Sail-Pointer"><img src="https://img.shields.io/badge/macOS-Sail--Pointer-5C95A8?style=flat-square&labelColor=1D2F38" alt="Sail-Pointer" /></a>
  <a href="https://github.com/Tao-of-Sailing/god-coding"><img src="https://img.shields.io/badge/Skill-god--coding-5C95A8?style=flat-square&labelColor=1D2F38" alt="god-coding" /></a>
  <a href="https://github.com/Tao-of-Sailing/file-time-machine"><img src="https://img.shields.io/badge/Desktop-file--time--machine-5C95A8?style=flat-square&labelColor=1D2F38" alt="file-time-machine" /></a>
  <a href="https://github.com/Tao-of-Sailing/quadblocks"><img src="https://img.shields.io/badge/macOS-quadblocks-5C95A8?style=flat-square&labelColor=1D2F38" alt="quadblocks" /></a>
  <a href="https://github.com/Tao-of-Sailing/doc-compression-skill"><img src="https://img.shields.io/badge/Skill-doc--compression--skill-5C95A8?style=flat-square&labelColor=1D2F38" alt="doc-compression-skill" /></a>
  <a href="https://github.com/Tao-of-Sailing/Tao-of-Sailing/discussions"><img src="https://img.shields.io/badge/%E8%88%AA%E9%81%93%20Tao.S-Discussions-C88A3B?style=flat-square&labelColor=1D2F38" alt="Discussions" /></a>
</p>

> **顺风轻舵，自然而为。** · *Light on the helm, moving with the wind.*

---

## About

I am a university teacher, researcher, philosophy reader, and open-source practitioner. **航道 Tao.S** (`Tao-of-Sailing`) is my personal open-source workshop and a lightweight One Person Organization (OPO) growing at an unhurried pace.

The work unfolds along **two parallel tracks**:

- **Open-Source Tools (GitHub):** Local-first Agent Skills, numerically verifiable scientific visualization workflows, and standalone document review methods. Every repository separates end-to-end verified environments from untested boundaries.
- **Essays & Independent Thought (Ongoing):** Notes on natural philosophy, clarity in research, and thoughtful human-AI practice. A dedicated personal site is in preparation and will be linked here once published.

---

## Open-Source Projects

| Project | Focus & Core Capabilities | Honest Scope & Verification Status | License |
| --- | --- | --- | --- |
| [**`rea-video-free`**](https://github.com/Tao-of-Sailing/rea-video-free) | Local-first Agent Skill (`SKILL.md`) pairing `rea-video`, `ManimCE[typst]` + `mpmath` assertions, and `Hypit` to inspect authorized local reference clips, render verified math animations, and assemble multi-track explainer videos with zero paid video-generation APIs. | End-to-end verified on Apple Silicon macOS (NASA SVS 20367 Public Domain recreation + original Fourier epicycles explainer). Linux and Windows scripts are included and await hardware verification. External binaries and voiceover audio are supplied locally by the user. | MIT |
| [**`standalone-doc-skill`**](https://github.com/Tao-of-Sailing/standalone-doc-skill) | Pure-Markdown, zero-runtime-dependency Agent Skill (`v0.7.0`) that revises multi-turn AI chat drafts into readable standalone documents: resolves chat codenames, carry-over terms, orphaned symbols, and conversational residue via a Step 0 Hard-Stop Gate, four fidelity redlines, and context-isolated blind review. | Maintainer self-tested on Antigravity, Codex, Skills CLI (`npx skills` v1.9.1), and ChatGPT Web (respecting the 8,000-char instruction cap; see repo `docs/verification-matrix.md` for `v0.7.0` vs. `v0.5.0` scope). Spec-compatible on Claude Code, Cursor, Gemini CLI, and OpenCode (community verification welcome). | MIT |
| [**`pump-phm-simulator-demo`**](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo) ([Live Demo](https://tao-of-sailing.github.io/pump-phm-simulator-demo/)) | Pure-static WebGL2 interactive 3D teaching simulator (`Three.js r170` bundled locally) for axial piston pump wear, cavitation coupling, and deterministic PHM trends across four synthetic degradation scenarios. Simulation-only; zero build step or external runtime requests. | Verified locally (simulated subpath) and live on GitHub Pages (`1920×1080` desktop & `375×900` mobile across three font sizes, four scenarios, play/pause pressure rule, alarm rewind, 3D controls). Windows `start-windows.bat`, Safari, Firefox, and physical mobile devices await verification. | Apache-2.0 |
| [**`Sail-Pointer`**](https://github.com/Tao-of-Sailing/Sail-Pointer) ([Web Replica](https://tao-of-sailing.github.io/Sail-Pointer/)) | Native macOS (`13.0+`) Swift/AppKit mouse companion & presentation spotlight (`随指而行`, `v2.4.5`) with click-through overlays, 4 animated characters, 15 modifier-key combinations (Highlighter / Laser / Spotlight), and DIY single/12-pose skin workshop. | Verified on Apple Silicon macOS 26.6 (build, logic/resource/AppKit tests, `x86_64` cross-build, interactive browser replica). Intel hardware, older macOS releases, and Windows/Linux await verification/support. Ad-hoc signed pre-release (no Developer ID notarization). | Apache-2.0 *(Brand marks reserved)* |
| [**`god-coding`**](https://github.com/Tao-of-Sailing/god-coding) | Pure-Markdown, zero-dependency Agent Skill (`SKILL.md`, 41 lines) forked from [`snoopy427/bralove-coding`](https://github.com/snoopy427/bralove-coding): a first-person letter arranging seven virtues across Core (Love, Courage, Trust), Horizon (Wisdom, non-binding 100× ideation), and Ground (Practice, Restraint), with a literary English edition in [`docs/letter.en.md`](https://github.com/Tao-of-Sailing/god-coding/blob/main/docs/letter.en.md). | Framing letter only (zero binaries or scripts); YAML parsing, length check (`2,429` chars; under ChatGPT 8,000-char cap), and link/asset audits verified locally on Apple Silicon macOS 26.6. Live trigger checks across peer coding agents and web chat UIs await verification. | MIT *(Brand marks reserved)* |
| [**`file-time-machine`**](https://github.com/Tao-of-Sailing/file-time-machine) ([Releases](https://github.com/Tao-of-Sailing/file-time-machine/releases)) | **PageWake** (`文件时光机`, `v2.3.0-preview.1`) — Local-first file history, chat timeline & side-by-side book diff viewer with English & Simplified Chinese UI (auto-follows OS locale) built on a shared Rust core, Tauri desktop reviewer, and Codex + Antigravity Desktop plugins (MCP, Lifecycle Hooks, Skills). Content-hash checkpoints stored outside source projects. | Verified locally on Apple Silicon macOS and via GitHub Actions (`macos-15` + `windows-2025` Rust core, 34 panel tests, 4 i18n tests, verbatim Apache-2.0 & `--unbranded` fork checks, real bilingual WKWebView captures, and single-entry dual-platform ZIPs). Clean physical Windows GUI, live two-client handoff, and commercial signing await verification. | Apache-2.0 *(Brand policy separate)* |
| [**`quadblocks`**](https://github.com/Tao-of-Sailing/quadblocks) ([Releases](https://github.com/Tao-of-Sailing/quadblocks/releases)) | Native Apple Silicon macOS desktop app (`Swift + Rust/libkrun + Python`, `v1.0.0` source-only) running four isolated Android 15 VMs side by side, coordinated per window by one local sandboxed OmniJev process plus a geometric planner playing **BlockDrop**. Daily inference runs offline with zero cloud API tokens. | Verified on Apple M5 (`32 GiB`, macOS 26.6): isolated offline build, unit tests, and 4-VM live test (`52` drops = `25` Jev + `27` fast-solver, `14` clears, `196 ms` median reply, `16.06 GB` peak 6-process sample, `0` presentation callbacks). Simplified Chinese UI in `v1.0`. Fresh cacheless Mac, `macOS 14` target, long runs, and notarization await verification. | Apache-2.0 *(Brand policy separate)* |
| [**`doc-compression-skill`**](https://github.com/Tao-of-Sailing/doc-compression-skill) ([Releases](https://github.com/Tao-of-Sailing/doc-compression-skill/releases)) | Multi-agent **Agent Skill** + zero-dependency **Python 3 stdlib CLI** (`v0.2.0`) for high-fidelity surgical compression of long `.md`, `.txt`, and `.docx` documents: Plan-Before-Cut `S/A/B/C` budgets, Tier-1 vs. Tier-2 qualifier split, 8-guard quantitative telemetry (`compare_compression.py`), and isolated reverse-diff auditing. | Verified locally on Apple Silicon macOS (Python `3.13.17`, clean-room & Release `.skill`/`.zip` round-trip) and via GitHub Actions on Ubuntu 26.04 + Windows (Python `3.11–3.13`) and macOS (Python `3.9`). Interactive Windows CJK `.docx` console paths, complex Word track-changes/OLE `.docx`, and live multi-skill host routing await verification. | MIT *(Brand marks reserved)* |

---

## Conversations & Contributions

All public exchanges happen openly on GitHub:

- **Thoughts, philosophy, and general ideas:** Open a thread in **[GitHub Discussions](https://github.com/Tao-of-Sailing/Tao-of-Sailing/discussions)**.
- **Bug reports, cross-host verification, and skill improvements:** File an Issue in [**`rea-video-free/issues`**](https://github.com/Tao-of-Sailing/rea-video-free/issues), [**`standalone-doc-skill/issues`**](https://github.com/Tao-of-Sailing/standalone-doc-skill/issues), [**`pump-phm-simulator-demo/issues`**](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo/issues), [**`Sail-Pointer/issues`**](https://github.com/Tao-of-Sailing/Sail-Pointer/issues), [**`god-coding/issues`**](https://github.com/Tao-of-Sailing/god-coding/issues), [**`file-time-machine/issues`**](https://github.com/Tao-of-Sailing/file-time-machine/issues), [**`quadblocks/issues`**](https://github.com/Tao-of-Sailing/quadblocks/issues), or [**`doc-compression-skill/issues`**](https://github.com/Tao-of-Sailing/doc-compression-skill/issues).

---

<table width="100%">
  <tr>
    <td align="left" valign="middle">
      <a href="https://github.com/Tao-of-Sailing">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/logo/logo-icon-inverse.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/logo/logo-icon.svg" />
          <img alt="航道 Tao.S" src="./assets/logo/logo-icon.svg" width="26" align="absmiddle" />
        </picture>
      </a>
      &nbsp;<strong>航道 Tao.S</strong> · 顺风轻舵，自然而为。 · <em>Light on the helm, moving with the wind.</em>
    </td>
    <td align="right" valign="middle" width="210">
      <a href="https://github.com/Tao-of-Sailing">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/signature/signature-inverse.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/signature/signature-primary.svg" />
          <img alt="Tao.S 航道签名" src="./assets/signature/signature-primary.svg" width="184" />
        </picture>
      </a>
    </td>
  </tr>
</table>
