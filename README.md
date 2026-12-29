# Dec 24 Train Display — 3D Gaussian Splatting

Interactive real-time 3DGS flythrough of a holiday train display, reconstructed from
handheld 4K iPhone video. Drag to orbit, scroll to zoom, `+`/`-` to cycle the captured
viewpoints, ▶ Play for the trajectory flythrough.

**Live demo:** https://raymondlo84.github.io/dec24-train-3dgs/

## Pipeline

| Stage | Tool | Detail |
|---|---|---|
| Source | — | 132 s 4K24 iPhone clip (IMG_4809), 396 frames @ 3 fps @ 1920 px |
| Sparse SfM | COLMAP 3.11 | exhaustive matching, 8192 features; focal refined **746.7 → 833 px, k1 ≈ 0** (matches device-metadata ground truth); **396/396 registered** |
| Dense | COLMAP PatchMatch | high-quality (win4/samp12/iter5) → **6.15 M** fused points → radius outlier removal |
| 3DGS | Brush (Rust/wgpu) | 30 000 iters, **1.5 M splats**, seeded from the dense cloud (`init.ply`) |
| Web | antimatter15 splat viewer (patched) | byte-based download bar + processing phase + isotropic portrait resize |

## Scene notes (honest)

- **292 of 396 views** trained the scene. 104 frames (one contiguous segment) were
  excluded: their poses were misregistered by ~10 u — matcher aliasing in a repetitive
  fairy-light region that survived feature/refinement tuning. The retained 292 views are
  mutually consistent (closed-loop closure verified, frame 11 ≈ frame 358 at 0.03 u).
  Excluding the bad segment keeps the rigid train centerpiece from warping; the excluded
  arc is still partly covered by oblique views from the retained segments.
- **Assets:** `scene_v1_30000.splat` (48 MB, 1.5 M splats — the default, self-contained,
  progressive-loading web asset). A full-precision `scene_v1_30000_web.ply` (84 MB, 56 B/splat)
  is kept alongside for SuperSplat/editing — ask for it.

## Verification

- **Trajectory:** `validate_traj.py` gate — C = −Rᵀt verified to 9e-16, poses name-sorted,
  loop closure 1.8 %. (The two segment tears are the documented exclusion above.)
- **Asset:** offline sanity scan — 1 500 000 splats, 32 B/row exactly, opacity mean 0.25 /
  max 1.0, colored (f_dc mean 0.40), sane scale (mean 0.018).
- **Viewer + pipeline:** byte-identical to the render-verified
  [`raymondlo84/video-to-3dgs`](https://github.com/raymondlo84/video-to-3dgs) toolkit;
  the `.splat` path is that repo's verified lightweight format.

Reconstructed 2026-12-29 from the user's own footage. Viewer © antimatter15 (MIT), patched.