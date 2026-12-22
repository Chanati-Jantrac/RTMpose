# RTMPose kits (smoke, a0 to a3)

Outputs of five RTMPose training/export runs, one folder per run (`smoke`, `a0`, `a1`, `a2`, `a3`). Each folder is the unzipped content of the matching `rtmpose_kit_*.zip`: FP32 and INT8 ONNX, `.pth` and FP16 `.pth` weights, parity checks, `manifest.json`, run logs and (for a0 to a3) validation histories.

`SHA256SUMS.txt` lists the SHA-256 of every file and of the five original zips (the four identical copies of `rtmpose_kit_a0.zip` are one entry). Check on the receiving machine with `sha256sum -c SHA256SUMS.txt` (the `original_zip/` lines refer to the zips, which are not in this repository; skip them).

Files are stored as plain git objects (each under 100 MB), no Git LFS needed.
