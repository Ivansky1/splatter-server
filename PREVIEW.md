# Orbital video check

[Play or download the MP4](./preview.mp4) · [Renderer and tests](https://github.com/Ivansky1/splatter-server/tree/73d2a068c3cc2126dfa5a78cd08f0f717796b4e4)

![Frames 0, 45, 90 and 135](./orbit.jpg)

The input is DX.GL's [pretrained Potted Plant PLY](https://dx.gl/splat/potted_plant.ply)
from the [CC0 dataset](https://huggingface.co/datasets/dxgl/multiview-datasets/blob/main/manifest.json#L196),
based on [Poly Haven's model](https://polyhaven.com/a/potted_plant). It contains
51,278 Gaussians. The PLY header identifies Nerfstudio 1.1.5.

To exercise the +X-up case, I transformed the cloud and its orientations with
`combine_splats.transform_splat_data` using the axis permutation
`(x, y, z) -> (z, x, y)`, scale 1, and translation `(2, -3, 5)`. A synthetic
COLMAP camera with world-to-camera quaternion `(sqrt(0.5), 0, 0, -sqrt(0.5))`
was saved as a binary reconstruction. The renderer read that pose and recovered
+X as up. This exercise starts from a trained cloud and uses no private scan data.

The preview subprocess completed in 14.7 seconds in one local CPU run.
FFprobe reported H.264, yuv420p, 1280×720, 30 fps and 6 seconds. All 180 frames
decoded to distinct grayscale images. The lowest per-frame grayscale standard
deviation was 54.1. The MP4 has its moov atom before mdat.

The pipeline test substituted the reconstruction, training and filtering steps
with the fixture above. It ran the actual product rotation, conversion and video
step twice, once with FFmpeg on PATH and once without it. Both executions
returned identical 1,640,896-byte splat files. The first also produced this MP4.
No live training or domain upload was performed.

| File | SHA-256 |
|---|---|
| Original PLY | `d1f8c043dde7d4978082dfff845d34c907fe3eb605287b82f64d11927425c033` |
| MP4 | `591016382d438fe784d100832a16082384d95ccaf91c59729cad0e4d4682e38b` |
