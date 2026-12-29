# Dec 24 Train Display — 3D Gaussian Splatting

Interactive real-time 3DGS flythrough of a holiday train display, reconstructed from
handheld 4K iPhone video. Drag to orbit, scroll to zoom, `+`/`-` to cycle the captured
viewpoints, ▶ Play for the trajectory flythrough.

**Live demo:** https://raymondlo84.github.io/dec24-train-3dgs/

## Pipeline

| Stage | Tool | Detail |
|---|---|---|
| Source | — | 132 s 4K24 iPhone clip (IMG_4809), 396 frames @ 3 fps @ 1920 px |
| Trajectory + dense | raymondlo84/video-to-3d-slam **v8** (COLMAP 3.11) | clean closed-loop trajectory — **1.5× median step** (no tears), **396/396 views**, focal **833 px, k1 ≈ 0**; dense cloud 2.2 M pts → 1.2 M seed |
| 3DGS | Brush (Rust/wgpu) | 30 000 iters, **1.5 M splats**, **full 1920 px**, SH degree 0 (DC), seeded from the dense cloud |
| Web | antimatter15 splat viewer (patched) | byte-based download bar + processing phase; `scene_v8.splat` (32 B/splat) |

## Scene notes (honest)

- **Full 396-view coverage** — no excluded segment. The trajectory is the v8 reconstruction's
  clean closed loop (verified 1.5× median step, loop closure frame 11 ≈ 358 at 0.034 u), so the
  flythrough has no jumps and the rigid train centerpiece stays consistent throughout.
- **Full resolution 1920 px** — trained at the frames' native resolution (no mobile downscale).
- **SH degree 0 (DC-only):** the web `.splat` format stores DC color only, so training SH degree 0
  matches what the viewer displays and reclaims ~1 GB of VRAM — enough to run full-res 1920 px /
  396 views / 1.5 M splats alongside a co-tenant inference server. No visible quality loss on this
  diffuse scene.
- **Asset:** `scene_v8.splat` (48 MB, 1.5 M splats @ 1920 px — default, self-contained,
  progressive-loading). A full-precision `.ply` (56 B/splat, f32 color) is kept for SuperSplat /
  editing — ask for it.

## Verification

- **Trajectory:** v8 gate — C = −Rᵀt to 9e-16, poses name-sorted, **1.5× median step** (max 0.12 u),
  loop closure 11 ≈ 358 @ 0.034 u.
- **Asset:** 1 500 000 splats, 32 B/row exactly, DC color.
- **Viewer + pipeline:** byte-identical viewer to the render-verified
  [`raymondlo84/video-to-3dgs`](https://github.com/raymondlo84/video-to-3dgs) toolkit.

Reconstructed 2026-12-29 from the user's own footage using raymondlo84's v8 SLAM reconstruction.
Viewer © antimatter15 (MIT), patched.