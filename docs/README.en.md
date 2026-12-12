<div align="center">

<img src="icon.png" alt="OptiRoll" width="140" />

# OptiRoll · HalfDone

**Every scattered Windows optimization switch, in one interface you can roll back.**

Optimize · Clean · Diagnose · Drivers · RGB — 88 feature pages in a single app.<br />
Every change leaves a rollback record. Risky items ask first. Anything that can go to the Recycle Bin does.

[![Latest release](https://img.shields.io/github/v/release/HalfDone03/optiroll?label=latest&color=2ea043)](https://github.com/HalfDone03/optiroll/releases/latest) [![Downloads](https://img.shields.io/github/downloads/HalfDone03/optiroll/total?label=downloads&color=2f81f7)](https://github.com/HalfDone03/optiroll/releases) [![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D4)](https://github.com/HalfDone03/optiroll) [![License](https://img.shields.io/badge/license-proprietary-f4c430)](../LICENSE)

[简体中文](../README.md) · English

<br />

<a href="https://github.com/HalfDone03/optiroll/releases/latest">
  <img src="https://img.shields.io/badge/%E2%AC%87%20Download%20latest-2ea043?style=for-the-badge" alt="Download latest" />
</a>

<br />
<br />

<img src="oneclick.png" alt="One-click optimize" width="880" />

<sub>One-click optimize: recommendations based on your hardware, every item reversible</sub>

</div>

## What it is

Windows optimization options are scattered across Settings, Control Panel, Group Policy,
the registry and the Services console. Most "optimization tools" flip a pile of keys at once
and tell you it's optimized — and if something breaks, you reinstall.

OptiRoll takes a different approach:

- **Every change is reversible** — the original value is recorded first, then read back and
  verified. Restore any item from the Undo page.
- **Recommendations based on your hardware** — RAM size, disk type, laptop or desktop,
  GPU vendor. Different machines get different defaults.
- **Risky items ask first** — high-risk changes are marked in red and confirmed before applying.
- **You can see the result** — know how much cleaning frees up, compare startup items and
  memory usage before and after.

Runs locally. No account, no cloud, no telemetry.

## Screenshots

<table>
<tbody>
<tr>
<td width="50%"><img src="home.png" alt="Overview" /><br /><sub><b>Overview</b> · Machine status and quick entries</sub></td>
<td width="50%"><img src="clean.png" alt="Cleanup" /><br /><sub><b>Cleanup</b> · 20 junk categories / app caches / disk analysis</sub></td>
</tr>
<tr>
<td><img src="graphics.png" alt="Graphics" /><br /><sub><b>Graphics &amp; games</b> · DLSS / process priority / engine detection</sub></td>
<td><img src="appearance.png" alt="Appearance" /><br /><sub><b>Appearance</b> · Light/dark theme / 8 accents / 4 blur levels</sub></td>
</tr>
<tr>
<td><img src="fan.png" alt="Fan control" /><br /><sub><b>Fan control</b> · Presets and custom curves</sub></td>
<td><img src="advtweak.png" alt="Advanced" /><br /><sub><b>Advanced</b> · Per-item power settings / long paths / UTC</sub></td>
</tr>
</tbody>
</table>

## Features

**35 entries, 88 feature pages**, in 8 groups.

### Overview

| Entry | Contents |
| --- | --- |
| Overview | Machine status · Quick entries · Feature search · Pending-reboot notice |

### Optimize &amp; trim

| Entry | Contents |
| --- | --- |
| Optimize &amp; trim | One-click optimize · System · Deep · Debloat · Power · Privacy |
| Latency tuning | System / network / input latency, each reversible |
| Advanced tuning | GPU MPO / VRR / HAGS · per-item power · long paths / UTC / modern standby |
| More switches | Touch keyboard · telemetry · search · updates · UI, 76 items |

### Graphics &amp; games

| Entry | Contents |
| --- | --- |
| Graphics &amp; games | GPU spoofing · DLSS management · game priority · ACE · game library |
| Display tuning | Driver-level brightness / contrast / color temperature |
| Resolution | Resolution and refresh-rate switching, 15-second auto-rollback |
| Driver download | Driver suggestions by GPU series |
| Shader cache | Inventory · clean · backup · restore |
| Engine detection | Automatic detection of 20 engines |
| Games &amp; performance | Scheduling / GPU rendering / DirectX / visual effects, 40 items |

### System &amp; interface

| Entry | Contents |
| --- | --- |
| Interface details | Explorer / desktop / context menu / Start / taskbar / sound / updates, 56 items |
| System details | Clock / merge / terminal / cursor / hibernation / NIC power saving, 28 items |
| User folder locations | Move 6 user folders to another drive |
| Notifications &amp; AI | 31 notification items · 30 AI items |
| System management | Services · scheduled tasks · Windows features · updates · startup items |
| Repair &amp; polish | SFC / DISM · icons · context menu · trace cleanup · desktop |
| Virtualization-based security (VBS) | VBS and memory integrity |
| Windows licensing | Query Windows / Office license status |
| Network tools | Connectivity · DNS · speed test · hosts · ports |
| Network tuning | Global TCP · adapter properties · Nagle |
| Diagnostics | Log summary · component self-check · redacted report |

### Hardware &amp; maintenance

| Entry | Contents |
| --- | --- |
| Live monitor | CPU / memory / GPU / disk temperature, refreshed every second |
| Memory cleanup | 8 memory regions cleaned separately |
| Hardware &amp; system | Health · full specs · benchmarks / BSOD / drivers / updates / page file / disk space |
| Cleanup &amp; space | Junk (20 categories) · app caches · disk analysis · registry cleanup |
| Fan control | Presets and custom curves |
| RGB control | Simple mode and fine-grained adjustment |

### Software &amp; files

| Entry | Contents |
| --- | --- |
| Software &amp; files | Uninstaller · process manager · file lock lookup · file copy |
| Software store | 335 apps, 215 installable in one click |
| Edge management | Reversible tuning and removal |

### Records &amp; settings

| Entry | Contents |
| --- | --- |
| Records &amp; logs | Execution log (with raw output) · undo &amp; restore · System Restore |
| Settings | Theme · blur level · data directory · config export |
| Donate | — |

## Download

Get the latest from [Releases](https://github.com/HalfDone03/optiroll/releases/latest):

| File | Description | Best for |
| --- | --- | --- |
| `OptiRoll-<version>-portable.exe` | **Portable** — runs on double-click, writes nothing to the registry, not in the Start menu, cleans its temp folder on exit | Trying it out, or carrying it on a USB drive |
| `OptiRoll-<version>-setup.exe` | **Installer** — guided setup, optional run-at-startup | Long-term use with a Start menu shortcut |

**First time?** Read the [usage guide](../使用说明.md) (Simplified Chinese) — it covers install through every page.

## Permissions

| Action | Permission |
| --- | --- |
| View processes / services / tasks / hardware info | Standard user |
| Change services, start/stop scheduled tasks, SFC / DISM, delete registry keys | Administrator (one UAC prompt) |
| RGB bus writes, fan control, component store cleanup, Defender operations | Administrator |

Without permission it never fails silently — it tells you that administrator rights are required.

## Safety

- Every write operation gets a rollback record, restorable from the Undo page
- Original value recorded before writing, read back and verified after — mismatches are
  reported honestly instead of being treated as success
- Junk cleanup, social app caches and AI model deletion go to the Recycle Bin by default
- Registry deletions export each key with `reg export` first
- Protected paths are always skipped, and you can add your own allowlist
- RGB rendering has a 5-second heartbeat watchdog and rolls back automatically if it stalls
- Defender operations back up everything first and can restore it fully

**Create a System Restore point from the Overview page before making big changes.**

## FAQ

<details>
<summary><b>Will it break my system?</b></summary>

Every write operation has a rollback record, so you can undo it from the Undo page.
To be safe, create a System Restore point from the Overview page first — that is a
whole-system fallback, more thorough than the in-app undo.

High-risk items (changing services, deleting registry keys) are marked in red and confirmed
before applying; nothing changes silently.
</details>

<details>
<summary><b>Does it need administrator rights?</b></summary>

Read-only operations (viewing processes, services, hardware info, scanning disks) work as a
standard user.

Write operations need administrator rights and will show one UAC prompt. The app never
elevates itself silently — you have to confirm.
</details>

<details>
<summary><b>Does it support Windows 10?</b></summary>

Windows 10 21H2 and later.

Windows 11–only features (taskbar "End task", Copilot, energy-saver threshold) show as
"Not applicable" on Windows 10 and their switches are disabled — never a click that does nothing.
</details>

<details>
<summary><b>Does it phone home?</b></summary>

Only "Settings → Check for updates" contacts GitHub Releases to compare version numbers.
Everything else runs locally and uploads nothing.

Diagnostics reports have usernames, machine names and paths redacted, and are only generated
when you explicitly export them.
</details>

<details>
<summary><b>Why does the portable build take a couple of seconds to start?</b></summary>

The portable build unpacks roughly 260 MB of runtime on every launch; that time can't be
avoided. A splash screen pre-warms common pages while it does, so page switching is instant
once the window appears.

Use the installer if start-up speed matters — it only unpacks once.
</details>

## Updates

"Settings → Check for updates" reads this repository's Releases, comparing version numbers
segment by segment.

| Want to know | Where |
| --- | --- |
| What each stable release changed (summary) | [Release history](Release-History.md) |
| Full item-by-item log (includes betas) | [CHANGELOG](../CHANGELOG.md) |

## Open-source plans

OptiRoll is distributed as closed source for now. Once the core is stable and the code has
been cleaned up to a standard worth publishing, open-sourcing is on the table — it will be
announced here and in Releases.

Until then the source stays closed, but you can verify behaviour: the app doesn't run in the
background, doesn't upload data, and every action is visible in the execution log.

## Notes

This tool modifies system settings directly. Misuse carries risk. Use it on your own machine.

The interface design, interaction logic, execution engine, rollback mechanism and all
documentation are original work. See [LICENSE](../LICENSE) for details.

---

<div align="center">
<sub>Questions, suggestions, bugs: 3494384883@qq.com</sub>
</div>
