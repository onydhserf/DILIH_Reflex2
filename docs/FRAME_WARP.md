# NVIDIA Reflex 2 Frame Warp (experimental)

This port uses NVIDIA NGX feature 15 and the open-source VODKA implementation, adapted to DILIH's D3D12 host and input paths.

## Enable

Set the environment variable:

```text
LARP_FRAME_WARP=on
```

The feature is off by default. Useful tuning variables:

- `LARP_FRAME_WARP_MAX_DEG`: maximum warp reach in degrees (default 1.9).
- `LARP_FRAME_WARP_TRACE=1`: log per-frame prediction details.
- `LARP_LATEWARP_PATH`: folder containing `nvngx_latewarp.dll`, if it is not beside the DLSS model.

NVIDIA's NGX runtime must support Reflex 2 Frame Warp and be able to load `nvngx_latewarp.dll`. The DLL is not bundled or redistributed here. Prefer an NVIDIA-provided runtime or a trusted, signed copy; a DLL's presence alone does not guarantee GPU/driver support.

## Current integration limits

The initial DILIH integration handles the direct presentation path when the title's HUD-less picture already matches the output size and no exposure/aspect post-pass is needed. It captures the upscaler's depth/camera inputs and predicts both raw mouse motion and the controller's right stick. Frame-generation-specific warping is not yet integrated in this port; when frame generation takes over presentation, this direct path is bypassed.
