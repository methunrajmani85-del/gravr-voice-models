# GRAVR Voice Models

Public on-demand Core ML model bundles for **GRAVR Coach Voice** (iOS 18+ Apple Neural Engine).

## Attribution & License

Model weights are converted directly from [`inclusionAI/Ming-3.0-tts-0.5B`](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) (MIT License) into iOS 18 `.mlpackage` artifacts running on `.cpuAndNeuralEngine`:

- `embed_tokens_int8.bin` — per-row symmetric INT8 token embeddings (`151936 × 896`, mmap-friendly)
- `Ming3BackboneINT4.mlpackage` — 24-layer static `S=1` Qwen2.5-0.5B backbone (W8A16, FP16-safe rescaled residual & `SafeRMSNorm`)
- `stop_head.bin` — exact FP32 end-of-speech classifier (`2 × 896`)
- `Ming3Aggregator.mlpackage` — 8-layer audio latent aggregator (W8A16)
- `Ming3DiT.mlpackage` — 8-layer conditional flow-matching velocity network (W8A16)
- `Ming3AudioVAE.mlpackage` — 24-layer causal sliding-window AudioVAE decoder (W4A16)
- `anchors/*.m3a` — pre-baked voice timbre embeddings for GRAVR's anchored coaching voices
- `manifest.json` — exact byte sizes and SHA-256 checksums verified by GRAVR before installation

## Release `ming3-0.5b-v1`

Manifest URL:
`https://github.com/methunrajmani85-del/gravr-voice-models/releases/download/ming3-0.5b-v1/manifest.json`
