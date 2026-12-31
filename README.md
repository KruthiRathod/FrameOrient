# FrameOrient v0.1.0

Read orientation metadata, then explicitly create a physically rotated new MOV only when a supported exact display matrix and strict decoded verification allow it. FrameOrient never guesses upright orientation from portrait/landscape dimensions.

## Run

Python 3.10+, local FFprobe/FFmpeg on PATH. Normalization requires a modern FFmpeg build with the `-display_rotation` input override and libx264 lossless encoding. Inspection needs FFprobe; no Python runtime dependencies.

```bash
python -m frameorient inspect source.mov
python -m frameorient normalize source.mov --output upright.mov --expected-rotation 90 --report orientation.json
```

`--expected-rotation` is optional guard against picking the wrong clip; angles are FFprobe display-matrix **counterclockwise** angles. A +90 matrix requires explicit `transpose=cclock`, −90/270 requires `transpose=clock`, and 180 requires both horizontal and vertical flips. A still-upright/no-matrix input is not re-encoded unnecessarily. Nonzero legacy rotation tags without an exact display matrix, arbitrary angles, mirror, scale, translation, perspective, conflicting metadata or per-frame rotation changes are refused rather than guessing geometry.

## Verification

Before publishing new MOV, FrameOrient:
1. Reads the source SHA-256 and explicit fixed-point matrix. Checks progressive square-pixel geometry, supported decoded format, exact constant decoded presentation timestamps and stream constraints.
2. Computes full-frame raw YUV SHA-256 hashes after the explicit physical rotation. Encodes losslessly with libx264 QP 0 and stream-copies supported audio tracks. Clears rotation metadata.
3. Decodes output anew; requires exact source frame count, FPS and decoded presentation timestamps; expected rotated dimensions; same supported pixel format and basic color metadata; output raw YUV SHA-256 identical frame by frame to the explicit rotated source; absence of both explicit display matrix and rotation tag.
4. For every audio track, requires exact contiguous decoded sample timestamps, start, native rate/channels/layout, sample count and SHA-256 over decoded canonical packed signed 32-bit little-endian PCM. Audio codec is stream-copied, not regenerated.
5. Rechecks source SHA-256 and file-stat stability, and verifies final published MOV SHA-256.

The report includes source before/after SHA-256, output SHA-256, applied angle, before/after stored dimensions, exact FPS/count/timestamps, video verification and per-track audio hashes/sample counts. The new file is never allowed to overwrite another. Staging is temporary and publication uses an exclusive new destination; publication uses a named incomplete marker until all final checks pass; interrupted publication can leave the marker and unverified output.

## Strict initial scope

- One video plus zero or more audio tracks; other tracks and attached pictures are refused rather than dropped. Supported even-width/height progressive square-pixel 8-bit yuv420p or yuv444p. Only exact constant frame cadence with exact decoded PTS; variable/rounded timestamps, negative starts, interlaced, anamorphic, unknown SAR, 4:2:2, high bit depth, PQ/HLG HDR, identified per-frame geometry/HDR/caption side data and unsupported audio/timing hold.
- Exact nonzero right-angle matrices only. Rotation override clears side data before explicit transform; output is .mov, not generic stream-copy. H.264 lossless decoding support in some NLEs/players varies. No lossy fallback.
- Canonical audio is native-rate/channel decoded s32le, not a claim of raw compressed packet identity or float sample bit identity. Audio gaps/overlaps/inexact sample timestamps hold. AAC, ALAC and supported PCM audio are stream-copied if MOV mux accepts them; all decoded evidence must still match.
- Frame hashes compare decoded YUV samples after explicit FFmpeg rotation, not original compressed bytes or absolute color-managed/HDR display equivalence. Chroma interpretation follows FFmpeg's rotation and output basic color metadata; not a color pipeline or future editor rendering guarantee.
- No other metadata/chapter preservation; input extra tracks are refused. No actual Resolve or NLE import/physical media certification. Output may be large. Use a stable idle local video with sufficient free space. Protocol whitelist excludes network input and playlists.
- No GUI, installer, source edits, output replacement, arbitrary manual angle or automatic orientation guessing.

Exit code 0 = inspected metadata or verified normalized result; 1 = invalid/unsupported/failed validation; 130 = interruption. An inspected source may report an unsupported matrix without error; normalization refuses it.

Optional local installation using available setuptools: `python -m pip install .`.

## Tests

```bash
python -m unittest discover -s tests -v
```

Synthetic FFmpeg right-angle matrix fixtures and generated sine test audio (not copyrighted music). Modern FFmpeg option/encoder availability required for normalization tests; unsupported builds skip those integration tests. Windows/Linux CI workflow included; actual hosted CI and physical NLE playback not certified by local tests.
