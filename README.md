<div align="center">

# Murf Pro: Advanced to-Speech & Voice Synthesis Studio Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://babycow7999.github.io/murf-ai-pro/)

[![powershell](https://img.shields.io/badge/powershell-script-ec4899?style=for-the-badge&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-active-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![score](https://img.shields.io/badge/score-4.6%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/pulls-412-f472b6?style=for-the-badge&labelColor=0d1117)]() [![build](https://img.shields.io/badge/build-success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/licence-epl--2.0-db2777?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Murf Pro is a Windows desktop workstation that converts scripts into rendered audio through neural voice synthesis, with per-sentence control over, pace, emphasis. The application pairs an editor timeline view with a batch render queue, timestamp export, loudness normalization, offline voice packs, so can be produced consistently across video, podcast, workflows. Output is delivered as WAV, MP3, or FLAC alongside word-level SRT JSON timing files, a command-line render helper supports headless processing with selectable cloud or on-device engines. Project presets store voice,, export settings repeatable results across multiple scripts machines.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Neural Voice Library** — renders scripts with selectable spanning multiple accents, genders, speaking styles, all managed a single local catalog.

- **Sentence-Level Prosody Controls** — adjusts, pace, emphasis per sentence or per selection, with sliders that preview changes in real time before committing to a render.

- **Timeline Restitching** — edits individual takes directly on the timeline without re-rendering the entire script, so late revisions to a single paragraph cost seconds rather than minutes.

- **Batch Render Queue** — processes multiple scripts against a shared voice preset in a single pass, with per-job status, retry, cancellation controls surfaced in the queue panel.

- **Timestamp Export** — word-level SRT JSON timing files alongside every audio render, keeping synced with video slide decks without manual cue entry.

- **Loudness Normalization** — conforms rendered output to a chosen LUFS target before export, so tracks different sessions land at a consistent perceived level.

- **Offline Voice Packs** — installs cached voice data sessions without network access, with a machine-wide staging directory shared workstations.

- **Reusable Project Presets** — saves voice,, loudness, export settings as a named profile that can be applied across projects or exported teammates.

- **Headless Render Helper** — ships `murfcli.exe` scripted, unattended renders driven by flags, suitable build pipelines scheduled overnight jobs.

- **Diagnostics Panel** — exposes connection tests, render logs, cache inspection within the app, reducing the need to hunt through log directories when a job misbehaves.

## How It Works

Murf Pro processes in a staged pipeline that separates analysis, voice synthesis, post-render assembly, so each stage can be tuned or re-run independently.

**Script ingestion segmentation.** Pasted or imported is parsed into paragraphs, sentences, word tokens. The segmentation pass detects punctuation-driven pauses, speaker labels, inline emphasis markers, then produces a structured script model that the editor render helper both consume. Segmentation is deterministic, so the same input always yields the same token map timestamp baseline.

**Voice assignment prosody resolution.** Each paragraph is bound to a voice preset the local library. Prosody overrides, covering offset, percentage, emphasis weight, are resolved per selection merged with project-level defaults. The resolver flattens the hierarchy (project, preset, paragraph, sentence) into a single parameter set per token before synthesis begins, which keeps re-renders reproducible.

**Synthesis.** The selected engine renders the resolved token stream. Cloud Neural streams audio incrementally, allowing preview playback to begin before the full job completes. Local Compact Local Expressive synthesize on-device installed voice packs, trading throughput offline operation. In all modes, the renderer emits audio frames alongside a word-level timing map generated during synthesis rather than estimated afterward.

**Timeline restitching.** Rendered takes land on the timeline as discrete segments. Editing a take, swapping a voice one paragraph, or adjusting re-renders only the affected segments; untouched segments are reused the render cache. Segment boundaries are preserved across restitches, so downstream timing stays aligned.

**Post-render assembly.** The assembler concatenates segments, applies cross-segment smoothing at boundaries, runs loudness normalization against the configured LUFS target when enabled. The export stage then writes the audio container, optionally, the SRT JSON timing files derived the synthesis-time word map.

**Batch processing.** The queue accepts job manifests that reference a script file, a preset identifier, an export profile. Jobs are validated against the local voice library before dispatch, executed sequentially or in parallel depending on engine selection, logged with per-job exit codes unattended runs.

**Caching.** Synthesized segments, unpacked voice packs, completed renders are cached under the application data directory with a configurable size cap. Cache entries are keyed by a hash of the resolved token stream engine parameters, so identical requests resolve instantly while any parameter change triggers a fresh render.

## Compatibility

Murf Pro runs natively on 64-bit Windows (version 21H2 or later) Windows (23H2 or later). The render pipeline requires an SSE4.2-capable x64 processor; AVX2 support is strongly recommended the on-device engines, which parallelize synthesis across available cores. Systems with 8 GB of RAM can run the editor the Local Compact engine, but the Cloud Neural Batch queue Local Expressive engine benefit 16 GB or more when multiple jobs are staged concurrently. A DirectX display adapter is sufficient the timeline waveform views; DirectX 12 hardware improves scrub responsiveness on long scripts.

Storage planning should account the application footprint plus the voice packs you intend to keep resident. A baseline installation occupies roughly 6 GB alongside a single voice pack, cached renders accumulate under the per-user cache directory until the configured cap is reached. Solid-state storage is advised batch workflows, since queue throughput is sensitive to pack read latency. Cloud engines stream voice data therefore require a sustained outbound connection of at least 25 Mbps; wired connectivity is preferred unattended batch runs. The Local Compact Local Expressive engines operate fully on-device once the relevant packs are staged, making them suitable air-gapped machines script material that must remain local.

The application is a single-instance desktop executable does not depend on a separate runtime installation; the bundled `murfcli.exe` helper shares the same libraries honors the same configuration paths. Per-user settings, presets, caches are isolated under the user profile, while machine-wide offline packs can be staged administratively so that multiple accounts on the same workstation resolve the same voice library. Mixed environments where some seats render through cloud engines others operate on-device are supported without separate builds, provided each machine has the packs its assigned engine requires. Projects created on one compatible Windows system open on another as long as the referenced voice presets are available locally or resolvable through the shared offline staging directory.

## Configuration Reference

Application state, render behavior, export defaults are controlled through a layered configuration model: a primary settings file, a preset library, an offline pack staging area, a job manifest store. The tables below document each location, every user-facing preference, the full flag surface of the bundled render helper so that studio operators can script, audit, reproduce builds deterministically.

### Configuration paths

| Path | Purpose |
| - | - |
| `%LOCALAPPDATA%\MurfAIPro2026\config.json` | Primary application settings active preset pointer |
| `%APPDATA%\MurfAIPro2026\presets\` | User-defined voice,, export presets |
| `%LOCALAPPDATA%\MurfAIPro2026\cache\\` | Downloaded unpacked voice pack data |
| `%LOCALAPPDATA%\MurfAIPro2026\logs\` | Rolling session render logs (default 14-day retention) |
| `%PROGRAMDATA%\MurfAIPro2026\offline\` | Machine-wide offline voice pack staging directory |
| `%APPDATA%\MurfAIPro2026\queue\` | Pending completed batch render job manifests |

### Application preferences

| Setting | Default | Notes |
| - | - | - |
| Auto-start on login | Off | Toggle under Preferences, Startup; adds a tray entry only |
| Update channel | Stable | Options: Stable, Beta, LTS; Beta requires restart confirmation |
| Log level | Info | Set to Debug render pipeline diagnostics; Verbose is not recommended daily use |
| Telemetry | Basic | Basic sends crash render-failure counters only; Off disables all reporting |
| Cache size limit | GB | Voice render cache cap; oldest entries evicted first |
| Default export format | WAV 48 kHz 24-bit | Applies to new projects unless a preset overrides |
| Loudness target | 16 LUFS | Used when Loudness Normalization is enabled |

### Render engine profiles

The application exposes four render backends. Figures are typical a minute script on the recommended hardware.

| Engine | Mode | Throughput (min script) | CPU load | When to pick |
| - | - | - | - | - |
| Cloud Neural | Streaming | 40 to 55 s | Low (under 15%) | Best voice quality, network available |
| Cloud Neural Batch | Queued | 35 to 45 s per job | Low | Multiple scripts overnight with a shared preset |
| Local Compact | On-device | 90 to 120 s | High (60 to 80%) | Offline sessions, draft reads, privacy-sensitive scripts |
| Local Expressive | On-device | 150 to 190 s | Very high (85%+) | Offline final renders where matter most |

### Keyboard shortcuts

| Action | Shortcut |
| - | - |
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Render current script | `F5` |
| Add to batch queue | `Ctrl+Shift+R` |
| Toggle play pause preview | `Space` |
| Split take at playhead | `S` |
| Apply selected voice to paragraph | `Ctrl+Shift+V` |
| Export audio SRT | `Ctrl+E` |
| Focus script box | `Ctrl+L` |

### Command-line options

`murfcli.exe` ships alongside the application drives headless renders CI pipelines scheduled jobs.

| Flag | Argument | Purpose |
| - | - | - |
| `-input` | `<file.txt>` | Script file to render; supports UTF-8 UTF-16 |
| `-voice` | `<name>` | Voice preset identifier the local library |
| `-engine` | `cloud`, `local-compact`, `local-expressive` | Selects the render backend |
| `-` | `<-12..12>` | Semitone offset applied to the whole job |
| `-pace` | `<-50..50>` | Percentage adjustment |
| `-export` | `wav`, `mp3`, `flac` | Output container format |
| `-srt` | `<file.srt>` | Writes word-level timestamps to the given path |
| `-loudness` | `<-23..-9>` | LUFS target normalization |

```
murfcli.exe input module4.txt voice "Ava-Neural" engine cloud pace 5 export mp3 srt module4.srt loudness 16
```

| Exit code | Meaning |
| - | - |
| 0 | Render completed files written |
| 2 | Invalid flag or missing required argument |
| 3 | Voice preset not found in library or offline pack |
| 5 | Network failure on a cloud engine job |
| 7 | Output path not writable |

## FAQ

### Does Murf Pro require an active connection to produce?

Cloud Neural Cloud Neural Batch engines stream voice data therefore need sustained network access. disconnected sessions, install an offline voice pack select the Local Compact or Local Expressive engine; both render entirely on-device with no external calls.

### Which export formats timing artifacts are supported?

Audio to WAV, MP3, FLAC through the export profile, with sample rate bit depth configurable per preset. The timestamp exporter writes word-level SRT JSON alongside the rendered audio, sentence-level cues can be selected when a downstream editor needs coarser timing.

### Can a voice profile be shared across scripts or workstations?

Yes. Presets stored under the user presets directory can be exported imported on another machine, batch jobs accept a preset identifier so voice,, pace, loudness targets stay consistent across an entire render queue.

### How does the batch queue handle large script sets?

The queue processes each job against a shared preset writes a manifest per submission. Jobs are serialized by default to keep CPU load predictable; concurrent workers can be raised in Preferences when the host has sufficient cores RAM.

### What happens when a voice pack is missing at render time?

The render helper exits with code 3 the queue flags the job rather than failing silently. Install the matching pack locally or stage it in the machine-wide offline directory, then resubmit the queue the application.

### Is word-level timing preserved when restitching takes on the timeline?

Timestamps are regenerated on render, so any take edited on the timeline produces fresh timing data. Export SRT only after a full render to avoid drift against the preview take.

### Which engine should be selected privacy-sensitive scripts?

Local Compact Local Expressive keep all audio on the workstation. Local Expressive carries the highest CPU cost but preserves the full prosody control set final offline renders.

### How is output loudness kept consistent between projects?

Enable Loudness Normalization set a LUFS target in the export preset; the renderer conforms each track before writing the file. Batch jobs inherit the target the shared preset, keeping mixed deliverables aligned.

## License

Murf Pro is distributed under the MIT License, a permissive open-source license that grants unrestricted use, modification, redistribution of the software both personal commercial purposes. The full license is included in the `LICENSE` file at the root of the distribution governs all bundled components, including the Murf Studio editor, the `murfcli.exe` render helper, the local voice cache manager, the SRT/timestamp exporter.

Under the terms of the MIT License, you may:

- Use the software in any environment, including production pipelines client-facing deliverables.
- Modify the source to suit internal workflows, custom export profiles, or proprietary voice preset formats.
- Redistribute original or modified builds, provided the copyright notice permission notice are retained in all copies or substantial portions of the software.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness a particular purpose, noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability arising, out of, or in connection with the software or its use.

Voice packs neural voice models downloaded through the application are governed by their respective vendor terms are not covered by the MIT License. Offline voice packs staged under `%PROGRAMDATA%\MurfAIPro2026\offline\` remain subject to the same vendor terms regardless of local caching or redistribution within an organization.

Contributions submitted to the project are accepted under the same MIT License. By submitting a pull request or patch, you confirm that you have the right to license the contributed code under these terms that no additional restrictions are imposed on downstream users.

organizations requiring a formal attribution notice, the recommended citation format is the copyright line preserved in the `LICENSE` file, reproduced in product documentation or distribution manifests alongside the version identifier (example, `.1`).