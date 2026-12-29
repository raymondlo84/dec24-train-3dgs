# Dec 24 Train Display — 3D Gaussian Splatting

Interactive real-time 3DGS flythrough of a holiday train display, reconstructed from
handheld 4K iPhone video at **native resolution**. Drag to orbit, scroll to zoom,
`+`/`-` to cycle the captured viewpoints, ▶ Play for the trajectory flythrough —
a smooth loop: the recorded walk ends 1.17 u from its start, so the closing segment
glides back at walking speed instead of popping.

**Live demo:** https://raymondlo84.github.io/dec24-train-3dgs/

## Pipeline

| Stage | Tool | Detail |
|---|---|---|
| Source | — | 132 s 4K24 iPhone clip (IMG_4809), 396 frames @ 3 fps @ **3840×2160 native** |
| Trajectory + dense | raymondlo84/video-to-3d-slam **v8** (COLMAP 3.11) | clean closed-loop trajectory — **1.5× median step** (no tears), **396/396 views**, focal **1666.03 px @ 4K** (= 833.015 @ 1920 ×2, k1 unchanged), vertical FOV 65.9065°; dense cloud 2.2 M pts → 1.2 M seed |
| 3DGS | Brush (Rust/wgpu) | 30 000 iters, **2 M splats**, **native 3840×2160**, SH degree 0 (DC), seeded from the dense cloud |
| Web | antimatter15 splat viewer (patched) | native device-resolution rendering; `scene_v8.splat` (32 B/splat, 64 MB); **corrected camera convention** |

## Fixes in this release (all GPU-verified)

- **Camera convention (the "broken scene" fix).** The viewer's `getViewMatrix()` returns
  `[R_storedᵀ | −R_storedᵀ·position]` and the shader consumes it as the **w2c view matrix** —
  correct only when `rotation = R_c2w` and `position = C` (camera center). The cameras file
  previously stored `(R_w2c, t)`, which rendered every view from the wrong effective camera
  (black void / smears). Fixed in `make_cameras.py`; proven by hash-injecting the true w2c
  matrix (scene renders correctly, camera data unchanged), then re-verified with the
  regenerated cameras: fixed view + full flythrough coherent on an NVIDIA RTX PRO 6000 (Vulkan).
- **Native 4K retrain.** The previous model was trained at 1920×1080 — half the source
  resolution. Now native 3840×2160 with 2 M splats (finer scales: median 0.0069 vs 0.0086).
- **Flythrough loop.** Circular timeline (Nc segments); the closing segment plays 14× slower
  (gap 1.174 u = 14.1× the 0.083 u median step) so the loop point moves at walking speed.
- **Rendering.** The viewer now renders at native device resolution (no downsample).

## Scene notes (honest)

- **Full 396-view coverage** — no excluded segment. Trajectory = the v8 reconstruction's clean
  closed loop (1.5× median step, loop closure frame 11 ≈ 358 @ 0.034 u); mid-path has no jumps.
- **SH degree 0 (DC-only):** the web `.splat` format stores DC color only, so training SH 0
  matches what the viewer displays and reclaims VRAM — enough to train 4K/396 views/2 M splats
  alongside a co-tenant inference server. No visible quality loss on this diffuse scene.
- **Moving people smear** — characteristic 3DGS behavior with dynamic subjects in handheld video.
- **Asset:** `scene_v8.splat` (64 MB, ~2 M splats @ 4K — default, self-contained,
  progressive-loading; first load takes a few seconds). **Far-noise cleaned (v2):** 705
  detached ghost splats (>8.5 u from the camera path — incl. some 245 u-scale smears at
  8–17 u) removed with `far_filter.py`. **Big-blob cleanup (v3):** 23 splats that were both
  large (scale >1 u) AND opaque (alpha >0.35) removed — the visible dark blobs (incl. one
  1.7 u @ 8 u distance, α 0.91); the low-opacity light bloom (α ≤0.2) is kept. Both steps
  GPU-verified: main geometry 100 % intact, no new holes. Full-precision `.ply` kept for
  SuperSplat/editing — ask for it.

## Verification (2026-12-29, GPU: NVIDIA RTX PRO 6000 Blackwell, ANGLE/Vulkan 1.4)

- **Fixed view @ camera 00199:** coherent — float, wreath + bow, bell, two lit trees,
  poinsettias, glass dome, storefront (7/10 at the 780×380 test viewport; sharper fullscreen).
- **Flythrough:** segments 6/45/63/91/127/137/184 all coherent (7–8/10), distinct viewpoints,
  smooth ~9 views/s, loop wrap + closing glide timing verified.
- **Splat stats:** 2 000 000 splats, positions finite within scene bounds, scale med 0.0069,
  alpha med 69, 97/2 M oversized, none tiny.
- **4K intrinsics:** focal/cx/cy exactly ×2 of the verified 1920 values (checked to 1e-9),
  k1 unchanged (normalized-coord distortion), identical FOV; projection overlays of the splat
  cloud onto source frames align on structures (locomotive, boiler disc, trees, people).
- **Trajectory:** C = −Rᵀt asserted per camera at generation; q↔fwd/up axes asserted; no
  mid-path tears.

Reconstructed 2026-12-29 from the user's own footage using raymondlo84's v8 SLAM reconstruction.
Viewer © antimatter15 (MIT), patched.