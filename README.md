# RFC-0001: Semantic Video Index for Minimal AI Extraction (SVI)

- **Status:** Draft
- **Date:** 2026-12-14
- **Author:** Andres
- **Scope:** Media containers (MP4 / MOV / WebM) and multimodal AI consumption

---

## 1. Abstract

This document defines **SVI (Semantic Video Index)**, an open metadata format for video files. SVI enables AI agents, SDKs, and multimodal models to identify and extract only the minimal video frames, user annotations, input events, and audio segments required to understand a recording—such as a bug report or a user-guided explanation—without decoding the full video.

## 2. Problem Statement

Current multimodal models face three limitations when analyzing screen recordings, tutorials, and bug reports:

1. **High cost and latency:** Sampling a video at fixed rates (e.g., 1–60 fps) sends many redundant frames to the model.
2. **Loss of interaction context:** Visual frames alone miss fast mouse clicks, exact pointer coordinates, and keystrokes.
3. **Ambiguity between content and instructions:** Models cannot easily separate the underlying application UI from user annotations or spoken instructions.

## 3. Proposed Solution

Embed (or attach as a sidecar) a **lightweight JSON index** using a time-synchronized metadata track in the video container (`meta` track in ISO Base Media File Format / MP4 / QuickTime).

AI consumption follows a two-step workflow:
1. **Read the index:** An agent or MCP server reads only the SVI JSON block (typically 5 KB to 100 KB).
2. **Selective extraction:** Using `timestamp_ms` values from the index, a decoder (`ffmpeg` or `AVFoundation`) extracts only the selected frames and audio ranges before sending them to the model.

## 4. Container Placement and Encoding Guidelines

1. **Embedded in MP4 / MOV (Recommended):**
   - Use a `meta` track (Timed Metadata) per ISO/IEC 14496-12 with format identifier `urn:svi:index:v1`.
   - **Streaming (`moov` vs `mdat`):** Placing `moov` at the start (*faststart*) exposes track offsets, but the `meta` payload still lives in `mdat`. For single-request HTTP streaming, place the SVI sample as the first sample in `mdat` or use a sidecar file.
   - **Tooling note (`ffmpeg`):** `ffmpeg` drops unknown `meta` tracks by default during remuxing or transcoding. Preserve them with `-map 0 -copy_unknown`.
2. **Sidecar File:**
   - Same base filename as the video with `.svi.json` extension (e.g., `recording.mp4` and `recording.svi.json`).
3. **WebVTT:**
   - `<track kind="metadata" label="svi-v1">` carrying JSON cues per time range.
4. **Keyframe Alignment (IDR / GOP):**
   - Extracting an arbitrary `timestamp_ms` in H.264/HEVC requires decoding from the preceding IDR frame. Recorders SHOULD use short GOP intervals (1–2 seconds) or align semantic `keyframes` with IDR frames.

## 5. Data Schema (JSON v1)

```json
{
  "svi_version": "1.0",
  "coverage": "complete",
  "video": {
    "duration_ms": 18500,
    "width": 1920,
    "height": 1080,
    "scale_factor": 2.0,
    "coordinate_space": "normalized"
  },
  "bug_context": {
    "app_name": "Proof",
    "app_version": "1.4.0",
    "os": "macOS 15.2",
    "expected_behavior": "Clicking Save closes the modal and stores the item.",
    "actual_behavior": "The modal stays open and shows no error."
  },
  "keyframes": [
    {
      "id": "kf_01",
      "timestamp_ms": 1200,
      "reason": "screen_change",
      "label": "Home screen",
      "importance": "high"
    },
    {
      "id": "kf_02",
      "timestamp_ms": 4850,
      "reason": "modal_open",
      "label": "Confirmation dialog",
      "importance": "high"
    }
  ],
  "inputs": [
    {
      "timestamp_ms": 4800,
      "type": "mouse_click",
      "button": "left",
      "x": 0.742,
      "y": 0.185,
      "target_hint": "Save button"
    },
    {
      "timestamp_ms": 9100,
      "type": "key_press",
      "key": "Enter",
      "redacted": false
    }
  ],
  "annotations": [
    {
      "id": "ann_01",
      "start_ms": 1200,
      "end_ms": 4500,
      "type": "bounding_box",
      "region": { "x": 0.70, "y": 0.15, "w": 0.12, "h": 0.08 },
      "author": "user",
      "instruction": "Change this button color to blue and move it right"
    }
  ],
  "audio_segments": [
    {
      "start_ms": 1000,
      "end_ms": 5200,
      "type": "speech",
      "role": "user_instruction",
      "transcript": "Now I click Save to confirm the changes."
    }
  ],
  "extensions": {
    "dev.example.network": {
      "failed_requests": [
        { "timestamp_ms": 4820, "method": "POST", "url": "/api/save", "status": 500 }
      ]
    },
    "io.sentry.trace": {
      "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"
    }
  }
}
```

### 5.1 Field Definitions

| Field | Type | Description |
|---|---|---|
| `svi_version` | string | Schema version (`"1.0"`). |
| `coverage` | string | `"complete"` or `"partial"`. Tells the agent whether fallback frame sampling is needed. |
| `video.scale_factor` | number | Display scale factor (e.g., `2.0` for Retina). |
| `video.coordinate_space` | string | `"normalized"` (0.0 to 1.0) or `"pixels"`. `"normalized"` is RECOMMENDED. |
| `bug_context` | object | Optional structured bug report metadata (`app_name`, `app_version`, `os`, `expected_behavior`, `actual_behavior`). |
| `keyframes` | array | Key visual moments (`screen_change`, `modal_open`, `error_state`, `manual_mark`). `timestamp_ms` (aligned to video PTS) is the single source of truth for VFR compatibility; `frame_index` is omitted. |
| `inputs` | array | User input events (`mouse_click`, `mouse_move`, `touch_tap`, `touch_swipe`, `scroll`, `key_press`). |
| `annotations` | array | User visual guidance (`bounding_box`, `arrow`, `highlight`, `note`) with region, time range, and `instruction`. |
| `audio_segments` | array | Audio ranges (`speech`, `system_sound`, `silence`), `role` (`user_instruction`, `app_audio`), and optional `transcript`. |
| `extensions` | object | Optional namespaced map for custom metadata (network, console logs, DOM, traces) without breaking SVI compatibility. |

## 6. Minimal Extraction Protocol for AI

1. **Read index:** Extract `urn:svi:index:v1` (or read `.svi.json`).
2. **Select evidence:**
   - For general summaries, select `keyframes` with `importance: "high"`.
   - For bug reports or instructions, select the `keyframe` before and after each `inputs` or `annotations` event, plus overlapping `audio_segments`.
3. **Decode minimal media:** Request only the chosen `timestamp_ms` frames and audio slices. If `coverage` is `"partial"`, perform sparse fallback sampling.
4. **Cite timestamps:** Reference `timestamp_ms` in the final response for traceability.

## 7. Privacy and Security

- `inputs` MUST NOT record passwords or sensitive text in `key_press` when focus is in a secure field; set `redacted: true` instead.
- Standard media players that do not recognize `urn:svi:index:v1` MUST ignore the `meta` track without affecting playback.

## 8. Platform Independence and Recorder Conformance

### 8.1 Platform Scope

SVI is platform-agnostic. It applies to **any device or operating system** (desktop, mobile, web, XR, or embedded) that provides:
1. A visual display surface.
2. Screen or viewport recording capability.
3. Access to user input events (touch, mouse, trackpad, stylus, keyboard, game controller, or assistive devices).

### 8.2 Recorder Conformance Requirements

To be **SVI-compliant**, a screen-recording tool MUST meet the following requirements:

1. **Unified Timebase:** Align all `timestamp_ms` values in `keyframes`, `inputs`, `annotations`, and `audio_segments` to the video Presentation Timestamp (PTS).
2. **Normalized Coordinates:** Output spatial coordinates (`x`, `y`, `region`) in normalized `[0.0, 1.0]` space (or declare `pixels` with `scale_factor`).
3. **Semantic Keyframes:** Emit a `keyframe` entry on meaningful visual transitions or user-triggered events, and SHOULD align encoding with short GOP intervals (1–2 s).
4. **Input & Annotation Separation:** Record raw pointer/touch/key events in `inputs`, and user-drawn guidance or instructions in `annotations`.
5. **Coverage Declaration:** Set `coverage` to `"complete"` only if the recorder captured the full session; otherwise set `"partial"`.
6. **Privacy Redaction:** Detect secure input fields and emit `redacted: true` instead of raw sensitive keystrokes.
7. **Valid Transport:** Package the JSON index in an MP4/MOV `meta` track (`urn:svi:index:v1`), a `.svi.json` sidecar, or a WebVTT metadata track.

## 9. Extensibility (`extensions`)

SVI is an open, extensible standard. Tools with existing telemetry formats (such as network logs, console errors, DOM snapshots, or distributed traces) can convert their output to SVI without losing custom data:

1. **Namespaced Keys:** Custom fields MUST live inside the top-level `extensions` object using reverse-domain or vendor-prefixed keys (e.g., `"dev.example.network"`, `"com.company.logs"`).
2. **Forward Compatibility:** Consumers and AI agents that do not recognize an extension key MUST ignore it without failing.
3. **Timestamp Alignment:** Time-based entries inside `extensions` SHOULD use `timestamp_ms` aligned to the video PTS so agents can correlate logs with frames.
