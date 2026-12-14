# RFC-0001: Semantic Visual Index for Minimal AI Extraction (SVI)

- **Status:** Draft
- **Date:** 2026-12-14
- **Updated:** 2026-12-14. The name is Semantic Visual Index. Still images are in scope. The URN `urn:svi:index:v1` is unchanged. The index header adds `id`, `summary`, and `region`.
- **Author:** Andres
- **Scope:** Still images (PNG, JPEG, HEIC) and media containers (MP4, MOV, WebM), for multimodal AI consumption

---

## 1. Abstract

This document defines **SVI (Semantic Visual Index)**, an open metadata format for still images and video files. SVI enables AI agents, SDKs, and multimodal models to read user instructions that sit beside the pixels.

For a video, the index lists the few frames, annotations, input events, and audio ranges that explain a recording. The agent does not decode the full video.

For a still image, the index lists the marks on the picture. Each mark has a draw order, a color, a path, and an optional spoken instruction. The image file can also carry a short voice clip.

## 2. Problem Statement

Current multimodal models face four limits when they read screen recordings, screenshots, tutorials, and bug reports:

1. **High cost and latency.** Sampling a video at a fixed rate sends many redundant frames to the model.
2. **Loss of interaction context.** Frames omit fast clicks, exact pointer coordinates, and keystrokes.
3. **Ambiguity between content and instructions.** The model cannot separate the application UI from user annotations or spoken instructions.
4. **Loss of structure on a still image.** Ink on a screenshot is visible. The model does not recover the draw order, the exact path, the exact color, or the words the person said while marking.

## 3. Proposed Solution

Embed a lightweight JSON index in the media file, or store the same JSON in a sidecar file.

The URN is `urn:svi:index:v1` for video and for still images. A missing `media` field means the document describes a video. An image document sets `"media": "image"`.

AI consumption has two paths.

**Video**

1. **Read the index.** An agent reads only the SVI JSON block. A typical block is 5 KB to 100 KB.
2. **Extract a small slice.** A decoder (`ffmpeg` or `AVFoundation`) pulls the frames and audio ranges named by `timestamp_ms`.

**Still image**

1. **Read the index.** The agent reads the same JSON from the image metadata or from the sidecar.
2. **Read the picture.** The image is the only frame. `annotations` give the draw order, the color, and the path. `audio_segments` give the spoken instruction. The pixels may still show the rendered ink.

## 4. Container Placement and Encoding Guidelines

### 4.1 Video (MP4, MOV, WebM)

1. **Embedded in MP4 / MOV (recommended):**
   - Use a `meta` track (timed metadata) per ISO/IEC 14496-12 with format identifier `urn:svi:index:v1`.
   - **Streaming (`moov` vs `mdat`):** Placing `moov` at the start (*faststart*) exposes track offsets, but the `meta` payload still lives in `mdat`. For single-request HTTP streaming, place the SVI sample as the first sample in `mdat`, or use a sidecar file.
   - **Tooling note (`ffmpeg`):** `ffmpeg` drops unknown `meta` tracks by default during remux or transcode. Preserve them with `-map 0 -copy_unknown`.
2. **WebVTT:**
   - `<track kind="metadata" label="svi-v1">` carries JSON cues per time range.
3. **Keyframe alignment (IDR / GOP):**
   - Extracting an arbitrary `timestamp_ms` in H.264 or HEVC starts at the previous IDR frame. Recorders SHOULD use a short GOP (1–2 seconds) or align semantic `keyframes` with IDR frames.

### 4.2 Still images

The still-image file SHOULD be a PNG when the file also carries a voice clip. JPEG carries the JSON only. HEIC carries the JSON. An audio track inside HEIC is allowed and is not the recommended voice path.

1. **PNG (recommended):**
   - Store the JSON in an `iTXt` chunk. The keyword is exactly `urn:svi:index:v1`.
   - The text is uncompressed UTF-8 JSON. The compression flag MUST be `0`. A byte search can find the header.
   - The language tag may be empty. The translated keyword is empty.
   - Write the chunk before `IEND`, with a valid CRC.
   - A voice clip MAY occupy one private chunk named `svIa`. See section 4.3.
2. **JPEG:**
   - Store the JSON as XMP. The namespace URI is `urn:svi:index:v1`. The property name is `index`. The value is the JSON text. Escape XML characters in that value.
   - EXIF `UserComment` is an alternative. The comment uses the EXIF Unicode prefix and then the JSON.
   - Each APP segment payload is at most 65533 bytes. A long stroke list can exceed one segment. Split XMP only with the Adobe extended-XMP rules. Prefer a PNG or a sidecar when the JSON is large.
   - Do not store Opus bytes in the JPEG.
3. **HEIC / HEIF:**
   - Store the JSON as an item in the Meta box. Identify it with `urn:svi:index:v1`.
   - The ISO Base Media File Format allows an audio track in the same file. Common viewers do not play that track. Conformance does not require it.
   - Use a PNG when one file must carry both the index and the voice.

### 4.3 Voice chunk inside a PNG (`svIa`)

`svIa` is ancillary, private, and safe to copy. The four type bytes are `73 76 49 61`.

Rules:

1. A PNG has at most one `svIa` chunk.
2. The chunk data is one complete Ogg Opus file (RFC 7845). The first four bytes are `OggS`.
3. The matching JSON object sets `"codec": "opus"` and `"chunk": "svIa"`.
4. `transcript` is required when `chunk` is set. The agent can read the words and skip the audio decoder.
5. `start_ms` and `end_ms` on that segment are offsets into the clip. Omit both to mean the whole clip.
6. Write the chunk before `IEND`, after the SVI `iTXt` chunk, with a valid CRC.
7. A viewer that does not know SVI skips the chunk. The picture still opens.

A ten-second note at about 24 kbps is about 30 KB. That size fits in a PNG chunk. The practical limit is the transport that later strips metadata, not the PNG format.

### 4.4 Sidecar file

Any image or video MAY use a sidecar. The sidecar has the same base name and the extension `.svi.json`.

Examples: `recording.mp4` with `recording.svi.json`, and `shot.png` with `shot.svi.json`.

The sidecar is the same JSON document as the embedded index. When both exist, the embedded index is the source of truth. The sidecar is a copy for tools that cannot read the container.

### 4.5 Survival of embedded metadata

A program that decodes the pixels and writes a new file drops the index and the `svIa` chunk. Many chat uploads and image optimizers do this.

Copy the original file bytes when you hand the image to an agent. A byte copy keeps the chunks. A re-encode does not.

Preview and Quick Look display the PNG and ignore `svIa`. That behavior is required.

## 5. Data Schema (JSON v1)

`svi_version` stays `"1.0"`. The image fields are optional additions. A reader that only knows the video form ignores unknown fields. A missing `media` means `"video"`.

### 5.0 Index header

A CLI indexes the header. It opens the detail only when the header is not enough to locate the instruction.

The header holds `id`, `media`, `summary`, `coverage`, and these fields on each mark: `id`, `order`, `type`, `color`, `instruction`, `region`. Each speech segment contributes `order` and `transcript`.

The detail holds `points`, `width`, the Opus bytes in `svIa`, and the video timeline arrays.

1. `id` identifies the capture. It is unique among captures from that recorder.
2. `summary` is one sentence for the whole capture. An image document MUST include it. A video document SHOULD include it.
3. An image annotation MUST include `region`. For a stroke or a highlighter, `region` is the bounding box of `points`.
4. The JSON is uncompressed UTF-8 in every transport. A byte search can find `urn:svi:index:v1`, `id`, `summary`, and each `instruction`.
5. Writers put header keys before detail keys in each object. Readers accept any key order.
6. A reader uses `points` or `svIa` only when `summary`, `instruction`, `region`, and `transcript` do not locate the instruction.

### 5.1 Video document

```json
{
  "svi_version": "1.0",
  "id": "cap_01",
  "media": "video",
  "summary": "Save does not close the modal.",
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

On a video, `timestamp_ms` is the clock. `order` may appear on an annotation. Time stays the source of truth.

### 5.2 Image document

```json
{
  "svi_version": "1.0",
  "id": "cap_02",
  "media": "image",
  "summary": "Remove the duplicate toolbar button.",
  "coverage": "complete",
  "image": {
    "width": 1920,
    "height": 1080,
    "scale_factor": 2.0,
    "coordinate_space": "normalized"
  },
  "bug_context": {
    "app_name": "Proof",
    "app_version": "0.3.0",
    "os": "macOS 15.2",
    "expected_behavior": "The extra button is not on the toolbar.",
    "actual_behavior": "The toolbar shows a button that should be removed."
  },
  "annotations": [
    {
      "id": "ann_01",
      "order": 1,
      "type": "stroke",
      "color": "#FFCC00",
      "instruction": "Remove this control",
      "region": { "x": 0.12, "y": 0.40, "w": 0.10, "h": 0.04 },
      "width": 0.004,
      "points": [[0.12, 0.40], [0.18, 0.44], [0.22, 0.41]],
      "author": "user"
    },
    {
      "id": "ann_02",
      "order": 2,
      "type": "stroke",
      "color": "#FF3B30",
      "instruction": "Keep this label",
      "region": { "x": 0.70, "y": 0.20, "w": 0.04, "h": 0.08 },
      "width": 0.006,
      "points": [[0.70, 0.20], [0.74, 0.28]],
      "author": "user"
    }
  ],
  "audio_segments": [
    {
      "order": 1,
      "type": "speech",
      "role": "user_instruction",
      "duration_ms": 2400,
      "transcript": "Remove this button.",
      "codec": "opus",
      "chunk": "svIa"
    }
  ]
}
```

On an image, `order` is the clock. The array order MUST follow `order`. There is no video timeline. `keyframes` and `inputs` may be omitted.

The pixels MAY include the rendered ink. A model that ignores metadata still sees the marks. The index is the authority for order, color, path, and instructions.

### 5.3 Field definitions

| Field | Type | Description |
|---|---|---|
| `svi_version` | string | Schema version (`"1.0"`). |
| `id` | string | Capture id. Unique among captures from that recorder. Required on documents written to this header. |
| `media` | string | `"image"` or `"video"`. If omitted, the document is a video. An image document MUST set `"image"`. |
| `summary` | string | One sentence for the whole capture. Required when `media` is `"image"`. Recommended for video. |
| `coverage` | string | `"complete"` or `"partial"`. Tells the agent whether fallback sampling is needed. |
| `video` | object | Video size, duration, and coordinate space. Required when `media` is `"video"`. |
| `image` | object | Still-image size and coordinate space. Required when `media` is `"image"`. Same geometry fields as `video`, without `duration_ms`. |
| `video.duration_ms` | number | Duration of the video in milliseconds. |
| `video.scale_factor` / `image.scale_factor` | number | Display scale factor (for example `2.0` for Retina). |
| `video.coordinate_space` / `image.coordinate_space` | string | `"normalized"` (0.0 to 1.0) or `"pixels"`. `"normalized"` is RECOMMENDED. Origin is the top-left. `x` grows to the right. `y` grows downward. |
| `bug_context` | object | Optional bug report (`app_name`, `app_version`, `os`, `expected_behavior`, `actual_behavior`). |
| `keyframes` | array | Video only. Key visual moments (`screen_change`, `modal_open`, `error_state`, `manual_mark`). `timestamp_ms` is aligned to the video PTS. `frame_index` is omitted. |
| `inputs` | array | Video only. User input (`mouse_click`, `mouse_move`, `touch_tap`, `touch_swipe`, `scroll`, `key_press`). |
| `annotations` | array | User guidance. See section 5.4. |
| `audio_segments` | array | Speech, system sound, or silence. See section 5.5. |
| `extensions` | object | Optional namespaced map for custom metadata. |

### 5.4 Annotations

Shared fields:

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable id inside the document. |
| `type` | string | `stroke`, `highlighter`, `arrow`, `bounding_box`, `highlight`, or `note`. |
| `author` | string | `"user"` for a mark made by the person. |
| `instruction` | string | Words attached to this mark. Part of the header. |
| `order` | number | Draw order, starting at 1. Required when `media` is `"image"`. Unique inside `annotations`. |
| `start_ms` / `end_ms` | number | Visible time range on a video. Omit them on a still image. |
| `color` | string | `#RRGGBB` or `#RRGGBBAA`. Used by `stroke` and `highlighter`. |
| `region` | object | Header. `{ "x", "y", "w", "h" }` in `coordinate_space`. Required on image annotations. For a stroke, the bounding box of `points`. |
| `width` | number | Detail. Stroke width as a fraction of the image or frame height. |
| `points` | array | Detail. Polyline of `[x, y]` pairs in `coordinate_space`. |

Geometry by type:

| Type | Geometry |
|---|---|
| `stroke` | Header `region`, plus detail `points` with two or more positions, `color`, and `width`. |
| `highlighter` | Same geometry as `stroke`. The mark is translucent. Use the alpha byte in `color` when the opacity is known. |
| `arrow` | Two `points` (tail, then head), or a `region`. |
| `bounding_box`, `highlight` | `region`. |
| `note` | `instruction`, plus an optional `region` as the anchor. |

On a video, a `stroke` MAY also use `start_ms` and `end_ms` for the time it is visible.

### 5.5 Audio segments

| Field | Type | Description |
|---|---|---|
| `type` | string | `speech`, `system_sound`, or `silence`. |
| `role` | string | `user_instruction` or `app_audio`. |
| `transcript` | string | Header. Spoken words. RECOMMENDED for every `speech` segment. REQUIRED when `chunk` is set. |
| `start_ms` / `end_ms` | number | On a video, offsets on the video timeline. On an image clip, offsets into `svIa`. Omit both to mean the whole clip. |
| `order` | number | Sequence of voice notes on an image, starting at 1. |
| `duration_ms` | number | Length of the clip in milliseconds. |
| `codec` | string | `"opus"` when the bytes are embedded. |
| `chunk` | string | `"svIa"` when the bytes live in that PNG chunk. |

A video stores the audible timeline in its audio track. `audio_segments` name the ranges. The video file does not use `svIa`.

An image stores the words in `transcript`. The image MAY also store one Ogg Opus clip in `svIa`.

## 6. Minimal Extraction Protocol for AI

### 6.1 Video

1. **Read the header.** Extract `urn:svi:index:v1`, or read `.svi.json`. Index `id`, `summary`, each `instruction`, and each `transcript`.
2. **Select evidence.**
   - For an overview, select `keyframes` with `importance` `"high"`.
   - For a bug report or an instruction, select the keyframe before and after each `inputs` or `annotations` event, plus the overlapping `audio_segments`.
3. **Decode a small slice.** Request only those frames and audio ranges. If `coverage` is `"partial"`, add sparse fallback sampling.
4. **Cite time.** Use `timestamp_ms` in the answer.

### 6.2 Still image

1. **Read the header.** Extract `urn:svi:index:v1` from the image, or read `.svi.json`. Index `id`, `summary`, each `instruction`, each `region`, and each `transcript`.
2. **Confirm the kind.** `media` MUST be `"image"`. Do not build a video timeline.
3. **Read the marks in `order`.** Each annotation is a user instruction. `region` locates it. The same mark may also be visible in the pixels.
4. **Open the detail on demand.** Read `points` only when `instruction` and `region` do not locate the mark. Use `transcript` as the spoken instruction. Decode `svIa` only when the transcript is missing, or when the caller asks for the voice.
5. **Keep the layers apart.** The underlying picture is the captured UI. The annotations and the transcript are the person's instructions.
6. **Cite the mark.** Use `id` and `order` in the answer.

If `coverage` is `"partial"`, the pixels contain marks that are not listed. Say so. Do not invent the missing order.

## 7. Privacy and Security

- `inputs` MUST NOT record passwords or sensitive text in `key_press` when focus is in a secure field. Set `redacted` to `true` instead.
- A voice note is optional. `transcript` and `svIa` contain the person's speech.
- A player or viewer that does not recognize `urn:svi:index:v1` MUST ignore that metadata. Image display and video playback MUST succeed without it.
- A tool MUST NOT drop the image or the video because the SVI block is present, missing, or malformed. A malformed block means the index is unavailable. The pixels remain valid.

## 8. Platform Independence and Recorder Conformance

### 8.1 Platform scope

SVI applies to any device or operating system that can capture a still image or a video of a visual surface. Input events (touch, mouse, trackpad, stylus, keyboard, game controller, or assistive devices) are required only for a video index that includes `inputs`.

### 8.2 Video recorder

A video recorder that claims SVI conformance MUST:

1. **Use one clock.** Align `timestamp_ms` in `keyframes`, `inputs`, `annotations`, and `audio_segments` to the video presentation timestamp (PTS). Set `id`. Set `summary` when the recording carries one user instruction.
2. **Declare coordinates.** Write `x`, `y`, and `region` in normalized `[0.0, 1.0]` space, or declare `pixels` and `scale_factor`. Origin is the top-left.
3. **Emit semantic keyframes.** Add a `keyframe` on a meaningful visual change or on a user mark. A short GOP (1–2 s) is RECOMMENDED.
4. **Separate input from annotation.** Raw pointer, touch, and key events go in `inputs`. Drawn guidance goes in `annotations`.
5. **Declare coverage.** Set `coverage` to `"complete"` only when the recorder captured the full session. Otherwise set `"partial"`.
6. **Redact secrets.** Detect secure input fields. Emit `redacted: true` instead of the secret text.
7. **Use a valid transport.** Package the JSON in an MP4 or MOV `meta` track (`urn:svi:index:v1`), a `.svi.json` sidecar, or a WebVTT metadata track.

### 8.3 Still-image recorder

A still-image tool that claims SVI conformance MUST:

1. **Set the kind.** Set `media` to `"image"`. Set `id` and `summary`.
2. **Describe the picture.** Set `image.width`, `image.height`, and `image.coordinate_space`. Set `image.scale_factor` when the display scale is known.
3. **Use normalized coordinates.** This is RECOMMENDED. Origin is the top-left. `x` grows right. `y` grows down.
4. **List every mark.** Store each user mark in `annotations` with `id`, `order`, `type`, `instruction`, `region`, and the geometry from section 5.4.
5. **Keep draw order.** `order` starts at 1. Values are unique. The array follows that order.
6. **Declare coverage.** Set `coverage` to `"complete"` only when every mark is listed and every spoken instruction is in `transcript`. Otherwise set `"partial"`.
7. **Store the words.** Put spoken instructions in `audio_segments[].transcript`.
8. **Store the voice only as specified.** When the file includes the clip, use one `svIa` Ogg Opus chunk and set `codec` and `chunk`. The transcript stays required.
9. **Use a valid transport.** Package the JSON as uncompressed UTF-8 in a PNG `iTXt` chunk, JPEG XMP or EXIF, a HEIC Meta item, or a `.svi.json` sidecar. The identifier is `urn:svi:index:v1`. The PNG compression flag is `0`.
10. **Leave the picture intact.** The visible ink MAY remain in the pixels. The index still lists the strokes.

A tool that records video and still images meets section 8.2 and section 8.3 for each product.

## 9. Extensibility (`extensions`)

SVI is an open format. A tool with its own telemetry (network logs, console errors, DOM snapshots, or traces) can keep that data.

1. **Namespaced keys.** Custom fields MUST live in `extensions`. The key is a reverse domain or a vendor prefix, for example `"dev.example.network"` or `"com.company.logs"`.
2. **Forward compatibility.** A consumer that does not know a key MUST ignore it.
3. **Time alignment.** Timed entries inside `extensions` SHOULD use `timestamp_ms` on the same clock as the video. An image extension SHOULD use `order` when it refers to a mark.

## 10. Compatibility

- The URN stays `urn:svi:index:v1`.
- `svi_version` stays `"1.0"`.
- A document without `media` is a video document.
- Video fields from the first draft remain valid.
- Image fields, `order`, stroke geometry, and `svIa` are additions. An older video reader ignores them.
- `id`, `summary`, and image `region` are header additions. A document without them stays valid. A reader then indexes `instruction` and `transcript`.
- This document renames the format in prose from Semantic Video Index to Semantic Visual Index. The acronym SVI is unchanged.
