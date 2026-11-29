# Cosmic Synergy Renderer

FastAPI + FFmpeg service used by the master release workflow.

## Source

The implementation is stored as `app.py.gz` in this repository. Decompress it to `app.py` before building the Docker image.

## Endpoints

- `GET /health` — health and version.
- `POST /assemble-release` — validates six expected section WAVs, crossfades them, and writes a 44.1 kHz, 24-bit PCM master WAV.
- `POST /render-release` — renders a 1920×1080, 30 fps H.264/AAC MP4 visualizer.
- `POST /render` — legacy NEON_HORIZON render path retained for backward compatibility.

## Runtime contract

The container expects the workspace mounted at `/workspace` and release folders under `/workspace/COSMIC_SYNERGY/RELEASE_CODE`. The current section filenames are defined in `app.py`.

## Security

The service has no built-in authentication. Keep it on a private Docker network; do not publish its port to the public internet. Restrict workspace mounts and validate requests before broader exposure.
