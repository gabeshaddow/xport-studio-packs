# xport-studio-packs

Pack assets for [Xport Studio](https://github.com/gabeshaddow/xport-studio) v2.0+.

This repo hosts the optional downloadable Packs that extend the core Xport Studio installer:

| Pack | What it unlocks | Size |
|---|---|---|
| **voice-pack-v1** | RVC voice conversion (Hubert + RMVPE) | ~705 MB |
| **zeroshot-pack-v1** | Zero-shot voice conversion via kNN-VC (WavLM + HiFi-GAN) | ~402 MB |
| **gpu-pack-v1** | GPU acceleration via CUDA / DirectML ORT runtimes | 22–203 MB per variant |
| training-pack-runtime-v1 | (planned) Pre-built PyTorch + rvc-python sidecar venv | TBD |

Packs are downloaded on-demand by the Xport Studio engine when users
enable the corresponding feature in Settings → Account or the relevant
tab's "Install" CTA. See the main app repo for installation flow.

## Why a separate repo?

The main `gabeshaddow/xport-studio` repo holds the app installers
(~250 MB each). Pack assets are ~1.5 GB combined across all four
packs. Keeping them separate keeps the binaries repo focused on
release tracking and keeps Pack downloads versioned independently.
