# System Architecture

## Overview

Cosmic Synergy is a single-release orchestration pipeline with independently testable stages. n8n coordinates work; a local renderer performs long-running media processing; external APIs provide market data, audio generation, and YouTube publishing.

```mermaid
flowchart TD
  A[Manual Release Start] --> B[Research and Opportunity Scoring]
  B --> C[Original Composition Brief]
  C --> D{Reuse validated audio?}
  D -->|Yes| F[Validate section assets]
  D -->|No| E[Generate original sections]
  E --> F
  F --> G[Assemble master WAV]
  G --> H[Render release MP4]
  H --> I[Validate media]
  I --> J[Upload privately]
  J --> K[Verify processing]
  K --> L{Processing succeeded?}
  L -->|No| M[Stop and report]
  L -->|Yes| N[Human approval]
  N --> O{Approved?}
  O -->|Yes| P[Publish exact video ID]
  O -->|No| Q[Keep private]
  P --> R[Record outcome]
  Q --> R
```

## Components

### Orchestration — n8n
Coordinates manual release initiation, research, batching, scoring, composition planning, audio generation submit/poll loops, renderer invocation, upload, processing polling, approval, and publication. Credentials belong in n8n's encrypted credential store; workflow exports must be sanitized.

### Market intelligence — YouTube Data API
Collect public video and channel metadata using broad genre/mood queries and selected discovery regions. Candidate signals can include duration, views, publication age, views/day, channel size, and within-sample percentiles.

Limitations:
- Region code is discovery context, not audience geography.
- Public Data API fields do not provide CTR, retention, average view duration, RPM, or revenue.
- Percentile scores are relative to the candidate set, not absolute demand probabilities.
- Public metadata cannot establish copyright clearance or licensing.

### Composition planning and generation
Convert broad demand patterns into a distinct musical brief. A six-part release arc may include intro, build, drive, lift, peak, and outro. Each section has a separate purpose, prompt, target duration, and output path. Avoid prompts that imitate named artists or existing recordings.

Support two modes:
- Reuse validated, approved audio sections.
- Generate fresh original sections via the configured provider, poll boundedly, and persist successful WAV outputs.

Generation output must pass format, duration, listening, rights, and quality checks.

### Renderer service
A FastAPI service backed by FFmpeg validates section files, assembles crossfaded audio, writes a high-quality master WAV, and renders a 1920×1080 H.264/AAC visualizer. It returns artifact paths and media metadata.

Renderer calls should remain on a private Docker network. Do not expose an unauthenticated renderer endpoint to the public internet.

### YouTube publishing
Use Google OAuth with required YouTube Data API scopes. The resumable upload process:
1. Create a session with snippet and private status.
2. Upload MP4 binary to the returned session URL.
3. Capture the returned video ID from the current execution.
4. Poll processing status.
5. Request human approval only after processing succeeds.
6. Change visibility for that exact video ID only after approval.

Never hardcode video IDs or bearer tokens in workflow nodes.

### Approval gate
Approval message identifies title and review URL. Video remains private until explicit approval. Rejection, timeout, malformed input, or uncertain decision leaves it private. Approval must be tied to the current execution and video ID, using an authenticated, short-lived signal.

## Runtime topology

Typical local deployment:
- Windows host with Docker Desktop and WSL2.
- n8n container, localhost-only UI, persistent data volume, restricted workspace access.
- Renderer container on a dedicated Docker network.
- Shared project workspace mounted to both containers.
- Stable, private n8n encryption key retained across container recreation.

Use environment-specific mounts and host paths in local deployment configuration only; do not commit personal absolute paths.

## Workspace convention

```text
/workspace/COSMIC_SYNERGY/
  RELEASE_###/
    parts/
      01_cinematic_intro.wav
      02_progressive_build.wav
      03_hypnotic_drive.wav
      04_emotional_lift.wav
      05_euphoric_peak.wav
      06_cinematic_outro.wav
    audio/master.wav
    video/release_###_visualizer.mp4
    artwork/thumbnail.jpg
    manifests/release-manifest.json
    manifests/rights-evidence.json
```

Audio/video outputs are runtime artifacts and must not be committed.

## Reliability

- Unique release codes and idempotent stage markers.
- Reuse validated artifacts when configured.
- Bounded retry loops and exponential/backoff waits.
- Explicit polling limits and timeout outcomes.
- Per-execution upload session and video ID.
- Processing failure blocks approval and publication.
- Publication failure must not trigger a second upload.
- Structured, secret-free stage telemetry.
- Manual trigger remains the default until the full chain is proven.
